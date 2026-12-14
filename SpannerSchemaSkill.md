---
name: spanner-oltp-schema-review
description: >-
  Audits, reviews, and optimizes Google Cloud Spanner OLTP schemas (GoogleSQL
  and PostgreSQL DDL) for scalability, low latency, and cost efficiency. Use
  when reviewing existing Spanner DDL, migrating relational or NoSQL/MongoDB
  models to Cloud Spanner, auditing primary keys and write hotspots, evaluating
  interleaved tables, optimizing secondary indexes (over-indexing, STORING,
  NULL_FILTERED), designing JSON/ARRAY columns, configuring Row Deletion
  Policies (TTL) and Change Streams, diagnosing lock contention, or setting up
  Fine-Grained Access Control (FGAC) for multi-team access. Do not use for
  Spanner Graph property-graph topology design (use
  spanner-graph-schema-best-practices) or general instance provisioning (use
  spanner-basics).
license: Apache-2.0
metadata:
  version: "1.0.0"
  category: Databases
---

# Cloud Spanner OLTP Schema Review & Optimization

Perform a structured, production-grade audit of a Google Cloud Spanner OLTP
schema (GoogleSQL or PostgreSQL dialect) and produce prioritized, concrete DDL
recommendations grounded in Cloud Spanner's distributed architecture.

## Safety & Verification Rules

- **Never Mutate Live Databases Without Explicit Confirmation:** Do not run
  `gcloud spanner databases ddl update`, `create`, or `delete` (or MCP write
  tools) against any remote Spanner instance without explicit human approval.
  Output the proposed DDL diff and exact command for review first.
- **Inspect Real DDL — Never Guess:** When reviewing an existing database, fetch
  the live schema read-only before making recommendations:
  - Via `gcloud`:
    ```bash
    gcloud spanner databases ddl describe <DATABASE_ID> \
      --instance=<INSTANCE_ID> --project=<PROJECT_ID>
    ```
  - Or via the official Spanner MCP server tool `get_database_ddl`
    (from `https://github.com/GoogleCloudPlatform/spanner-plugin`).
  - If database access is unavailable, ask the user for the DDL file or pasted
    schema rather than reconstructing tables from prose.
- **Validate Before Applying:** Always recommend validating refactored DDL on
  the local Spanner Emulator or a temporary empty test database before applying
  to staging or production.

---

## Step 1: Capture Workload & Schema Context

Before auditing the DDL, identify (or explicitly state your assumptions for) the
following workload parameters:

1. **Dialect:** GoogleSQL or PostgreSQL.
2. **Scale & Growth:** Current and 12–24 month projected storage size, row
   counts per table, and expected child-row fan-out per parent entity.
3. **Throughput & Payload:** Steady-state and burst read QPS, write QPS, **rows
   returned per second**, and **read/write network throughput (MB/s)** (high
   multi-row egress often drives sizing even on small databases).
4. **Top 5–10 OLTP Access Patterns:** Exact `WHERE`, `JOIN`, `ORDER BY`, and
   pagination patterns for latency-sensitive paths, plus target p95/p99 SLAs.
5. **Tenancy & Skew:** Single-tenant vs. shared multi-tenant; check for
   mega-tenants or ephemeral burst workloads.
6. **Lifecycle, Archival & Downstream Consumers:** Retention/TTL needs, audit
   history requirements, and whether downstream services consume via Change
   Streams, APIs, or direct SQL views.

---

## Step 2: Run the 10-Domain OLTP Schema Audit

Evaluate every table, index, view, and change stream in the DDL against the
following 10 domains. Assign each finding a severity: **`P0 Critical`**
(hotspot, lock bottleneck, hard limit, or irreversible structural mistake),
**`P1 High`** (material latency, write amplification, or unbounded storage
growth), or **`P2 Optimization`** (best-practice cleanup or future-proofing).

### Domain 1: Primary Key Design, Hotspotting & Immutability

Spanner lexicographically orders rows by primary key and assigns contiguous key
ranges ("splits") to servers.

- **Flag Monotonic Leading Keys (`P0 Critical`):**
  - Never lead a write-active table's primary key with a monotonically
    increasing/decreasing value (`TIMESTAMP`, `allow_commit_timestamp`, or
    sequential integer IDs). All inserts hit the same right-edge split.
  - **Fix options:**
    1. **Native `UUID` (v4)** (16 bytes; prefer over `STRING(36)` to keep
       primary and secondary index keys compact).
    2. **Bit-reversed sequence (`BIT_REVERSED_POSITIVE`)** for `INT64` IDs.
    3. **Composite key with high-cardinality non-monotonic prefix** (e.g.,
       `PRIMARY KEY (entity_id, event_ts DESC)`).
    4. **Hashed shard prefix** (e.g., `FARM_FINGERPRINT` or `MOD(hash, N)`) when
       natural keys are sequential.
- **Flag Mutable Business Attributes in Primary Keys (`P0 Critical`):**
  - Primary keys in Spanner are **immutable**. Updating a PK column requires
    `DELETE` + `INSERT` across the parent row and all interleaved child rows
    (and emits delete+insert events on Change Streams instead of an update).
  - If an entity can transfer between tenants, accounts, or regions (e.g.,
    re-assigning `tenant_id` or `account_id`), **do not** put that mutable
    column in the primary key. Key the table by an immutable surrogate ID
    (`entity_id`) and index the mutable attribute via a covering secondary index.
- **Check Key Compactness (`P1 High`):**
  - Every secondary index automatically stores all base-table primary key
    columns. Oversized composite `STRING` primary keys bloat every index. Stay
    far below the **8 KiB** key size and **16-column** key hard limits.

### Domain 2: Interleaving Strategy & Split-Size Guardrails

Interleaving physically co-locates child rows directly beneath their parent row
on the same Spanner split, turning distributed joins into local reads.

- **Identify Interleaving Candidates (`P1 High`):**
  - Look for strict `1:N` parent-child tables frequently queried or mutated
    together (e.g., `devices` → `device_licenses`, `device_applications`,
    `device_api_keys`).
  - Use `INTERLEAVE IN PARENT <Parent> ON DELETE CASCADE` when child rows cannot
    exist without the parent, or `INTERLEAVE IN <Parent>` when co-location is
    desired without enforcing parent row existence:

    ```sql
    CREATE TABLE DeviceApplications (
      device_id   STRING(64) NOT NULL,
      product_id  STRING(64) NOT NULL,
      status      STRING(32) NOT NULL,
      updated_at  TIMESTAMP OPTIONS (allow_commit_timestamp = true),
    ) PRIMARY KEY (device_id, product_id),
      INTERLEAVE IN PARENT Devices ON DELETE CASCADE;
    ```

- **Guardrail — Never Interleave Under Mega-Tenant Parents (`P0 Critical`):**
  - Data locality is only preserved while a parent row and all of its
    interleaved descendants stay below Spanner's split size boundary (keep
    parent subtrees well under ~4–8 GiB) and free of single-parent hotspots.
  - **Do NOT** interleave large entity tables (e.g., `Devices` or `Orders`)
    under a `Tenants` table if enterprise tenants can hold tens of thousands of
    rows or absorb concentrated write bursts.
- **Keep Interleaving Depth Shallow (`P2 Optimization`):**
  - Hard limit is **7 levels**; best practice is **1–3 levels** to avoid deep
    composite keys and complex cascading operations.
- **Flag Early — Standalone Tables Cannot Be Altered Into Interleaved In Place
  (`P0 Critical`):**
  - Converting an existing standalone table into an interleaved table requires
    creating a new interleaved table and backfilling/dual-writing. Always call
    this out before major data migration or downstream consumer onboarding.

### Domain 3: Secondary Indexes, Write Amplification & Covering Indexes

Every secondary index in Spanner is a hidden table sorted by the index key and
updated synchronously within the write transaction.

- **Audit Over-Indexing (`P1 High`):**
  - Each secondary index adds **1–2 extra mutations per write** (delete old
    entry + insert new entry when an indexed column changes). Flag write-active
    tables with excessive indexes (typically >6–8; hard limit is 128).
  - Flag **redundant prefix indexes**: if an index exists on `(a, b)`, a
    separate non-unique index on `(a)` alone is almost always redundant.
  - Recommend offloading ad-hoc BI/reporting filters to **BigQuery** or
    **Spanner Data Boost** (or **Search Indexes** for multi-field text search)
    rather than piling OLTP secondary indexes onto core tables.
- **Check for Index Hotspotting (`P0 Critical` — Most Common Missed Trap):**
  - Putting a monotonic timestamp (`created_at`, `updated_at`,
    `allow_commit_timestamp`) or a low-cardinality column (`status`, `is_active`)
    as the **leading column** of a global secondary index creates a severe write
    hotspot — even if the base table's primary key is UUIDv4!
  - **Fix:** Lead global indexes with a high-cardinality column (e.g.,
    `(tenant_id, status)` or `(tenant_id, updated_at DESC)`), or use an
    **interleaved index** (`INTERLEAVE IN ParentTable`) when querying history
    scoped to a single parent.
- **Use Covering Indexes (`STORING` / `INCLUDE`) for High-QPS Reads (`P1 High`):**
  - A non-covering index lookup performs a distributed back-join to the base
    table for every matched row. For paginated multi-row tenant queries, this
    multiplies network hops and tail latency.
  - Add small, frequently projected columns to `STORING (...)` (GoogleSQL) or
    `INCLUDE (...)` (PostgreSQL). **Never** store large `JSON`, `BYTES`, or
    `STRING(MAX)` blobs in `STORING` (duplicates storage and write cost).
  - Never repeat base table primary key columns inside `STORING` (they are
    already stored in every index, and Spanner rejects the DDL).
- **Use Sparse / Filtered Indexes (`P2 Optimization`):**
  - For optional or sparse columns (e.g., `deleted_at`, `error_code`,
    `mac_address`), use `NULL_FILTERED` (GoogleSQL) or `WHERE col IS NOT NULL`
    so rows with `NULL` values incur zero index storage and write overhead:

    ```sql
    CREATE NULL_FILTERED INDEX DevicesByMacAddress
      ON Devices (mac_address)
      STORING (tenant_id, lifecycle_status);
    ```

### Domain 4: `JSON`, `ARRAY`, and High-Churn Column Isolation

- **JSON / JSONB Columns (`P1 High`):**
  - Updating a single field inside a `JSON` column rewrites the **entire cell**
    (high write amplification and full-column change capture). Reserve `JSON`
    for semi-structured, infrequently mutated attributes (extensibility payloads,
    product-specific metadata).
  - Keep individual JSON payloads well below Spanner's **10 MiB** per-cell hard
    limit (target <100 KiB for hot OLTP rows).
  - If specific JSON fields must be filtered or indexed in OLTP queries, promote
    them to typed columns or define a **`GENERATED ... STORED`** column and
    index that generated column:

    ```sql
    ALTER TABLE DeviceEnrichments ADD COLUMN os_version STRING(64)
      AS (JSON_VALUE(payload, '$.os_version')) STORED;
    CREATE NULL_FILTERED INDEX EnrichmentsByOsVersion
      ON DeviceEnrichments (product_id, os_version);
    ```

- **ARRAY Columns (`P1 High`):**
  - Standard B-tree secondary indexes cannot index individual elements of an
    `ARRAY` column, and mutating one element rewrites the whole array.
  - If queries filter on array membership (`WHERE 'x' IN UNNEST(tags)`),
    normalize the array into an **interleaved child table** (for relational
    lookups/joins) or evaluate **Spanner Search Indexes** where applicable.
- **Isolate High-Churn / Heartbeat Columns (`P1 High`):**
  - Never pack high-frequency operational telemetry (`last_seen_at`, heartbeat
    timestamps, log rates, counters) into static entity JSON blobs or tables
    watched wholesale by Change Streams / many indexes. Split high-churn
    operational state into a dedicated table (optionally interleaved) excluded
    from broad indexes and Change Streams.

### Domain 5: Lock Contention, Hot Counters & Pool Allocation Patterns

- **Hot Aggregate / Counter Rows (`P0 Critical`):**
  - Flag any pattern that updates a single global or per-tenant counter row
    (e.g., `TenantStats.active_count += 1`) inside every write transaction.
    Under burst workloads, this serializes all writes on one row lock.
  - **Fix:** Compute counts asynchronously (via Change Streams / Data Boost /
    BigQuery) or shard counters across `N` buckets (`(tenant_id, shard_id)`).
- **Pool / Queue Allocation Tables (`P0 Critical`):**
  - Flag tables managing finite resource pools (e.g., IP/MAC address pools,
    voucher pools, job queues) where workers run
    `SELECT ... WHERE status = 'AVAILABLE' ORDER BY id LIMIT 1` followed by an
    `UPDATE`. Concurrent callers collide on the exact same leading row, causing
    high transaction abort rates.
  - **Fix:** Shard allocations across random buckets, use randomized key
    probing (`WHERE key >= @random_start LIMIT 1`), or assign via
    `BIT_REVERSED_POSITIVE` sequences.
- **Transaction Scope & Stale Reads (`P2 Optimization`):**
  - Flag read-only lookups running inside read-write transactions (unnecessary
    locks). Recommend **single-use Read-Only transactions** and **Bounded
    Staleness reads** (e.g., 5–15 seconds) for dashboards, list views, and
    cross-region read replicas.

### Domain 6: Row Deletion Policies (TTL) & Archival Shadow Tables

- **Flag Unbounded Ephemeral / Audit Tables Without TTL (`P1 High`):**
  - Tables holding short-lived credentials (`otps`, `auth_codes`, `sessions`),
    event logs (`*_events`), or historical archives (`archive_*`) without a
    `ROW DELETION POLICY` will grow indefinitely on expensive OLTP SSD storage.
  - Add native Row Deletion Policies (TTL):

    ```sql
    ALTER TABLE DeviceOtps
      ADD ROW DELETION POLICY (OLDER_THAN(expires_at, INTERVAL 1 DAY));
    ```

- **Audit `archive_*` Shadow Tables Inside OLTP Spanner (`P1 High`):**
  - Storing long-term cold history in parallel `archive_*` tables inside the
    same OLTP Spanner database (especially with secondary indexes) adds storage,
    compaction, and index cost.
  - **Fix:** Stream cold history via Change Streams → **BigQuery** or **Cloud
    Storage**, or cap in-database `archive_*` retention with a `ROW DELETION
    POLICY` (e.g., 30–90 days) and drop unnecessary archive indexes.
- **Mandatory Interleaving + TTL Rule (`P0 Critical`):**
  - If a parent table defines a `ROW DELETION POLICY`, **every** interleaved
    child table MUST declare `ON DELETE CASCADE` (otherwise Spanner rejects the
    DDL).
- **Async TTL Semantics Warning (`P1 High`):**
  - Spanner TTL purges run asynchronously in the background (typically within
    ~72 hours of expiration). **Never** rely on TTL for immediate security or
    access revocation — write an explicit state update (e.g., `REVOKED` /
    `DECOMMISSIONED`) first so queries and Change Streams react immediately, and
    let TTL reclaim storage later.

### Domain 7: Change Streams Design & Downstream Fan-Out

- **Scope Change Streams to Specific Columns (`P1 High`):**
  - Avoid `FOR ALL` when tables contain high-churn operational/heartbeat
    columns or `archive_*` tables. Watch only the tables and columns downstream
    consumers actually need:

    ```sql
    CREATE CHANGE STREAM DeviceLifecycleStream
      FOR Devices(tenant_id, serial_number, lifecycle_status, updated_at),
          DeviceApplications,
          DeviceLicenses
      OPTIONS (
        retention_period = '7d',
        value_capture_type = 'OLD_AND_NEW_VALUES',
        exclude_ttl_deletes = true
      );
    ```

- **Always Check `exclude_ttl_deletes` (`P1 High`):**
  - If any watched table has (or will get) a `ROW DELETION POLICY`, set
    `exclude_ttl_deletes = true` unless downstream systems specifically require
    TTL deletion events — otherwise background TTL purges flood downstream
    Dataflow/Pub/Sub pipelines or trigger infinite archival loops.
- **Choose `value_capture_type` & `retention_period` Intentionally (`P2 Optimization`):**
  - `NEW_ROW` captures every watched column on every update (amplifies payload
    if wide/JSON columns are watched); prefer `OLD_AND_NEW_VALUES` or
    `NEW_VALUES` for delta-driven consumers.
  - Default `retention_period` is `7d` (configurable up to `30d`).
- **Evaluate Replacing Outbox Tables (`P2 Optimization`):**
  - If the schema contains an append-only `*_events` outbox table solely to push
    changes to Pub/Sub/Kafka, evaluate whether native Spanner Change Streams
    eliminates the extra table, its indexes, and write amplification.

### Domain 8: Pagination, Query Shape & Throughput Sizing

- **Replace `OFFSET` With Keyset (Cursor) Pagination (`P1 High`):**
  - `LIMIT N OFFSET M` forces Spanner to scan and discard `M` rows on every
    page, causing latency and CPU to degrade linearly for large tenants.
  - **Fix:** Use keyset pagination aligned with the primary key or covering
    index order (e.g., `WHERE tenant_id = @t AND device_id > @last_id ORDER BY
    device_id LIMIT 100`).
- **Enforce Column Projection (`P2 Optimization`):**
  - Avoid `SELECT *` on list/search endpoints when tables contain wide `JSON`,
    `BYTES`, or `STRING(MAX)` columns — unnecessary payload egress inflates
    CPU and network utilization.
- **Check Throughput vs. Storage Sizing (`P1 High`):**
  - Small databases (e.g., <50 GB) with high multi-row read throughput (tens to
    hundreds of MB/s egress) are **CPU/egress-bound, not storage-bound**. Flag
    capacity planning to benchmark real paginated queries and maintain HA CPU
    headroom (target ≤65% high-priority CPU in regional configs, ≤45% in
    multi-region configs) with Managed Autoscaler.

### Domain 9: Multi-Tenancy, Access Governance (FGAC) & Blast Radius

- **No Native Row-Level Security (RLS) (`P1 High`):**
  - Spanner does not provide native RLS. If multiple internal product teams
    require scoped access to shared tables:
    1. Prefer **Service API + Change Streams → Pub/Sub** to avoid cross-team
       schema coupling and rogue SQL queries on Tier-0 OLTP compute.
    2. Where direct SQL access is required, use **Fine-Grained Access Control
       (FGAC)** database roles with column-level grants, `SQL SECURITY DEFINER`
       views scoped per consumer/product, or **dedicated per-product tables**
       (cleanest isolation for team-owned write enrichments).
    3. Isolate direct analytical/cross-team readers onto **Read-Only Replicas**
       (via Directed Reads + Stale Reads) or **Spanner Data Boost**.
- **Shared Instance Blast Radius (`P1 High`):**
  - Compute capacity (Processing Units/nodes) is shared across all databases in
    a Spanner instance. Flag Tier-0 login/control-plane databases co-located on
    a shared instance with noisy or lower-tier workloads.

### Domain 10: Safe Online Schema Evolution & Validation

- **Batch Related DDL Statements (`P2 Optimization`):**
  - Submit related `CREATE TABLE` / `CREATE INDEX` statements in a single
    `gcloud spanner databases ddl update` call to minimize schema versions and
    backfill passes.
- **Don't Run Blocking Backfills in App Startup (`P1 High`):**
  - Spanner DDL updates are online and asynchronous; adding secondary indexes or
    `NOT NULL` constraints on populated tables triggers background backfills
    that can take minutes to hours. Manage DDL via dedicated CI/CD migration
    jobs, not synchronous microservice startup hooks.
- **Verify With Built-In Tooling:**
  - Validate DDL syntax on the **Spanner Emulator** or a temporary empty test
    database.
  - Check **Spanner Studio → Schema Insights** for automated anti-pattern flags.
  - Run representative load tests in staging and inspect **Key Visualizer**,
    **Query Insights**, **Lock Insights**, and `SPANNER_SYS.QUERY_STATS_TOP_HOUR`.

---

## Step 3: Cloud Spanner Hard Limits vs. OLTP Best-Practice Guardrails

Use this verified reference table when auditing table and index definitions:

| Dimension | Cloud Spanner Hard Limit | OLTP Best-Practice Guardrail |
|---|---|---|
| **Primary key or index key size** | `8 KiB` per row | Keep compact (`< 256 B`); prefer `UUID` (16 B) or `INT64` (8 B) over wide `STRING` keys |
| **Columns in primary / index key** | `16` columns (index includes base PK) | Keep to `1–4` columns |
| **Single cell size (`JSON`, `STRING`, `BYTES`)** | `10 MiB` (`STRING`: `2,621,440` chars) | Keep hot OLTP cells `< 100 KiB`; offload multi-MB blobs to Cloud Storage |
| **Total non-key columns per row** | `1,600 MiB` | Keep typical OLTP rows `< 1 MiB` |
| **Table interleaving depth** | `7` levels | Keep to `1–3` levels; keep each parent subtree well below split boundary (~4–8 GiB) |
| **Secondary indexes per table** | `128` (`10,000` per database) | Budget top `5–10` write-active OLTP access paths; audit any table with `> 8` |
| **Columns per table** | `1,024` | Split unrelated or high-churn column groups into separate tables |
| **Tables / Views per database** | `5,000` each | Keep schema modular; use Named Schemas if organizing multiple domains |
| **Change stream retention** | `1d` to `30d` (default `7d`) | Match to max consumer outage recovery window + buffer |

---

## Step 4: Output Format for Schema Review Reports

Always structure your final schema review in these 4 sections so engineering
teams can act on it immediately:

1. **Executive Schema Scorecard** — One summary table listing every table in the
   DDL with columns: `Table`, `Primary Key`, `Interleaved?`, `Index Count`,
   `TTL Policy`, `Change Stream`, and `Top Risk (P0/P1/P2)`.
2. **Prioritized Findings & Concrete DDL Diffs** — Group findings by **`P0
   Critical`**, **`P1 High`**, and **`P2 Optimization`**. For each finding:
   - Cite the exact table/index/column name.
   - Explain the concrete Spanner runtime impact (split hotspot, Paxos write
     amplification, back-join latency, lock abort, or unbounded storage).
   - Provide copy-pasteable before/after DDL (matching the database's dialect).
3. **Refactoring & Migration Sequencing Plan** — Explicitly separate:
   - **Online-safe in-place DDL changes** (e.g., adding/dropping secondary
     indexes, adding `ROW DELETION POLICY`, scoping Change Streams, adding
     generated columns).
   - **Structural changes requiring table recreation + backfill/dual-write**
     (e.g., changing a Primary Key or converting a standalone table to
     `INTERLEAVE IN PARENT`).
4. **Verification & Load-Test Checklist** — Exact `gcloud` emulator/test-DB
   validation steps, top queries to verify with `EXPLAIN` / execution plans, and
   what to watch in **Schema Insights**, **Key Visualizer**, and **Lock
   Insights** under peak simulated load.

---

## Official Public Documentation References

- [Schema design best practices](https://cloud.google.com/spanner/docs/schema-design)
- [Schema and data model (splits & interleaving)](https://cloud.google.com/spanner/docs/schema-and-data-model)
- [Secondary indexes (`STORING`, `NULL_FILTERED`, interleaved indexes)](https://cloud.google.com/spanner/docs/secondary-indexes)
- [Working with JSON data (GoogleSQL)](https://cloud.google.com/spanner/docs/working-with-json)
- [Row deletion policies (TTL)](https://cloud.google.com/spanner/docs/ttl)
- [Change streams overview & best practices](https://cloud.google.com/spanner/docs/change-streams/best-practices)
- [Fine-grained access control (FGAC)](https://cloud.google.com/spanner/docs/fgac-about)
- [Cloud Spanner quotas and limits](https://cloud.google.com/spanner/quotas)
- [Connect your IDE to Spanner using MCP](https://cloud.google.com/spanner/docs/use-spanner-mcp)
