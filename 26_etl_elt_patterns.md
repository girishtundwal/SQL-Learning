# 26 — ETL / ELT Patterns

---

## ETL vs ELT

| Aspect | ETL (Extract, Transform, Load) | ELT (Extract, Load, Transform) |
|---|---|---|
| Transform where? | Before loading (in a separate tool) | After loading (in the DWH using SQL) |
| Tools | Informatica, Talend, AWS Glue | dbt, Spark SQL, DWH native SQL |
| Use case | OLTP to DWH (older pattern) | Data lake / cloud DWH (modern) |
| Flexibility | Schema-on-write | Schema-on-read or schema-on-write |
| DWH load | Clean data | Raw data (Bronze layer) |

---

## Full Load vs Incremental Load

```sql
-- FULL LOAD: truncate target, reload all source data
-- When to use: small tables (<1M rows), no audit trail needed, simple to implement

TRUNCATE TABLE dim_products;
INSERT INTO dim_products
SELECT * FROM source.products;

-- INCREMENTAL LOAD: load only new/changed data since last run
-- When to use: large tables, append-only events, CDC-driven pipelines

-- Incremental pattern with watermark:
INSERT INTO fact_orders
SELECT *
FROM source.orders
WHERE created_at > (SELECT MAX(created_at) FROM fact_orders);
-- Problem: what if source has backdated records? Use watermark pattern instead.
```

---

## Watermark Pattern

Track the last successfully processed timestamp/ID to avoid reprocessing:

```sql
-- Watermark state table:
CREATE TABLE pipeline_watermarks (
    pipeline_name  VARCHAR(100) PRIMARY KEY,
    last_processed_at TIMESTAMPTZ NOT NULL DEFAULT '1970-01-01',
    updated_at     TIMESTAMPTZ DEFAULT NOW()
);
INSERT INTO pipeline_watermarks VALUES ('orders_incremental', '1970-01-01', NOW());

-- Incremental load using watermark:
WITH watermark AS (
    SELECT last_processed_at FROM pipeline_watermarks WHERE pipeline_name = 'orders_incremental'
),
new_orders AS (
    SELECT * FROM source.orders o, watermark w
    WHERE o.updated_at > w.last_processed_at
)
-- Upsert new/changed orders:
MERGE INTO target.orders t
USING new_orders s ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET t.status = s.status, t.updated_at = s.updated_at
WHEN NOT MATCHED THEN INSERT VALUES (s.order_id, s.customer_id, s.amount, s.status, s.updated_at);

-- Update watermark only after successful load:
UPDATE pipeline_watermarks
SET last_processed_at = NOW(), updated_at = NOW()
WHERE pipeline_name = 'orders_incremental';
```

---

## CDC Concepts

**Change Data Capture** — capture and propagate every INSERT/UPDATE/DELETE from a source database.

```
Database Transaction Log
         ↓
   CDC Tool (Debezium)
         ↓
Kafka Topics (one per table)
         ↓
   Stream Processor (Flink/Spark)
         ↓
     Data Lake / DWH
```

CDC approaches:
1. **Log-based CDC** (best): reads DB transaction log (WAL in PostgreSQL, binlog in MySQL) — zero overhead on source
2. **Query-based CDC**: poll source with `WHERE updated_at > last_run` — simple but misses deletes
3. **Trigger-based CDC**: DB triggers write changes to a log table — overhead on source writes

---

## MERGE-Based Upserts

The idempotent pattern for incremental loading:

```sql
-- Idempotent upsert: running this twice produces the same result
MERGE INTO target.customers AS t
USING staging.customers_updates AS s
ON t.customer_id = s.customer_id

WHEN MATCHED AND (
    t.email    <> s.email OR
    t.city     <> s.city  OR
    t.segment  <> s.segment
) THEN
    UPDATE SET
        email     = s.email,
        city      = s.city,
        segment   = s.segment,
        updated_at = s.updated_at

WHEN NOT MATCHED THEN
    INSERT (customer_id, name, email, city, segment, created_at, updated_at)
    VALUES (s.customer_id, s.name, s.email, s.city, s.segment, NOW(), s.updated_at);

-- Idempotent: run once = run twice (same result)
-- Because MERGE checks existing state before acting
```

---

## INSERT OVERWRITE

Replace an entire partition atomically — no partial state, safe to retry:

```sql
-- Spark / Databricks (dynamic partition overwrite):
SET spark.sql.sources.partitionOverwriteMode = 'dynamic';

INSERT OVERWRITE orders PARTITION (order_date)
SELECT * FROM staging.orders;
-- Only overwrites partitions present in staging — other partitions untouched

-- Static partition overwrite (overwrite specific partition):
INSERT OVERWRITE orders PARTITION (order_date = '2024-01-15')
SELECT order_id, customer_id, amount FROM staging.orders WHERE order_date = '2024-01-15';

-- BigQuery: partitioned MERGE is preferred, but INSERT OVERWRITE via partition filter works
INSERT OVERWRITE `project.dataset.orders`
SELECT * FROM `project.dataset.orders_staging`
WHERE order_date = '2024-01-15';
```

---

## Idempotent Pipelines

A pipeline is **idempotent** if running it multiple times produces the same result as running it once.

```sql
-- Non-idempotent (BAD): appends duplicates on retry
INSERT INTO fact_orders SELECT * FROM source.orders;

-- Idempotent method 1: MERGE (upsert based on PK)
MERGE INTO fact_orders AS t USING source.orders AS s ON t.order_id = s.order_id
WHEN MATCHED THEN UPDATE SET ...
WHEN NOT MATCHED THEN INSERT ...;

-- Idempotent method 2: INSERT OVERWRITE partition
-- Replaces the whole partition → same result on retry

-- Idempotent method 3: INSERT ON CONFLICT DO NOTHING (PostgreSQL)
INSERT INTO fact_orders SELECT * FROM staging WHERE created_at::DATE = '2024-01-15'
ON CONFLICT (order_id) DO NOTHING;

-- Idempotent method 4: Dedup + insert
INSERT INTO fact_orders
SELECT DISTINCT ON (order_id) * FROM staging ORDER BY order_id, updated_at DESC
ON CONFLICT (order_id) DO UPDATE SET ...;
```

---

## Deduplication Before Insert

Always deduplicate staging data before loading to prevent duplicates:

```sql
-- Remove duplicates in staging, keep latest version by updated_at:
WITH deduped AS (
    SELECT *,
        ROW_NUMBER() OVER(
            PARTITION BY order_id
            ORDER BY updated_at DESC, _ingested_at DESC
        ) AS rn
    FROM staging.orders
)
INSERT INTO target.orders
SELECT order_id, customer_id, amount, status, updated_at
FROM deduped
WHERE rn = 1;

-- Alternative: DISTINCT ON (PostgreSQL):
INSERT INTO target.orders
SELECT DISTINCT ON (order_id)
    order_id, customer_id, amount, status, updated_at
FROM staging.orders
ORDER BY order_id, updated_at DESC;
```

---

## Late-Arriving Data

Events that arrive after their event time window has closed:

```sql
-- Scenario: mobile app events arrive hours or days late
-- Your hourly batch ran for 2024-01-15 10:00, but some events arrive at 11:00

-- Strategy 1: reprocess the affected partition (safe with INSERT OVERWRITE)
-- Trigger a backfill of the window [event_time_start, event_time_end]

-- Strategy 2: define an acceptance window (e.g., accept events up to 24 hours late)
-- Load all events with event_time > CURRENT_TIMESTAMP - INTERVAL '24 hours'
-- Re-process recent partitions nightly

-- Strategy 3: use event_time for partitioning but include late arrivals in next run
-- Watermark: event_time >= last_run - 3 hours (overlap handles late arrivals)
INSERT INTO fact_events
SELECT * FROM source.events
WHERE event_time > (watermark - INTERVAL '3 hours');  -- 3-hour late arrival window

-- Delta Lake / Iceberg: MERGE handles late arrivals naturally (upsert by event_id)
```

---

## Backfilling

Reprocessing historical data — running a pipeline against historical periods:

```sql
-- Date-range backfill (process one day at a time):
WITH date_range AS (
    SELECT generate_series('2023-01-01'::DATE, '2023-12-31'::DATE, '1 day')::DATE AS dt
)
-- For each day, run the transformation:
INSERT INTO fact_orders
SELECT o.order_id, o.customer_id, o.amount, d.year, d.month, d.day
FROM source.orders o
JOIN dim_date d ON o.order_date = d.full_date
WHERE o.order_date IN (SELECT dt FROM date_range)
ON CONFLICT (order_id) DO UPDATE SET amount = EXCLUDED.amount;

-- Best practice: design pipelines to accept a date parameter
-- So backfill = just call the pipeline with different date ranges
```

---

## Soft Deletes

```sql
-- Add deletion tracking columns:
ALTER TABLE orders ADD COLUMN is_deleted BOOLEAN NOT NULL DEFAULT FALSE;
ALTER TABLE orders ADD COLUMN deleted_at TIMESTAMPTZ;

-- Soft delete:
UPDATE orders SET is_deleted = TRUE, deleted_at = NOW() WHERE order_id = 12345;

-- All queries must exclude soft-deleted rows:
SELECT * FROM orders WHERE is_deleted = FALSE;

-- Create a view to enforce this automatically:
CREATE OR REPLACE VIEW active_orders AS
SELECT * FROM orders WHERE is_deleted = FALSE;

-- Propagate deletes from source (CDC):
-- If source sends a DELETE event (METADATA$ACTION = 'DELETE' in Snowflake streams):
MERGE INTO target_orders t
USING cdc_events s ON t.order_id = s.order_id
WHEN MATCHED AND s.op = 'DELETE' THEN
    UPDATE SET t.is_deleted = TRUE, t.deleted_at = NOW()
WHEN MATCHED AND s.op = 'UPDATE' THEN
    UPDATE SET t.status = s.status, t.updated_at = s.updated_at
WHEN NOT MATCHED THEN
    INSERT VALUES (...);
```

---

## Data Quality Checks

```sql
-- 1. Row count reconciliation:
SELECT
    'Source'    AS layer, COUNT(*) AS row_count FROM source.orders
UNION ALL
SELECT
    'Target'    AS layer, COUNT(*) AS row_count FROM target.orders
UNION ALL
SELECT
    'Difference' AS layer,
    (SELECT COUNT(*) FROM source.orders) - (SELECT COUNT(*) FROM target.orders) AS row_count;

-- 2. Null checks on critical columns:
SELECT
    COUNT(*) FILTER (WHERE order_id IS NULL)   AS null_order_ids,
    COUNT(*) FILTER (WHERE amount IS NULL)      AS null_amounts,
    COUNT(*) FILTER (WHERE customer_id IS NULL) AS null_customers
FROM target.orders;
-- Alert if any > 0

-- 3. Uniqueness check:
SELECT COUNT(*) AS duplicate_count
FROM (
    SELECT order_id, COUNT(*) AS cnt FROM target.orders GROUP BY order_id HAVING cnt > 1
) dups;

-- 4. Referential integrity check:
SELECT COUNT(*) AS orphan_orders
FROM target.orders o
LEFT JOIN target.customers c ON o.customer_id = c.customer_id
WHERE c.customer_id IS NULL;

-- 5. Range/value check:
SELECT COUNT(*) AS invalid_amounts
FROM target.orders
WHERE amount < 0 OR amount > 1000000;

-- 6. Freshness check:
SELECT MAX(order_date) AS latest_date,
       CURRENT_DATE - MAX(order_date) AS days_stale
FROM target.orders;
-- Alert if days_stale > 1 (data is more than 1 day old)
```

---

## Hash-Based Change Detection

Detect changed rows without comparing every column individually:

```sql
-- Compute hash of all tracked columns:
SELECT
    order_id,
    MD5(CONCAT(
        COALESCE(status, ''),
        COALESCE(CAST(amount AS VARCHAR), ''),
        COALESCE(CAST(updated_at AS VARCHAR), '')
    )) AS row_hash
FROM source.orders;

-- Compare hashes to detect changes:
SELECT s.order_id
FROM source_hashed s
JOIN target_hashed t ON s.order_id = t.order_id
WHERE s.row_hash <> t.row_hash;    -- changed rows

-- In ETL: store hash in target table, compare on each run
-- Only process rows where hash changed → skip unchanged rows entirely

-- Snowflake: HASH_AGG for table-level hash check:
SELECT HASH_AGG(*) FROM orders;  -- single hash of entire table
```

---

## Staging Tables

A temporary landing zone before data enters the final target:

```sql
-- Pattern: load raw → staging → target
-- Benefits:
-- 1. Transform in DB (fast, no data movement)
-- 2. Easy to restart from staging if target load fails
-- 3. Apply data quality checks before committing

-- Create staging table (same structure as source):
CREATE TABLE staging.orders (LIKE source.orders INCLUDING ALL);

-- Load raw:
COPY staging.orders FROM 's3://bucket/raw/orders/2024-01-15/'
WITH (FORMAT CSV, HEADER);

-- Quality checks on staging...

-- Then transform and load:
INSERT INTO target.fact_orders
SELECT
    order_id,
    customer_id,
    amount,
    DATE_TRUNC('day', order_timestamp) AS order_date,
    NOW() AS loaded_at
FROM staging.orders
WHERE amount > 0    -- quality filter
ON CONFLICT (order_id) DO UPDATE SET amount = EXCLUDED.amount;

-- Clean up staging:
TRUNCATE TABLE staging.orders;
```

---

## Audit Columns

Standard columns for tracking data lineage and changes:

```sql
CREATE TABLE target.orders (
    order_id        INT PRIMARY KEY,
    -- ... business columns ...
    -- Audit columns:
    _created_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    _updated_at     TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    _loaded_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),  -- when ETL loaded this row
    _source_system  VARCHAR(50),                          -- 'crm', 'ecommerce', etc.
    _source_file    VARCHAR(500),                         -- S3 path or filename
    _batch_id       UUID DEFAULT gen_random_uuid(),      -- ETL run ID for tracing
    _is_deleted     BOOLEAN DEFAULT FALSE
);
```

---

## Key Interview Questions

**Q: What is the difference between ETL and ELT?**
A: ETL transforms data before loading into the warehouse (in external tools like Informatica). ELT loads raw data first (Bronze), then transforms using the warehouse's SQL compute (Silver → Gold). Modern cloud DWHs (Snowflake, BigQuery) have cheap compute → ELT is preferred. dbt is the primary ELT transformation tool.

**Q: What makes a pipeline idempotent and why does it matter?**
A: Idempotent means running the pipeline 2, 5, or 100 times produces the same result as running it once. It matters because pipelines fail and must be retried. Non-idempotent pipelines that use INSERT without deduplication create duplicates on retry. Use MERGE, INSERT OVERWRITE partition, or INSERT ON CONFLICT to ensure idempotency.

**Q: What is the watermark pattern and how does it enable incremental loads?**
A: A watermark table tracks the last successfully processed timestamp per pipeline. On each run, load only records with updated_at > last_watermark. After successful load, advance the watermark. Always add a small overlap (subtract N hours) to handle late-arriving data. Never advance the watermark if the load fails.

**Q: How do you handle late-arriving data in batch pipelines?**
A: Accept late arrivals within a defined window (e.g., process events up to 24 hours late by overlapping watermark windows). For critical data: reprocess the affected partition via INSERT OVERWRITE. In streaming (Flink, Spark Streaming): use watermarks with allowed lateness to hold aggregation windows open temporarily.

**Q: What hash-based change detection is and when you use it?**
A: Compute MD5/SHA256 of all tracked columns per row. Store the hash in the target. On next run, only process rows whose source hash differs from the stored hash. Dramatically reduces the number of rows that need MERGE processing — instead of processing 10M rows, only process 50K changed rows.
