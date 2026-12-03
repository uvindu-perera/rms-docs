<!-- Synced from rms-profiles/docs/documentation.md. Edit there, then re-run scripts/sync-docs.sh -->

# RMS Profiles Documentation

## 1. Project Overview

### Executive Summary

**rms-profiles** is the entity behaviour profiling service for the Risk Management
Directorate of Sri Lanka Customs. It replaces the legacy Java `RMS_Profiler`
application and the in-memory "profile object" used by the legacy RMS engine.

The service reads import declarations already landed in `rmdb_schema`, builds a
compact **entity relationship graph** in PostgreSQL, and derives per-entity
behaviour features (activity, value, diversity, concentration) that downstream
services and rules can consume. It does **not** compute risk scores — that stays
in `rms-ratings` — and it does **not** decide channels — that stays in
`rms-simulator` / selectivity rules. Profiles are **facts**.

This separation is the central design change. The legacy implementation loaded
every historical relationship into nested Java `Hashtable`s (the "massive
object"), recomputed aggregates by iterating them, and hardcoded two risk
checks. That approach was memory-bound, non-replayable, and impossible to extend.

### Problem Statement

Risk officers need to answer behavioural questions about the entities in a
declaration: is this consignee new, dormant, broadening its HS range, unusually
concentrated on one supplier, trading through an unusual port? The legacy
profiler answered a very small subset of those questions, using lifetime totals
only, with hardcoded thresholds, and with no persistence path in the committed
code.

Specific legacy problems:

- **Memory and CPU**: the whole `rms_entity_relationships` table was loaded into
  the JVM twice (forward and reverse) as three levels of hash tables; the
  producer used an O(n²) duplicate scan per declaration.
- **Null pointer failures**: missing supplier/port values, missing declarant
  profiles, and null dates caused runtime exceptions in the profile engine.
- **Wrong arithmetic**: `days_since_*` was computed with `Date.compareTo`
  (returns -1/0/1), and `imports_per_day` divided by a zero self-comparison.
- **Non-idempotent accumulation**: `count = count + VALUES(count)` meant any
  window replay doubled counts; out-of-order loads could move `last_date`
  backwards.
- **No as-of semantics**: lifetime totals were used for every declaration, so the
  model "knew the future" and could not be backtested.
- **No extensibility**: adding an entity type meant copy-pasting a 12-line block
  ten times; thresholds lived in Java.

### Core Objectives

- Build entity edge facts once, in SQL, partitioned by month, idempotently.
- Derive per-entity metrics as of a business date, with explicit windows.
- Keep profiles free of risk scores and policy thresholds.
- Expose a stable lookup API (`fn_entity_profile`) for other RMS services.
- Make entity types and metrics configurable, with safe add/remove workflows.
- Be small enough to run nightly in minutes on the shared RMDB server.

### Relationship to Other Services

| Service | Relationship |
|---|---|
| `rmdb-etl` | Populates `rmdb_schema.sad_general_segment` / `sad_item`, the profile source. |
| `rmdb-analytics` | Owns dashboard aggregates; profiles do not duplicate them. |
| `rms-suppliers` | Supplies `supplier_master_id`; supplier profiling depends on it. |
| `rms-individuals` | Owns person identity/risk; profiles reference company keys only. |
| `rms-ratings` | Owns risk scores; may consume profile features, never writes them. |
| `rms-simulator` | Can evaluate rules against profile metrics (as-of the CusDec date). |
| `rms-central-command` | Orchestrates runs and can host a profiles dashboard/API. |

## 2. Technical Architecture

### System Diagram

```mermaid
flowchart TB
    SGS[(rmdb_schema.sad_general_segment)] --> STG[Stage month]
    ITEM[(rmdb_schema.sad_item)] --> STG
    STG --> EDGE[(profiles_schema.entity_edge_period<br/>monthly partitions)]
    STG --> FACT[(profiles_schema.entity_period_fact)]
    EDGE --> ROLL[(profiles_schema.entity_edge<br/>lifetime rollup)]
    ROLL --> MET[(profiles_schema.entity_metrics)]
    FACT --> MET
    MET --> FN[[fn_entity_profile type,id,as_of]]
    MET --> CLI[main.py show]
    MET -.roadmap.-> SIG[(entity_signal / declaration_signal)]
    MET -.roadmap.-> API[HTTP API / simulator function]
```

### Technology Stack

- Python 3, `psycopg2`, `PyYAML`, APScheduler.
- PostgreSQL RMDB: `rmdb_schema` (read), `profiles_schema` (write).
- systemd service, rms-central-command orchestration.
- Runtime metrics in `rmdb_schema.rms_script_runtimes` and `profiles_schema.profile_run`.

### Data Model

#### `profiles_schema.entity_edge_period` (partitioned by month)

One row per distinct entity pair per month.

| Column | Meaning |
|---|---|
| `period_start` | Month bucket (first day). Partition key. |
| `type_a`, `id_a`, `type_b`, `id_b` | Canonical pair (`type_a < type_b`). |
| `first_seen`, `last_seen` | Min/max declaration date for the pair in the month. |
| `decl_count` | Distinct declarations linking the pair. |
| `item_count` | Item lines linking the pair. |
| `value_sum` | LKR statistical value (`vit_stv`) of the linking items/declarations. |

#### `profiles_schema.entity_edge`

Lifetime rollup of the above, refreshed only for pairs touched by the rebuilt
months.

#### `profiles_schema.entity_period_fact`

One row per entity per month: declaration/item/value totals plus per-month value
percentiles (p50/p90). Used for windows and lifetime totals without re-scanning
source tables.

#### `profiles_schema.entity_metrics`

Current snapshot per entity: totals and 30/90/365-day windows, distinct
HS/chapter/suppliers/consignees/declarants/ports/countries, HS concentration
(HHI), `top_hs`, `top_partners`, and `metrics` JSONB for future long-tail
features.

#### Operations and ledger tables

`profile_run` (per-run statistics), `profile_watermark` (last built month),
`ingest_reject` (reserved for data-quality rejects), and
`profile_period_ledger` (per-month build state: status, source declaration
count/value, edge/fact rows, source fingerprint). The ledger lets an incremental
run skip a month whose source fingerprint has not changed.

#### Lookup functions

- `fn_entity_profile(type, id, as_of)` — current snapshot (Phase 1).
- `fn_entity_profile_historical(type, id, as_of)` — computed from monthly facts,
  completed months only (Phase 2).
- `fn_cusdec_profile(instanceid, as_of)` — declaration header plus the profile of
  every entity in that declaration (Phase 2).

#### Signals and rules (Phase 3)

- `profile_rule` — versioned rule definitions (`rule_code`, `rule_version`,
  `is_current`, `spec` JSONB, `rule_hash`, effective dates).
- `entity_signal` — fired entity rules as of a date, with severity, points,
  message and evidence.
- `declaration_signal` — fired declaration rules, one row per CusDec.
- `signal_run` — run-level status and counts.

### Partitioning and Idempotency

Each month is rebuilt inside a single transaction: the month's edge and fact
rows are deleted, recomputed, and re-inserted. Re-running any month produces the
same result. The lifetime rollup is refreshed only for the pair keys touched by
that month, so a rebuild does not rescan all history.

The edge partition primary key is `(type_a, id_a, type_b, id_b, period_start)`
so that lifetime rollups can look up all periods for a pair efficiently; a
separate index on `period_start` supports month deletes and as-of scans.

### Metric Semantics (important for consumers)

- `decl_count` always means **distinct declarations**, not item lines.
- For item-grain entities (`hs`, `org_c`, `cpc`, `npc`), `decl_count_total` is the
  number of declarations in which that value appears. One declaration can
  contribute to several HS/origin/NPC values, so entity-level sums for these
  types exceed the declaration total. This is expected.
- `value_sum` on a header-item pair is the value of the matching items only;
  on a header-header pair it is the full declaration value.
- `p50_decl_value` / `p90_decl_value` come from the most recent built month's
  per-declaration values (documented approximation; the exact percentiles are
  kept per month in `entity_period_fact`).


## 3. Population and Known Limitations

Profiles are built from **import declarations for home use only**. The filter is
configuration, not code (`config/settings.yaml`):

```yaml
population:
  sad_type: "IM"
  cpc_suffix: "00"
  require_release: true
```

**Why `cpc_suffix: "00"`?** A tariff procedure code ending in `00` identifies
normal home-use / free-circulation clearance. It deliberately **excludes
bond-to-bond and warehouse-to-warehouse transfers**, which do not represent the
commercial behaviour that selectivity rules act on. Keeping this as a setting
means the population can be widened later without a code change, after the
impact is measured with `explain-population`.

**Why `require_release: true`?** Declarations without a release order
(`rlo_dat IS NULL`) are cancelled or not finalised. In the November 2026 sample
they were 2% of declarations.

### Measured population effect

`python main.py explain-population --month 2026-11` on the local dev subset:

| Stage | Declarations |
|---|---|
| All declarations in month | 46,074 |
| After `sad_type = IM` | 20,521 |
| After `cpc_suffix = 00` | 16,748 |
| After release filter | 15,937 |
| With supplier resolved | 6,286 (39%) |

### Known limitations

1. **Imports only.** Exports (`ide_typ_sad = 'EX'`) are not profiled.
2. **Bond/warehouse transfers are excluded** by the CPC filter (see above).
3. **Supplier profiles depend on `rms-suppliers`.** Supplier pairs are built only
   for declarations where `supplier_master_id` is populated; no supplier code is
   derived here. Coverage varies by period: in the sampled production copy it was
   4.6% for 2020 and 0% for other years, because the supplier backfill had not
   been applied. `explain-population` reports current coverage per month.
4. **Invalid entity keys are dropped.** A consignee/declarant code that contains
   no digits (for example a free-text value) normalises to empty and is excluded
   from entity facts and pairs. `verify` reports the difference between all
   declarations and keyed declarations.
5. **Identity is key-based.** TINs are truncated to their first 9 digits; HS
   codes are used as stored (6-digit); supplier identity comes from
   `supplier_master_id`. There is no name-based resolution in this service.
6. **No cancellation flag in `rmdb_schema`.** `rlo_dat IS NULL` is used as the
   released/finalised test.
7. **Profiles carry no risk judgement.** Scores live in `rms_ratings`; thresholds
   live in the rule layer.
8. **Percentile approximation** for `p50/p90` in `entity_metrics` (latest month).
9. **Historical precision.** Metrics are exact for the built period range. Very
   old months can be dropped after rollup and rebuilt on demand from source.

## 4. As-of and Backtesting

A profile must be read **as of a date**. Example: a consignee with 14
declarations and 3 HS codes in June 2019 is a different entity from the same
consignee today with 1,850 declarations and 420 HS codes. Using today's totals to
judge a 2019 declaration is look-ahead bias.

In this service:

- Every fact carries its declaration date (`first_seen`/`last_seen`).
- Metrics are anchored to `as_of_date`: 30/90/365-day windows are counted
  backwards from it, and `days_since_last = as_of_date - last_seen`.
- `fn_entity_profile(type, id, as_of)` returns the stored snapshot and a
  `warning` when the requested date is older than the snapshot.
- Exact historical evaluation is done by aggregating `entity_period_fact` and
  `entity_edge_period` where `period_start <= as_of` — the monthly partitions
  prune efficiently.

**Backtesting** means replaying historical declarations through the rules using
the profile as of each declaration's registration date, then reporting flag
counts, channel changes and rule overlap. This is what makes a policy change
defensible before deployment, and it matches the `rating_effective_date` pattern
already used by `rms-ratings` and the dated replay pattern in `rms-individuals`.

Phase 2 implements exact historical reads from the monthly facts:

```sql
SELECT profiles_schema.fn_entity_profile_historical(
    'dec_t', '104083536', DATE '2026-11-30'
);
```

Verified behaviour on the dev dataset: the same declarant returns 708
declarations as of 2026-11-30 and 818 as of 2026-12-31, with
`coverage.completed_through` showing the last completed month. Only completed
months are included, so a declaration dated mid-month cannot see that month's
end-of-month aggregates (no look-ahead).

`fn_cusdec_profile(instanceid, as_of)` returns the declaration header plus the
profile of its consignee, declarant, supplier, port, countries, HS codes and
origins in one JSON document.


## 5. Storage Sizing

Measured on the RMDB data (2015-07 → 2026-04, 4.05M import declarations) and
confirmed against a real build of the local dev subset:

| Item | Value |
|---|---|
| Edge rows per declaration | 10.7 (no suppliers) → ~13 (suppliers populated) |
| Full monthly history | ~52M edge rows |
| Measured edge row size | **248 B/row** (325,534 rows → 77 MB incl. indexes) |
| Measured rollup row size | **301 B/row** (273,080 rows → 78 MB) |
| Measured metrics row size | **~3.4 KB/row** (15,463 rows → 50 MB, includes JSONB) |
| Full monthly history size | **~13 GB** |
| Lifetime rollup (`entity_edge`) | **~6 GB** (≈20M lifetime pairs) |
| Metrics for ~116k entities | **~0.4 GB** |
| Signals (when added) | ~0.2–0.6 GB per year of history |

Recommended retention options:

| Option | Contents | Size |
|---|---|---|
| A. Full monthly history + rollup | Everything, exact as-of for any date | **~19–20 GB** |
| B. Full monthly history, no rollup | Diversity recomputed from a 60-month window | **~13 GB** |
| C. Tiered (recommended) | 24 months monthly + quarterly/yearly older + rollup | **~10–14 GB** |
| D. Tiered without lifetime rollup | Approximate lifetime diversity | **~7–8 GB** |

Measured build: the local dev subset (27,456 import declarations over two weeks)
produced 325,534 edge rows, 20,221 entity facts and 15,461 metric rows in
**46 seconds**. Partitions for 138 months were created in under 4 seconds.

## 6. Adding and Removing Entity Types

Entity types are configuration:

```yaml
# config/entities.yaml
con_t:
  grain: declaration
  column: con_id
  enabled: true
hs:
  grain: item
  column: hs_id
  enabled: true
```

Pairs are configuration too:

```yaml
# config/pair_rules.yaml
pairs:
  - [con_t, dec_t]
  - [con_t, hs]
```

**Add a type** (`npc`, `off_c`, or later `individual`):

1. Add its dimension to `entities.yaml` (grain + staging column).
2. Add the pairs you want to `pair_rules.yaml`.
3. Rebuild the affected months: `python main.py build --from 2025-01 --to 2026-04`.
4. Metrics are refreshed automatically for touched entities.

No DDL is required: every table is keyed by `entity_type` and the edge table is
generic `(type_a, id_a, type_b, id_b)`.

**Remove a type (reversible):** set `enabled: false`. Future builds skip it;
history remains for as-of queries.

**Purge a type:** `python main.py retire-type --type top_c --purge` deletes its
pairs, facts and metrics.

**Add a metric:** hot metrics are columns; long-tail metrics belong in the
`metrics` JSONB column, so most additions need only SQL plus a config entry.

## 7. Installation and Configuration

### Prerequisites

- Python 3.10+ and `python3-venv`.
- PostgreSQL access to RMDB with:
  - read on `rmdb_schema.sad_general_segment`, `rmdb_schema.sad_item`;
  - create/write on `profiles_schema`.
- Disk headroom of ~10 GB (see sizing above).

### Setup

```bash
cd /opt/rms-profiles
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cp .env.example .env      # fill in RMDB_HOST / RMDB_USER / RMDB_PASSWORD / RMDB_DATABASE
python main.py setup
python main.py migrate
```

Optional environment overrides:

- `RMS_PROFILES_ENV_FILE` - alternate env file path.
- `RMS_PROFILES_CONNECTIONS_FILE` - alternate `connections.yaml`.

### Configuration files

| File | Purpose |
|---|---|
| `config/connections.yaml` | PostgreSQL connection (env substitution). |
| `config/settings.yaml` | Start period, overlap months, population filter, metric windows. |
| `config/entities.yaml` | Entity dimensions and grains. |
| `config/pair_rules.yaml` | Which entity pairs to build. |
| `config/schedules.yaml` | APScheduler jobs (disabled by default). |


### Deployment (production)

```bash
sudo mkdir -p /opt/rms-profiles
sudo rsync -a --exclude venv --exclude .env . /opt/rms-profiles/
cd /opt/rms-profiles
sudo python3 -m venv venv && sudo ./venv/bin/pip install -r requirements.txt
sudo cp deployment/rms-profiles-scheduler.service /etc/systemd/system/
sudo systemctl daemon-reload
```

Recommended: keep the APScheduler service disabled and let the
`rms-central-command` orchestrator run:

```bash
/opt/rms-profiles/venv/bin/python /opt/rms-profiles/main.py incremental
```

Suggested orchestration position: **after `rmdb-etl` and `rms-suppliers`**
(profiles need landed declarations and supplier ids), independent of
`rms-ratings`.

## 8. CLI Reference

| Command | Purpose |
|---|---|
| `python main.py setup` | Create schema, tables, indexes, lookup function and monthly partitions. |
| `python main.py migrate` | Apply schema migrations. |
| `python main.py build --from YYYY-MM --to YYYY-MM [--force]` | Build/rebuild months (idempotent; skips unchanged months unless `--force`). |
| `python main.py incremental [--date YYYY-MM-DD] [--months N] [--force]` | Recompute trailing months (default overlap 2). |
| `python main.py refresh-metrics --all` | Refresh every entity snapshot. |
| `python main.py refresh-metrics --from YYYY-MM --to YYYY-MM` | Refresh entities touched by a range. |
| `python main.py verify --month YYYY-MM` | Reconcile facts against source; exit code 1 on failure. |
| `python main.py explain-population --month YYYY-MM` | Show population filter counts and supplier coverage. |
| `python main.py show --type con_t --id 123456789 [--as-of YYYY-MM-DD] [--historical]` | Print one profile as JSON. |
| `python main.py cusdec --instanceid N [--as-of YYYY-MM-DD]` | Print the profile pack for one declaration. |
| `python main.py periods [--limit N]` | List the build ledger (status, fingerprint, row counts). |
| `python main.py rules validate / sync / list [--history]` | Validate, version-sync and list risk rules. |
| `python main.py signals run --as-of YYYY-MM-DD [--mode auto\|snapshot\|historical] [--declaration-from --declaration-to] [--rule CODE]` | Evaluate active rules and write signals. |
| `python main.py signals summary --as-of YYYY-MM-DD` | Signal counts and points by rule. |
| `python main.py signals runs [--limit N]` | Recent signal runs. |
| `python main.py explain --type TYPE --id ID [--as-of]` / `--instanceid N` | Explain the signals fired for an entity or declaration. |
| `python main.py status` | Dataset size, ledger summary, watermark, recent runs. |
| `python main.py retire-type --type top_c [--purge]` | Disable or purge an entity type. |

Examples:

```bash
python main.py build --from 2025-01 --to 2025-12
python main.py incremental --date 2026-05-01
python main.py verify --month 2026-03
python main.py show --type dec_t --id 114027146
python main.py show --type dec_t --id 114027146 --historical --as-of 2026-11-30
python main.py cusdec --instanceid 15673914 --as-of 2026-11-30
```

### Incremental performance and the ledger

Every month's source fingerprint (`declarations:value`) is stored in
`profile_period_ledger`. On the next incremental run a month with an unchanged
fingerprint is skipped; metrics are still refreshed for the overlap so stale
snapshots self-heal. On the dev dataset this reduced a no-change incremental run
from 68 s (full rebuild) to **15 s**. Use `--force` after a deliberate source
backfill or when you want to prove a rebuild is deterministic.

### Backfill of full history

```bash
python main.py build --from 2015-07 --to 2026-04
```

Empty months are skipped automatically (no source declarations), so a range may
span periods before RMDB coverage without erasing anything.

### Lookup API

SQL (available to every service with database access):

```sql
SELECT profiles_schema.fn_entity_profile('con_t', '102460162', DATE '2026-12-31');
```

Returns a versioned JSON document:

```json
{
  "schema_version": 1,
  "requested_as_of": "2026-12-31",
  "entity": {"type": "con_t", "id": "102460162"},
  "profile": {
    "as_of_date": "2026-12-31",
    "decl_count_total": 371,
    "decl_count_90": 371,
    "value_total": 93768081.00,
    "distinct_hs": 962,
    "distinct_hs_chapter": 73,
    "distinct_declarants": 1,
    "top_hs": [{"id": "...", "value": 0, "decls": 0}],
    "top_partners": [{"type": "dec_t", "id": "...", "value": 0, "decls": 0}]
  },
  "warning": null
}
```

`warning` is `entity_not_found` or `as_of_before_snapshot`. Consumers should
treat unknown fields as optional and key off `schema_version`.

## 9. Risk Flags (rule engine)

Profiles deliberately contain no thresholds. Signals are produced by a
configuration-driven rule layer over profile metrics.

### Rule definition

```yaml
# config/profile_rules.yaml
- rule_code: PRO_01
  name: Dormant consignee
  scope: entity              # entity | declaration
  entity_type: con_t         # required for entity scope
  severity: medium
  points: 3.0
  message: "Dormant consignee: {days_since_last} days since last import"
  spec:
    all:                     # all = AND, any = OR (nested groups allowed for entity rules)
      - {metric: days_since_last, op: ">", value: 180}
      - {metric: decl_count_total, op: ">", value: 20}
```

Declaration rules reference an entity per condition and support the derived
metric `share_of_counterparty` (the declarant's share of the consignee's
declarations):

```yaml
- rule_code: PRO_02_DEC
  scope: declaration
  severity: medium
  points: 3.0
  message: "Unusual declarant for consignee: {share_of_counterparty} share of {con_decls} declarations"
  spec:
    all:
      - {entity: con_t, metric: decl_count_total, op: ">", value: 40}
      - {entity: dec_t, metric: share_of_counterparty, op: "<=", value: 0.02}
```

Metric names, operators and entity types are allow-listed at validation time.
Values are bound as query parameters, so a rule can never inject SQL.

### Tables

- `profile_rule` — one row per `(rule_code, rule_version)`. `is_current` marks
  the active version (partial unique index enforces one per code); `rule_hash`
  drives versioning; `effective_from`/`effective_to` allow policy comparison.
- `entity_signal` — one row per `(as_of, entity, rule, version)` with severity,
  points, rendered message and `evidence` JSONB.
- `declaration_signal` — the same for a CusDec `instanceid`.
- `signal_run` — run-level status, mode, rule count and row counts.

### Execution

1. `rules sync` validates YAML and writes rules. A changed definition creates a
   new version and deactivates the previous one; unchanged rules are refreshed
   in place.
2. `signals run` selects active rules for the date and evaluates them:
   - **snapshot** mode uses `entity_metrics` (fast path, date equals the built
     snapshot);
   - **historical** mode materialises `eval_metrics` from the monthly facts and
     edges up to the date (completed months only), so backtests do not see the
     future.
   - Declaration rules materialise `eval_decl_head`/`eval_decl` for the requested
     declaration window and compile each entity group to an `EXISTS` clause.
3. Signals are deleted and re-inserted per `(as_of, rule)` inside one
   transaction, so a re-run is idempotent and a failed rule leaves the previous
   date's signals untouched.

### Commands

```bash
python main.py rules validate
python main.py rules sync
python main.py rules list [--history]

python main.py signals run --as-of 2026-12-31
python main.py signals run --as-of 2026-11-30 --mode historical \
    --declaration-from 2026-11-01 --declaration-to 2026-11-30
python main.py signals summary --as-of 2026-12-31
python main.py signals runs

python main.py explain --type con_t --id 100971100 --as-of 2026-12-31
python main.py explain --instanceid 15674406 --as-of 2026-11-30
```

`explain` returns the fired rules with interpolated messages and evidence, e.g.:

```
PRO_11 medium 2.00 | Concentrated HS portfolio: HHI 0.835068
PRO_02_DEC 3.00 | Unusual declarant for consignee: 0.012821 share of 78 declarations
```

### Measured behaviour (dev dataset)

| Run | Mode | Rules | Entity signals | Declaration signals | Time |
|---|---|---|---|---|---|
| as of 2026-12-31 | snapshot | 9 | 834 | 0 | 0.23 s |
| as of 2026-11-30, Nov window | historical | 9 | 3,216 | 49 | 24.6 s |

Re-running the same date produced the same 834 rows (idempotent). The zero
declaration result for December was confirmed by a direct candidate query.

### Governance notes

- `enabled: false` (or an `effective_to` in the past) removes a rule from runs
  without deleting its history.
- Signals reference the exact `rule_version` that produced them, so old results
  remain explainable after thresholds change.
- Minimum-sample guards belong in the rule spec (for example
  `decl_count_total > 40`), not in code.
- The legacy `rms_risk_flags` write path is replaced by these tables.

## 10. API and Dashboard

### SQL functions (primary API)

All consumers that already have database access should call these functions;
they share one versioned JSON contract (`schema_version`, `warning`):

| Function | Purpose |
|---|---|
| `fn_entity_profile(type, id, as_of)` | Current snapshot profile. |
| `fn_entity_profile_historical(type, id, as_of)` | Exact as-of profile from monthly facts. |
| `fn_cusdec_profile(instanceid, as_of)` | Declaration header + profile of each entity on it. |
| `fn_entity_signals(type, id, as_of)` | Fired rules, points, messages and evidence. |
| `fn_cusdec_signals(instanceid, as_of)` | Declaration signals plus entity signals for its keys. |
| `fn_signal_summary(as_of)` | Signal counts and points by rule and scope. |

```sql
SELECT profiles_schema.fn_entity_signals('con_t', '100971100', DATE '2026-12-31');
SELECT profiles_schema.fn_cusdec_signals(15674406, DATE '2026-11-30');
SELECT profiles_schema.fn_signal_summary(DATE '2026-12-31');
```

### Dashboard and JSON endpoints (`rms-central-command`)

The control-plane dashboard includes a **Risk Profiles** group:

- `/profiles` — as-of summary by rule, recent signal runs, highest-point
  signals, and entity/declaration lookups that render the profile plus fired
  rules with evidence.
- `/profiles/rules` — current (or all) rule versions, scope, severity, points,
  enabled state and spec JSON.
- `GET /api/profiles/{type}/{id}?as_of=YYYY-MM-DD`
- `GET /api/profiles/cusdec/{instanceid}?as_of=YYYY-MM-DD`
- `GET /api/profiles/signals/summary?as_of=YYYY-MM-DD`
- `GET /api/profiles/rules?history=0|1`

These routes sit behind the dashboard session auth and the `profiles` /
`profiles_rules` permission tabs. They exist for the UI and authenticated LAN
consumers; services should prefer the SQL functions.

Grant the dashboard role read access with
`deployment/profiles_reader_grants.sql` (`USAGE` on the schema, `SELECT` on
tables, `EXECUTE` on functions).

Verified live with FastAPI 0.115.6: the two pages and all JSON endpoints return
200 against a populated `profiles_schema`, and an entity lookup renders its
signal message and evidence.


## 11. Security and Compliance

- Credentials are **not** stored in YAML. `config/connections.yaml` uses
  `${RMDB_*}` placeholders resolved from `.env` or the process environment.
- `.env` is git-ignored; production should supply it via a protected systemd
  `EnvironmentFile` owned by root.
- Use a least-privilege role: `SELECT` on `rmdb_schema`, `CREATE`/`INSERT`/
  `UPDATE`/`DELETE` on `profiles_schema` only.
- Profiles store **company-level** keys (TIN, supplier id, HS, country, port) and
  aggregated values. They do not copy personal data from `rms-individuals`.
- Run logs contain counts and error text, not declaration contents.
- Restrict `psql` access to `profiles_schema` for analysts; it is aggregate data
  but still commercially sensitive.

## 12. Maintenance and Troubleshooting

### Routine checks

```bash
python main.py status
python main.py verify --month 2026-04
```

- `status` shows edge/fact/metric row counts, watermark and the last 10 runs.
- `verify` must print `"passed": true`; it reconciles source declarations and
  value against the built consignee facts.

### Rebuild a month

```bash
python main.py build --from 2026-03 --to 2026-03
```

Safe at any time: the month is replaced atomically.

### Recompute metrics only

```bash
python main.py refresh-metrics --all
```

### Vacuum / analyze

Partition replacement creates dead tuples. The default autovacuum is usually
sufficient; after a large backfill run:

```sql
VACUUM (ANALYZE) profiles_schema.entity_edge_period;
VACUUM (ANALYZE) profiles_schema.entity_edge;
VACUUM (ANALYZE) profiles_schema.entity_period_fact;
VACUUM (ANALYZE) profiles_schema.entity_metrics;
```

### Common problems

| Symptom | Cause / fix |
|---|---|
| `database "rmdb" does not exist` | `.env` points at the wrong database. Use `rmdb` in production, `rmdb_dev` on a development workstation. |
| `password authentication failed` | Wrong user for the environment (`rmdb_readonly` cannot write). Use the write role. |
| Build logs "No source declarations for YYYY-MM - skipped" | The month predates RMDB coverage or ETL has not loaded it. Nothing is deleted. |
| `verify` fails `consignee_declarations` / `consignee_value` | Source changed after the build, or the population filter changed. Rebuild the month. |
| `verify` fails `no_null_keys` | Staging normalisation regression; check `STAGE_DECL` `nullif(...)`. |
| Supplier metrics are zero | `rms-suppliers` has not populated `supplier_master_id` for that period; run `explain-population` to confirm coverage. |
| Build is slow | Reduce the range, raise `work_mem` for the session, and ensure indexes exist on `sad_item(instanceid)`. |

### Design notes for maintainers

- `entity_edge_period` is the **only** source of edge facts. Never write to it
  outside `build_period`.
- `entity_edge` is a convenience rollup; it must always equal the sum of
  partitions for its keys. Rebuilt months refresh exactly those keys.
- `decl_count` is distinct declarations; `item_count` is lines. Do not mix them.
- Pairs are stored in canonical order (`type_a < type_b`). The builder binds the
  declaration side of a declaration/item pair explicitly (`PAIR_ITEM_DECL` when
  the item type sorts first), so labels and values always agree.
- Leaving `enabled: false` keeps history; `--purge` is destructive and should be
  reviewed.

## Attribution

*Administrative context — separate from the operational sections above.*

> **Developer** — **Uvindu Perera**, Superintendent of Customs, **Risk Management Directorate**.
>
> **Modernization context** — **rms-profiles** is part of the programme to retire legacy **Java** components of the **Automated Risk Management System (ARMS)** in favour of service-oriented Python applications. It replaces the legacy `RMS_Profiler` and the in-memory profile engine by storing entity behaviour facts in PostgreSQL and exposing them through a versioned lookup API, with idempotent monthly builds, explicit as-of semantics, and configuration-driven entity types. It is designed for scheduled and on-demand runs on institutional production hosts under systemd, alongside `rmdb-etl`, `rmdb-analytics`, `rms-individuals`, `rms-suppliers` and `rms-ratings`.

