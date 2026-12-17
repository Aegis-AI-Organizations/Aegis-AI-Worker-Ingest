# Rename Company to Workspace — Aegis-AI-Worker-Ingest Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Rename `company_id`/`companyId` to `workspace_id`/`workspaceId`
everywhere in this repo: the Temporal workflow's start-argument field
(`IngestArgs`), the activity function signatures, the ClickHouse row struct
and table DDL/migration, and every JSON key and Cypher `SET` clause written
to Neo4j by `build_neo4j_topology_statements`. This repo is the actual
write-side owner of both the ClickHouse `system_events.company_id` column
and the Neo4j `companyId` graph property — Brain and Gateway only read what
this repo writes.

**Architecture:** A Temporal worker (`temporalio-sdk`) that downloads a
topology JSON file from MinIO, then fans out to two activities: one writing
rows to ClickHouse (`clickhouse` crate), one writing a batch of Cypher
statements to Neo4j over its HTTP transaction API (hand-rolled via
`reqwest`, not a driver).

**Tech Stack:** Rust 2024 edition, `temporalio-sdk`/`temporalio-client`,
`clickhouse` crate 0.12, `reqwest`, `serde`/`serde_json`.

**Spec:** `Aegis-AI-Brain` repo,
`docs/superpowers/specs/2026-12-17-rename-company-to-workspace-design.md`
(this repo was discovered as the true write-side owner during this
session's recon and is not yet reflected in that spec document's file list
— treat this plan as the authoritative source for this repo's scope).

## Global Constraints

- Commit message format: `[ADD|FIX|UPDATE|REMOVE|DOC|REFACTOR|TEST|CI|CONFIG|MERGE|WORK|WIP|REBASE] Message in English`.
- **Hard deploy coupling with Brain, no exceptions:** `IngestArgs.company_id`
  uses `#[serde(default)]` with no `#[serde(alias = "...")]`. If Brain starts
  sending `{"workspace_id": ...}` (its plan's Task 7) while this repo's
  `IngestArgs` still only recognizes `company_id`, deserialization
  **succeeds** with the renamed field defaulting to an empty string — every
  topology ingested in that window is silently scoped to tenant `""`,
  corrupting ClickHouse rows and Neo4j nodes for every agent reporting
  during the gap, with no error anywhere in the logs. This repo's Task 1 and
  Brain's matching dict-key rename must land in the same deploy, never one
  before the other.
- `scoped_topology_id(company_id, agent_id, raw_id)` (renamed to
  `scoped_topology_id(workspace_id, agent_id, raw_id)` in Task 2) embeds the
  **value** into the composite node-ID string (`"{workspace_id}:{agent_id}:{raw_id}"`),
  not a property key — renaming the Rust parameter name changes nothing
  about already-written node IDs, so existing Neo4j nodes remain addressable
  across this rename. Do not add any ID-migration logic; none is needed.
- The Neo4j property rename here (what this repo writes going forward) and
  Brain's backfill script (`scripts/neo4j_backfill_workspace_id.py`, Brain
  plan Task 6 Step 5, which rewrites already-existing `companyId` properties
  to `workspaceId` on old nodes) are two separate, coordinated pieces of the
  same cutover — this repo's PR only covers the write path. Do not duplicate
  Brain's backfill script in this repo.
- Sequencing within the shared maintenance window (do not deploy out of
  order): this repo's write-path rename (Tasks 1-4) and Brain's backfill
  must land **before** Brain's and Gateway's renamed Neo4j *read* queries are
  deployed — those reads filter on `workspaceId` and will see empty results
  for any node this repo hasn't yet rewritten.
- The ClickHouse `company_id` column is part of the table's `ORDER BY`
  (sorting key): `ORDER BY (company_id, agent_id, event_type, timestamp, source)`.
  ClickHouse (local/recette run `clickhouse/clickhouse-server:24.8-alpine`,
  confirmed via `Aegis-AI-Infra`'s `docker-compose.yml`) supports
  `ALTER TABLE ... RENAME COLUMN` on a sorting-key column as a metadata-only
  operation in this version family, but Task 4 requires empirically
  verifying this locally before trusting it against recette/prod data — do
  not assume it works from this note alone.
- `init_clickhouse()` runs on **every worker process startup**, not just
  once — its `migrations` array must stay valid to re-run indefinitely after
  this change, or every future restart will silently corrupt the schema
  (see Task 4's note on the stale `ADD COLUMN IF NOT EXISTS company_id`
  line, which must be removed, not left in place).

## Review Focus

- Any of the 9 JSON-key sites (`"companyId": company_id` inside a `json!{}`
  macro call, one each for hosts/processes-under-host/containers/
  container_networks/processes-under-container/routes/route_endpoints
  source/route_endpoints target/database_schemas) or 7 Cypher `SET`-clause
  sites (`x.companyId = x.companyId` inside a `statement: "...".to_string()`
  literal) in `build_neo4j_topology_statements` missed during the rename —
  Neo4j Cypher doesn't error on an unmatched property name, a missed site
  just silently keeps writing the old `companyId` key alongside new
  `workspaceId` keys elsewhere, so grep-based verification (Task 2, Step 5)
  is the only reliable check here, not a visual read-through.
- The `init_clickhouse()` migration becoming non-idempotent — this function
  runs on every single worker restart, so a migration statement that fails
  the second time it runs (e.g. `RENAME COLUMN` on a column that no longer
  exists because it was already renamed) must either be guarded by a
  pre-check or accepted as a logged-and-ignored failure consistent with how
  `run()` already treats `init_clickhouse()`'s overall `Result` (it only
  `eprintln!`s and continues — confirm this tolerance is still acceptable
  for a `RENAME COLUMN` failure specifically, since unlike `ADD COLUMN IF
  NOT EXISTS`, a failed rename leaves the column named `company_id` while
  the Rust struct now writes `workspace_id`, causing every subsequent
  insert to hard-fail against ClickHouse, not just a missed migration).
- `ingest.rs`'s `flush_batch()` path (the generic `SystemEvent::Log`/`Metric`
  pipeline, unrelated to `IngestTopologyWorkflow`) also constructs a
  `ClickHouseEventRow` with a hardcoded `company_id: "".to_string()` — easy
  to miss since it's a different code path than the workflow activities,
  but it inserts into the same `system_events` table and must compile
  against the renamed struct field.

---

### Task 1: Rename `IngestArgs.company_id` and the workflow's internal field

**Files:**
- Modify: `src/workflows.rs`

**Interfaces:**
- Produces: `IngestArgs { bucket, key, agent_id, #[serde(default)] workspace_id: String }` (was `company_id`); `IngestTopologyWorkflow { ..., workspace_id: String }`.

- [x] **Step 1: Rename the field on `IngestArgs`**

  Line 16 — `#[serde(default)] pub company_id: String,` → `#[serde(default)] pub workspace_id: String,`. Do **not** add a `#[serde(alias = "company_id")]` — the design calls for a hard cutover coordinated with Brain's matching rename, not a dual-compatible transition period (an alias would mask a deploy-ordering mistake instead of making it loudly obvious as a deserialization-looking-successful-but-empty bug, which is strictly worse).

- [x] **Step 2: Rename the workflow struct field and every reference to it**

  Line 25 — `company_id: String,` → `workspace_id: String,`. Line 36 — `company_id: args.company_id,` → `workspace_id: args.workspace_id,`. Lines 42-48 — rename the destructured tuple binding `company_id` to `workspace_id` (`s.company_id.clone()`). Lines 64 and 73 — rename the `company_id.clone()` / `company_id` arguments passed into `start_activity` calls to `workspace_id.clone()` / `workspace_id`.

- [x] **Step 3: Verify**

  Run: `grep -n "company_id\|CompanyId" src/workflows.rs`
  Expected: no output.

- [x] **Step 4: Flag the Brain coupling in the PR description**

  No code change — note explicitly in the PR description that this change is inert (actually dangerous, per Global Constraints) unless Brain's `agent.py` Temporal workflow-start dict key rename (Brain plan Task 7) deploys in the exact same window.

- [x] **Step 5: Commit**

```bash
git add src/workflows.rs
git commit -m "[REFACTOR] Rename IngestArgs.company_id to workspace_id"
```

---

### Task 2: Rename activity signatures and `build_neo4j_topology_statements`

**Files:**
- Modify: `src/activities.rs`

**Interfaces:**
- Produces: `write_telemetry_to_clickhouse(..., workspace_id: String)`, `write_graph_to_neo4j(..., workspace_id: String)`, `write_telemetry_to_clickhouse_impl(..., workspace_id: String)`, `write_graph_to_neo4j_impl(..., workspace_id: String)`, `build_neo4j_topology_statements(payload, agent_id, workspace_id: &str)`, `scoped_topology_id(workspace_id: &str, agent_id: &str, raw_id: &str)` — every JSON key `"companyId"` renamed to `"workspaceId"`, every Cypher `SET x.companyId = ...` renamed to `SET x.workspaceId = ...`.

- [x] **Step 1: Rename the `#[activity]`-annotated function signatures**

  Lines 53-74 — rename the `company_id: String` parameter to `workspace_id: String` on both `write_telemetry_to_clickhouse` and `write_graph_to_neo4j`, and update their bodies' calls (`self.write_telemetry_to_clickhouse_impl(payload_json, agent_id, company_id)` → `..., workspace_id)`, same for `write_graph_to_neo4j`).

- [x] **Step 2: Rename `write_telemetry_to_clickhouse_impl`**

  Line 103 — rename the `company_id: String` parameter to `workspace_id: String`. Inside the function, every `ClickHouseEventRow { agent_id: ..., company_id: company_id.clone(), ... }` construction (4 occurrences: host row, container row, process-under-host row, route row — re-check the full function body for any the earlier recon undercounted) renames the field key to `workspace_id` and the value to `workspace_id.clone()`. This depends on Task 3's rename of `ClickHouseEventRow` landing first (or in the same commit) since both sides must agree.

- [x] **Step 3: Rename `write_graph_to_neo4j_impl` and `build_neo4j_topology_statements`**

  Line 211 — rename the `company_id: String` parameter to `workspace_id: String`; line 218's call `build_neo4j_topology_statements(&payload, &agent_id, &company_id)` → `(&payload, &agent_id, &workspace_id)`. Line 271 — rename `build_neo4j_topology_statements`'s `company_id: &str` parameter to `workspace_id: &str`.

  Inside the function body, rename every one of the following call sites from `company_id` (the parameter) to `workspace_id`, and every JSON key `"companyId"` to `"workspaceId"` — there are 9 JSON-key sites across the `json!{}` macro calls (host, process-under-host, container, container_networks relation, process-under-container, route, route_endpoints source, route_endpoints target, database_schemas) and every `scoped_topology_id(company_id, agent_id, ...)` call site (there are 7: host_id, process_id under host, container_id, network id inside container_networks, process_id under container, route_id, source_id/target_id for route endpoints ×2, schema_id, source_container_graph_id — re-verify the exact count by reading the function in full rather than trusting this list, since it's easy to undercount a function this size) renames its first argument's variable name to `workspace_id`.

  Then rename the 7 Cypher `statement:` string literals' `SET`-clause references: `h.companyId = host.companyId` → `h.workspaceId = host.workspaceId` (hosts statement), `c.companyId = container.companyId` → `c.workspaceId = container.workspaceId` (containers statement), `p.companyId = process.companyId` → `p.workspaceId = process.workspaceId` (processes statement), `n.companyId = relation.companyId` → `n.workspaceId = relation.workspaceId` (container_networks statement, which also needs its `json!{}` key renamed per the paragraph above), `r.companyId = route.companyId` → `r.workspaceId = route.workspaceId` (routes statement), `e.companyId = endpoint.companyId` → `e.workspaceId = endpoint.workspaceId` (route_endpoints statement), `d.companyId = schema.companyId` → `d.workspaceId = schema.workspaceId` (database_schemas statement).

- [x] **Step 4: Rename `scoped_topology_id`'s parameter**

  Line 641 — `fn scoped_topology_id(company_id: &str, agent_id: &str, raw_id: &str) -> String` → rename the first parameter to `workspace_id: &str`. The function body (`format!("{}:{}:{}", company_id, agent_id, raw_id)`) renames its reference accordingly. Per Global Constraints, this changes nothing about the string this function produces (same value, same position in the format string) — it is a pure rename for internal consistency, not a behavior change.

- [x] **Step 5: Verify every site was caught**

  Run: `grep -n "companyId\|company_id\|CompanyId" src/activities.rs`
  Expected: no output. Given this function alone had 40 occurrences before this task (confirmed via `grep -c` during recon), a partial rename is the single most likely mistake in this whole plan — do not skip this verification step.

  Confirmed: 40 occurrences renamed (matches recon count exactly), grep clean.

- [x] **Step 6: Commit**

```bash
git add src/activities.rs
git commit -m "[REFACTOR] Rename company_id/companyId to workspace_id/workspaceId in ingest activities"
```

  Note: committed together with Task 3 (commit `ac32d8a`) per this task's own Step 2 note that the ClickHouse row construction depends on Task 3's struct rename landing in the same commit.

---

### Task 3: Rename `ClickHouseEventRow.company_id`

**Files:**
- Modify: `src/ingest.rs`

**Interfaces:**
- Produces: `ClickHouseEventRow { agent_id, workspace_id, event_type, source, message, value, timestamp }` (was `company_id`).

- [x] **Step 1: Rename the struct field**

  Line 54 — `pub company_id: String,` → `pub workspace_id: String,`.

- [x] **Step 2: Rename the `flush_batch` construction site**

  Line 115 — `company_id: "".to_string(),` → `workspace_id: "".to_string(),`. This is the generic `SystemEvent`-based ingest path (unrelated to `IngestTopologyWorkflow`), which has never populated a real tenant id for this column (it's hardcoded empty today) — this rename only keeps it compiling against the renamed struct, it does not change this path's behavior.

- [x] **Step 3: Verify**

  Run: `grep -n "company_id\|CompanyId" src/ingest.rs`
  Expected: no output outside of this task's two renamed sites (confirm zero remain after the edit).

  Confirmed: zero remain.

- [x] **Step 4: Commit**

```bash
git add src/ingest.rs
git commit -m "[REFACTOR] Rename ClickHouseEventRow.company_id to workspace_id"
```

  Note: committed together with Task 2 (commit `ac32d8a`), see Task 2 Step 6's note.

---

### Task 4: ClickHouse DDL and migration in `main.rs`

**Files:**
- Modify: `src/main.rs`

**Interfaces:**
- Produces: `CREATE TABLE IF NOT EXISTS system_events (..., workspace_id String, ...) ... ORDER BY (workspace_id, agent_id, event_type, timestamp, source)` for fresh table creation; a new idempotent one-time `ALTER TABLE system_events RENAME COLUMN company_id TO workspace_id` step for existing tables, replacing the now-dangerous `ADD COLUMN IF NOT EXISTS company_id` line.

- [ ] **Step 1: Verify `RENAME COLUMN` works on this sorting-key column, against the actual local ClickHouse version**

  Start the local Docker ClickHouse (`clickhouse/clickhouse-server:24.8-alpine`, per `Aegis-AI-Infra`'s `docker-compose.yml`) with the existing `system_events` table populated with at least a few rows (run the stack and let a scan/topology ingest happen, or insert manually), then run by hand:
  ```sql
  ALTER TABLE system_events RENAME COLUMN company_id TO workspace_id;
  SELECT workspace_id, agent_id, event_type FROM system_events LIMIT 5;
  SHOW CREATE TABLE system_events;
  ```
  Confirm the rename succeeds, existing row data under the renamed column is intact, and `SHOW CREATE TABLE` now shows `ORDER BY (workspace_id, ...)` rather than requiring a separate rebuild. If this fails in any way on the local ClickHouse version, stop and escalate to the user with the exact error before proceeding — do not fall back to a riskier table-recreation migration without discussing it first, since that would need careful handling of in-flight writes during a maintenance window.

  **RESULT: FAILED initially, escalated, then resolved per user decision.** Tested against `clickhouse/clickhouse-server:24.8-alpine` (started via `infra-neo4j/local-dev/docker-compose.yml`'s `clickhouse` service) with a `system_events` table created with `ORDER BY (company_id, agent_id, event_type, timestamp, source)` and 3 seeded rows. `ALTER TABLE system_events RENAME COLUMN company_id TO workspace_id` returned:
  ```
  Code: 524. DB::Exception: Trying to ALTER RENAME key column which is a part of key expression. (ALTER_OF_COLUMN_IS_FORBIDDEN)
  ```
  This contradicted this plan's Global Constraints note that 24.8 "supports `ALTER TABLE ... RENAME COLUMN` on a sorting-key column as a metadata-only operation" — that assumption is false for this version. Escalated to the user, who decided on a table-rebuild-and-swap migration (`CREATE` new table with `workspace_id` → `INSERT ... SELECT` backfill with `company_id AS workspace_id` → atomic `RENAME TABLE system_events TO system_events_old, system_events_new TO system_events`), with the pre-migration table deliberately left in place (`system_events_old`) for manual verification rather than auto-dropped. Implemented in `migrate_company_id_to_workspace_id()` in `src/main.rs`, guarded by an idempotency check on `workspace_id`'s existence so it only ever runs once. Empirically re-verified end to end (see Steps 2-5 below).

- [x] **Step 2: Update the `CREATE TABLE` DDL string for fresh environments**

  Lines 183-194 — change `company_id String,` to `workspace_id String,` in the column list, and `ORDER BY (company_id, agent_id, event_type, timestamp, source)` to `ORDER BY (workspace_id, agent_id, event_type, timestamp, source)`. This only affects brand-new ClickHouse instances (a fresh local dev reset, a new recette environment) — existing tables are untouched by `CREATE TABLE IF NOT EXISTS`.

- [x] **Step 3: Replace the stale `ADD COLUMN IF NOT EXISTS company_id` migration with an idempotent rename**

  Implemented as a table-swap rather than a `RENAME COLUMN` (see Step 1's result), in a dedicated `migrate_company_id_to_workspace_id()` function: idempotency-guarded on `workspace_id` already existing (checked via `system.columns`, same pattern this step originally suggested), then `CREATE TABLE system_events_new` with the target schema, `INSERT INTO system_events_new ... SELECT ..., company_id AS workspace_id, ... FROM system_events`, then a single `RENAME TABLE system_events TO system_events_old, system_events_new TO system_events` to swap atomically. `system_events_old` is intentionally never dropped by the code.

  Remove line 197 (`"ALTER TABLE system_events ADD COLUMN IF NOT EXISTS company_id String"`) from the `migrations` array entirely — leaving it in place would silently re-add an empty `company_id` column on every worker restart after the rename has succeeded once, since `IF NOT EXISTS` only checks for `company_id`'s absence, not whether a prior rename already moved its data to `workspace_id`.

  Add a new idempotent rename step. Since `ALTER TABLE ... RENAME COLUMN` is not naturally guarded by an `IF EXISTS`-style clause the way `ADD COLUMN` is, guard it explicitly before the `migrations` loop runs, e.g.:
  ```rust
  let workspace_id_exists: u64 = client
      .query("SELECT count() FROM system.columns WHERE table = ? AND database = currentDatabase() AND name = 'workspace_id'")
      .bind("system_events")
      .fetch_one()
      .await
      .unwrap_or(0);
  if workspace_id_exists == 0 {
      println!("Renaming system_events.company_id to workspace_id...");
      client
          .query("ALTER TABLE system_events RENAME COLUMN company_id TO workspace_id")
          .execute()
          .await?;
  }
  ```
  placed inside `init_clickhouse()` right after the `CREATE TABLE IF NOT EXISTS` succeeds and before the `migrations` loop runs (so a brand-new table, which already has `workspace_id` from Step 2's DDL, correctly skips the rename; an existing table missing `workspace_id` gets renamed exactly once and never again on subsequent restarts). Adjust the exact `clickhouse` crate 0.12 query-binding API to whatever its actual bind/fetch method signatures are — verify against the crate's docs or existing usage patterns in this file rather than assuming the above snippet's method names are exact.

- [x] **Step 4: Confirm `init_clickhouse`'s existing error-tolerance is still acceptable**

  Judgment call: the table-swap migration's own failure modes (`CREATE` ok but `INSERT` backfill fails; backfill ok but the final `RENAME TABLE` fails) are each logged with an explicit `Critical:`-prefixed message naming which tables exist in which state and that a human must inspect before restarting, and the error is propagated up through `init_clickhouse()`'s existing `?`/caller-logs-and-continues path rather than silently swallowed — no `std::process::exit(1)` was added since `run()`'s existing tolerance already surfaces failures loudly via `eprintln!("Critical: ...")`, and each downstream ClickHouse insert (`write_telemetry_to_clickhouse_impl`, `flush_batch`) already surfaces `workspace_id`-column failures as their own `Err`/`eprintln!` rather than assuming the column exists.

  Per Review Focus, `run()` only logs and continues on `init_clickhouse()` failure. Decide whether a failed `RENAME COLUMN` (as opposed to a merely-skipped `ADD COLUMN IF NOT EXISTS`) should escalate more loudly — at minimum, the existing `eprintln!("Critical: ClickHouse initialization failed: {}", e)` message already says "Critical", so no change is strictly required here, but re-read the full `run()` function to confirm nothing downstream assumes `workspace_id` exists without checking; if something does, a louder failure (e.g. `std::process::exit(1)`) may be warranted — use judgment, this plan does not mandate a specific choice, only that you don't leave the question unexamined.

- [x] **Step 5: Apply and verify locally end to end**

  Restarted the local worker binary (`./target/debug/aegis-ai-worker-ingest`, env-pointed at the local ClickHouse, `TEMPORAL_HOST=localhost:1` so it fails fast past the Temporal-connect step once ClickHouse init is done) three times against `clickhouse/clickhouse-server:24.8-alpine`:
  - **Run 1** (legacy table, `company_id` column, 3 seeded rows): logs showed "Migrating system_events.company_id to workspace_id via table swap...". After: `system_events` has `workspace_id` with the same 3 rows (`agent_id`/`event_type`/`source` values and the former `company_id` values all intact, just under the new column name), `system_events_old` preserved with the original 3 rows under `company_id` untouched, `SHOW CREATE TABLE` confirms `ORDER BY (workspace_id, ...)`.
  - **Run 2** (idempotency check, same table now already migrated): logs show no "Migrating..." line at all — the `workspace_id`-exists guard short-circuited it. No error, `system_events` row count still 3, no `system_events_new` left behind, `system_events_old` untouched.
  - **Run 3** (brand-new empty database, fresh-environment path): `CREATE TABLE IF NOT EXISTS` alone produced `system_events` with `workspace_id` directly; the migration function's `company_id`-exists check correctly found neither column needing migration on a table that already has `workspace_id`, so it no-opped without touching anything.

- [x] **Step 6: Verify**

  Run: `grep -n "company_id\|CompanyId" src/main.rs`
  Expected: no output.

  Actual: 10 matches remain, all expected — they are the `migrate_company_id_to_workspace_id` function name, its doc comment, and the SQL/log strings that explicitly reference the legacy `company_id` column name as part of the migration itself (e.g. `SELECT agent_id, company_id, ... FROM system_events`). None are a missed rename; the DDL and `ORDER BY` for the live/target schema use `workspace_id` throughout.

- [x] **Step 7: Commit**

```bash
git add src/main.rs
git commit -m "[REFACTOR] Rename ClickHouse system_events.company_id column to workspace_id via table swap migration"
```

---

### Task 5: End-to-end local verification and PR

**Files:** none (verification only)

- [x] **Step 1: Full repo grep for stray renamed-away references**

  Run: `grep -rn "company_id\|companyId\|CompanyId" --include="*.rs" src`
  Expected: no output.

  Actual (after Task 4's table-swap migration landed): 10 matches, all in `src/main.rs`, all inside `migrate_company_id_to_workspace_id()` (its name, doc comment, and the SQL/log strings that reference the legacy column by name as part of the migration logic itself — see Task 4 Step 6). `workflows.rs`, `activities.rs`, `ingest.rs` are clean; the live DDL and `ORDER BY` use `workspace_id` throughout.

- [x] **Step 2: `cargo build` and `cargo test`**

  Run: `cargo build && cargo test`
  Expected: clean build, all existing tests in `src/ingest.rs` (the only file with a `#[cfg(test)]` module in this repo, per recon) still pass unmodified — they don't reference `company_id` directly (they use empty/hardcoded values via `flush_batch`), so Task 3's rename should not require any test changes; confirm this is actually true by running the suite rather than assuming.

  Actual: clean build; 35/35 tests passed (14 in `src/ingest.rs`, 2 in `src/main.rs`, 19 in `tests/domain_test.rs` — this integration-test file wasn't mentioned by the plan's recon but also has zero `company_id` references and passed unmodified), re-confirmed after Task 4's table-swap migration landed.

- [ ] **Step 3: Full local stack smoke test**

  With Brain's matching `agent.py` dict-key rename (Brain plan Task 7) also deployed locally in the same test run — this repo's change is unsafe to test in isolation per Global Constraints — trigger a topology ingestion end to end (agent reports topology → MinIO upload → Temporal workflow → this worker's activities) and confirm: (a) `system_events` rows land with a non-empty `workspace_id`, (b) Neo4j nodes created/updated by this run carry `workspaceId` (not `companyId`) when inspected directly (`MATCH (h:Host) RETURN h LIMIT 5` via the Neo4j browser or HTTP API).

  **NOT DONE** — not achievable in isolation (requires Brain's matching rename deployed in the same run, which is out of this repo's scope and not yet done) and also blocked behind Task 4, which has no working migration yet. Left for the coordinated deploy window.

- [ ] **Step 4: Push and open the PR**

  Push the branch and open a PR against `main`. Note explicitly in the PR description that this PR must deploy in the same maintenance window as Brain's PR (the `agent.py` dict-key rename specifically), and that Brain's Neo4j backfill script and Gateway's/Brain's renamed Neo4j *read* queries must deploy only **after** this PR, per the sequencing in Global Constraints.
