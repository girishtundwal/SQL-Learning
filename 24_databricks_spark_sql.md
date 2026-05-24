# 24 — Databricks / Spark SQL

---

## Delta Lake

Delta Lake is an open-source storage layer that brings ACID transactions, schema enforcement, and time travel to data lake files (Parquet on S3/GCS/ADLS).

```sql
-- Create a Delta table (Databricks SQL):
CREATE TABLE orders (
    order_id    BIGINT,
    customer_id INT,
    amount      DECIMAL(10,2),
    order_date  DATE
)
USING DELTA
LOCATION 's3://my-bucket/tables/orders/';

-- Or convert an existing Parquet table to Delta:
CONVERT TO DELTA parquet.`s3://my-bucket/tables/orders/`;

-- Delta table features:
-- ✓ ACID transactions (concurrent reads/writes safe)
-- ✓ Schema enforcement (rejects incorrect schemas on write)
-- ✓ Time travel (query historical versions)
-- ✓ Audit history (full DML log)
-- ✓ MERGE INTO (upsert)
-- ✓ UPDATE / DELETE (not supported in plain Parquet)
-- ✓ Z-ORDER clustering
-- ✓ Auto-optimize + auto-compaction
```

---

## MERGE INTO

Delta MERGE is the cornerstone of incremental data pipelines:

```sql
-- Full upsert (insert new, update existing):
MERGE INTO target_table AS t
USING source_updates AS s
ON t.order_id = s.order_id

WHEN MATCHED AND t.updated_at < s.updated_at THEN
    UPDATE SET
        t.status     = s.status,
        t.amount     = s.amount,
        t.updated_at = s.updated_at

WHEN NOT MATCHED THEN
    INSERT (order_id, customer_id, amount, status, order_date, updated_at)
    VALUES (s.order_id, s.customer_id, s.amount, s.status, s.order_date, s.updated_at);

-- Full SCD Type 2 MERGE (track history):
MERGE INTO dim_customer AS t
USING (
    SELECT *, TRUE AS is_current FROM customer_updates
) AS s
ON t.customer_id = s.customer_id AND t.is_current = TRUE

WHEN MATCHED AND (t.email != s.email OR t.city != s.city) THEN
    UPDATE SET t.is_current = FALSE, t.end_date = current_date()

WHEN NOT MATCHED THEN
    INSERT (customer_id, name, email, city, is_current, start_date, end_date)
    VALUES (s.customer_id, s.name, s.email, s.city, TRUE, current_date(), '9999-12-31');
```

---

## UPDATE / DELETE on Delta

Supported because Delta uses copy-on-write internally:

```sql
-- UPDATE:
UPDATE orders
SET status = 'cancelled', updated_at = current_timestamp()
WHERE order_id = 12345 AND status != 'delivered';

-- Conditional UPDATE:
UPDATE products
SET price = price * 0.9    -- 10% discount
WHERE category = 'Electronics' AND stock > 100;

-- DELETE:
DELETE FROM orders
WHERE order_date < '2020-01-01' AND status IN ('cancelled', 'returned');

-- DELETE by subquery:
DELETE FROM order_items
WHERE order_id IN (SELECT order_id FROM orders WHERE status = 'cancelled');
```

---

## VACUUM

Remove old Parquet files that are no longer referenced by the Delta transaction log:

```sql
-- VACUUM with default 7-day retention:
VACUUM orders;

-- VACUUM with custom retention:
VACUUM orders RETAIN 168 HOURS;  -- 7 days = 168 hours

-- VACUUM with 0 hours (dangerous — disables time travel):
VACUUM orders RETAIN 0 HOURS;
-- Requires: spark.databricks.delta.retentionDurationCheck.enabled = false

-- DRY RUN: see what would be deleted without actually deleting:
VACUUM orders DRY RUN;

-- Note: VACUUM permanently deletes files older than retention period
-- After VACUUM, you CANNOT time travel to versions before the vacuum point
```

---

## DESCRIBE HISTORY

View the full audit log of all changes to a Delta table:

```sql
-- Show all history:
DESCRIBE HISTORY orders;
-- Columns: version, timestamp, userId, userName, operation, operationParameters,
--          operationMetrics, isolationLevel, readVersion, isBlindAppend

-- View specific versions:
DESCRIBE HISTORY orders LIMIT 10;

-- Check what a specific operation did:
DESCRIBE HISTORY orders
WHERE operation = 'MERGE';

-- Find when a bulk delete happened:
DESCRIBE HISTORY orders
WHERE operation = 'DELETE';
```

---

## Time Travel

Query or restore data as it existed at a previous version or timestamp:

```sql
-- Query by version number:
SELECT * FROM orders VERSION AS OF 5;

-- Query by timestamp:
SELECT * FROM orders TIMESTAMP AS OF '2024-01-15 10:00:00';

-- Restore table to a previous version:
RESTORE TABLE orders TO VERSION AS OF 5;
RESTORE TABLE orders TO TIMESTAMP AS OF '2024-01-15 10:00:00';

-- Compare current vs old version (what changed):
SELECT n.order_id, n.status AS current_status, o.status AS old_status
FROM orders n
LEFT JOIN (SELECT * FROM orders VERSION AS OF 3) o USING (order_id)
WHERE n.status != o.status;

-- Python API time travel:
-- df = spark.read.format("delta").option("versionAsOf", 5).load("s3://bucket/orders")
```

---

## ZORDER BY

Multi-dimensional clustering optimization — co-locate related data in the same files for efficient pruning:

```sql
-- OPTIMIZE with ZORDER:
OPTIMIZE orders ZORDER BY (customer_id, order_date);
-- Rewrites Parquet files so rows with similar customer_id AND order_date are together
-- Enables file-level pruning for queries filtering on either column

-- After ZORDER, queries like these benefit:
WHERE customer_id = 42              -- find rows in few files
WHERE customer_id = 42 AND order_date >= '2024-01-01'  -- even better

-- ZORDER is a space-filling curve (Z-curve or Hilbert curve)
-- Compresses multi-dimensional range into 1D file layout
-- Run after large loads:
OPTIMIZE orders ZORDER BY (customer_id, region);
VACUUM orders;  -- clean up old files after optimize
```

---

## Auto-Optimize

Two Databricks features that automatically maintain Delta table quality:

```sql
-- 1. Optimized Writes: automatically coalesces small shuffle partitions before writing
-- 2. Auto Compaction: merges small files into larger files after write

-- Enable at table level:
ALTER TABLE orders SET TBLPROPERTIES (
    'delta.autoOptimize.optimizeWrite' = 'true',
    'delta.autoOptimize.autoCompact'   = 'true'
);

-- Enable for the session:
SET spark.databricks.delta.optimizeWrite.enabled = true;
SET spark.databricks.delta.autoCompact.enabled   = true;

-- Optimized writes: target ~128MB Parquet files per task
-- Auto compaction: merges files < 128MB into 128MB files in background
```

---

## Broadcast Joins

Replicate small table to all executors — eliminates shuffle for the small side:

```sql
-- Automatic broadcast (Spark decides based on spark.sql.autoBroadcastJoinThreshold):
SHOW CONF spark.sql.autoBroadcastJoinThreshold;  -- default: 10MB

-- Manual broadcast hint:
SELECT /*+ BROADCAST(dim) */ f.order_id, d.category_name
FROM fact_orders f
JOIN dim_category dim ON f.category_id = dim.category_id;

-- Python:
from pyspark.sql.functions import broadcast
result = fact.join(broadcast(dim), "category_id")

-- When to broadcast:
-- Small table (< 100MB typically)
-- Star schema dimension tables

-- When NOT to broadcast:
-- Large table → OOM on executors
-- High-concurrency → each task holds its own copy in memory
```

---

## Spark SQL Differences from ANSI SQL

```sql
-- Functions with different names:
-- ANSI: SUBSTRING           Spark: SUBSTR or SUBSTRING (both work)
-- ANSI: EXTRACT(DOW ...)    Spark: DAYOFWEEK(date) → 1=Sun, 7=Sat
-- ANSI: ARRAY_AGG           Spark: collect_list, collect_set (collect_set deduplicates)

-- Spark-specific:
SELECT collect_list(product_id) AS products FROM orders GROUP BY customer_id;
SELECT collect_set(product_id)  AS unique_products FROM orders GROUP BY customer_id;

-- Explode (like UNNEST):
SELECT order_id, explode(items) AS item FROM orders;  -- returns one row per item
SELECT order_id, posexplode(items) AS (pos, item) FROM orders;  -- with position

-- RLIKE (regex LIKE):
SELECT * FROM customers WHERE email RLIKE '^[a-z0-9.]+@[a-z0-9.]+\.[a-z]{2,}$';

-- String functions:
SELECT split('a,b,c', ',');          -- ['a','b','c'] (returns array)
SELECT split('a,b,c', ',')[1];       -- 'b' (0-indexed)
SELECT size(array_col) AS len;       -- array length
SELECT array_contains(tags, 'sql'); -- check array membership
SELECT concat_ws(',', array_col);   -- join array to string
SELECT element_at(array_col, 1);    -- get 1st element (1-indexed)

-- Lateral view (alternative to UNNEST):
SELECT order_id, item
FROM orders
LATERAL VIEW explode(items) exploded_table AS item;
```

---

## EXPLAIN in Spark

Spark has multiple plan representations:

```sql
-- Physical plan (default):
EXPLAIN SELECT * FROM orders WHERE order_date >= '2024-01-01';

-- All plan stages:
EXPLAIN EXTENDED SELECT * FROM orders WHERE order_date >= '2024-01-01';
-- Shows: parsed logical plan → analyzed plan → optimized logical plan → physical plan

-- Cost-based optimizer plan:
EXPLAIN COST SELECT * FROM orders JOIN customers ON orders.customer_id = customers.customer_id;

-- Formatted output (Spark 3.0+, easier to read):
EXPLAIN FORMATTED SELECT * FROM orders WHERE amount > 1000;

-- Key things to look for in Spark EXPLAIN:
-- Exchange: shuffle operation (expensive)
-- Sort: sort operation (may spill)
-- BroadcastHashJoin: small table broadcast join (fast)
-- SortMergeJoin: large table join (shuffle required)
-- Filter: predicate applied (check if pushed down)
-- Project: column selection (check if pruning columns early)
```

---

## Partition Management

```sql
-- Add a partition manually:
ALTER TABLE orders ADD PARTITION (year=2024, month=3)
LOCATION 's3://bucket/orders/year=2024/month=3/';

-- Drop a partition:
ALTER TABLE orders DROP PARTITION (year=2020);

-- Repair table (sync partition metadata with actual S3 files):
MSCK REPAIR TABLE orders;
-- Adds partitions found in S3 but not in metastore

-- Show partitions:
SHOW PARTITIONS orders;
SHOW PARTITIONS orders PARTITION (year=2024);

-- Set partition overwrite mode:
SET spark.sql.sources.partitionOverwriteMode = 'dynamic';
-- Then INSERT OVERWRITE overwrites only affected partitions, not all

INSERT OVERWRITE orders PARTITION (year=2024, month=1)
SELECT * FROM staging WHERE year=2024 AND month=1;
```

---

## External vs Managed Tables

```sql
-- MANAGED table: Spark owns the data (stored in warehouse location)
-- DROP TABLE drops metadata AND data files
CREATE TABLE managed_orders USING DELTA AS
SELECT * FROM staging_orders;

-- EXTERNAL table: Spark only owns metadata, data owned by you
-- DROP TABLE drops metadata ONLY, data files remain
CREATE TABLE external_orders
USING DELTA
LOCATION 's3://my-bucket/tables/orders/';

-- Key implication: in production, prefer EXTERNAL tables for data you own
-- Managed tables: DROP TABLE = data loss!
-- External tables: safe to DROP TABLE (rebuild metadata with CREATE)

-- Check if table is managed or external:
DESCRIBE EXTENDED orders;  -- look for "Type" field
```

---

## Unity Catalog

Databricks' unified governance layer with 3-level namespace:

```sql
-- Namespace: catalog.schema.table (like Snowflake's database.schema.table)
SELECT * FROM prod_catalog.sales_schema.orders;

-- List catalogs:
SHOW CATALOGS;

-- List schemas in a catalog:
SHOW SCHEMAS IN prod_catalog;

-- List tables in a schema:
SHOW TABLES IN prod_catalog.sales_schema;

-- Grant permissions (Unity Catalog):
GRANT SELECT ON TABLE prod_catalog.sales_schema.orders TO `data-analysts-group`;
GRANT MODIFY ON SCHEMA prod_catalog.sales_schema TO `data-engineers-group`;

-- Row-level security via Unity Catalog row filters:
CREATE ROW FILTER region_filter ON prod_catalog.sales_schema.orders
USING (region = current_user());  -- each user sees only their region

-- Column masking:
CREATE FUNCTION mask_email(col STRING) RETURNS STRING
RETURN CASE WHEN is_member('admin_group') THEN col ELSE '****@*****.com' END;
ALTER TABLE orders ALTER COLUMN email SET MASK mask_email;
```

---

## Shuffle Concepts

```sql
-- Wide transformation: requires data to move between executors (shuffle)
-- Triggered by: groupBy, join (SortMergeJoin), distinct, repartition, orderBy

-- Shuffle process:
-- 1. Each task writes shuffle output to local disk partitioned by key
-- 2. Reducers from next stage read from all previous stage outputs via network
-- 3. Sort/aggregate locally

-- spark.sql.shuffle.partitions (default: 200)
-- Too low → large tasks, spills
-- Too high → many small tasks, task scheduling overhead
SET spark.sql.shuffle.partitions = 400;

-- With AQE enabled, Spark auto-tunes this:
SET spark.sql.adaptive.enabled = true;
SET spark.sql.adaptive.coalescePartitions.enabled = true;

-- Monitor shuffle in Spark UI:
-- Stages tab → shuffle write (data written) and shuffle read (data consumed)
-- High shuffle = performance bottleneck → consider partitioning, broadcasting
```

---

## Adaptive Query Execution (AQE)

Spark 3.0+ re-optimizes the query plan at runtime using actual shuffle statistics:

```sql
-- Enable AQE:
SET spark.sql.adaptive.enabled = true;

-- 1. Dynamic partition coalescing: merge small shuffle partitions
--    200 shuffle partitions → 10 after merge if data is small
SET spark.sql.adaptive.coalescePartitions.enabled = true;
SET spark.sql.adaptive.advisoryPartitionSizeInBytes = 128MB;

-- 2. Dynamic broadcast join: if shuffled side turns out small, switch to broadcast
SET spark.sql.adaptive.localShuffleReader.enabled = true;

-- 3. Skew join handling: split skewed partitions into smaller ones
SET spark.sql.adaptive.skewJoin.enabled = true;
SET spark.sql.adaptive.skewJoin.skewedPartitionFactor = 5;  -- 5x median = skewed

-- AQE requires:
-- Spark 3.0+ (enabled by default in Databricks Runtime 8.0+)
-- Input must be known (not streaming)
```

---

## Apache Iceberg Basics

Open table format that competes with Delta Lake:

```sql
-- Key features:
-- ✓ Partition evolution (change partition scheme without rewriting data)
-- ✓ Hidden partitioning (partition by transformed column, transparent to users)
-- ✓ Schema evolution (add/drop/rename columns without rewriting)
-- ✓ Time travel (snapshots)
-- ✓ Row-level deletes (equality deletes and positional deletes)
-- ✓ Supported by: Spark, Flink, Trino, Hive, BigQuery, Snowflake (external tables)

-- Create Iceberg table in Spark:
CREATE TABLE catalog.db.orders (
    order_id    BIGINT,
    customer_id INT,
    amount      DECIMAL(10,2),
    order_date  DATE
)
USING iceberg
PARTITIONED BY (months(order_date))  -- hidden partitioning by month of order_date
TBLPROPERTIES ('format-version' = '2');

-- Hidden partitioning: user writes WHERE order_date = '2024-01-15'
-- Iceberg automatically applies to the months() partition → pruning

-- Time travel:
SELECT * FROM catalog.db.orders VERSION AS OF 5;
SELECT * FROM catalog.db.orders TIMESTAMP AS OF '2024-01-15 10:00:00';

-- Show history:
SELECT * FROM catalog.db.orders.history;
SELECT * FROM catalog.db.orders.snapshots;
```

---

## Apache Hudi Basics

Another open table format with focus on streaming upserts:

```sql
-- Two storage types:
-- Copy-on-Write (CoW): reads fast, writes rewrite Parquet files
-- Merge-on-Read (MoR): writes fast (append-only logs), reads merge on the fly

-- Create Hudi table (Python/Spark):
df.write \
  .format("hudi") \
  .option("hoodie.table.name", "orders") \
  .option("hoodie.datasource.write.recordkey.field", "order_id") \
  .option("hoodie.datasource.write.precombine.field", "updated_at") \
  .option("hoodie.datasource.write.operation", "upsert") \
  .mode("append") \
  .save("s3://bucket/hudi/orders/")

-- Hudi table types:
-- CoW: best for batch pipelines (complete file rewrite on every upsert)
-- MoR: best for near-real-time ingestion (fast writes, slightly slower reads)

-- Key Hudi concepts:
-- record key: primary key for deduplication
-- precombine field: determines which record wins on duplicate key (max updated_at)
-- operation: upsert, insert, bulk_insert, delete
```

---

## Databricks / Spark Cheat Sheet

| Feature | Command |
|---|---|
| Create Delta table | `CREATE TABLE t USING DELTA` |
| Upsert | `MERGE INTO t USING s ON ...` |
| Cluster data | `OPTIMIZE t ZORDER BY (col)` |
| Clean old files | `VACUUM t RETAIN 168 HOURS` |
| View history | `DESCRIBE HISTORY t` |
| Time travel | `SELECT * FROM t VERSION AS OF 5` |
| Restore | `RESTORE TABLE t TO VERSION AS OF 5` |
| Broadcast hint | `SELECT /*+ BROADCAST(dim) */ ...` |
| Expand array | `explode(array_col)` |
| Union with position | `posexplode(array_col)` |
| Regex filter | `WHERE col RLIKE 'pattern'` |
| Array aggregation | `collect_list(col)` |
| Repair partitions | `MSCK REPAIR TABLE t` |
| Adaptive execution | `SET spark.sql.adaptive.enabled = true` |

---

## Key Interview Questions

**Q: What is Delta Lake and how does it differ from plain Parquet?**
A: Delta Lake adds ACID transactions, schema enforcement, time travel, and DML support (UPDATE/DELETE/MERGE) on top of Parquet files using a transaction log (_delta_log directory). Plain Parquet is just files — no ACID, no schema enforcement, no row-level deletes. Delta transforms a data lake into a "lakehouse."

**Q: What is ZORDER BY and when do you use it?**
A: ZORDER co-locates related data in the same Parquet files using a space-filling curve across multiple columns. Unlike single-column sort, ZORDER works for multi-dimensional filtering. Run after bulk loads on columns frequently used together in WHERE clauses (e.g., ZORDER BY customer_id, region). Followed by VACUUM to clean old files.

**Q: What is the difference between Copy-on-Write and Merge-on-Read in Hudi?**
A: CoW rewrites entire Parquet files on every upsert — reads are fast (no merge), writes are slow (full file rewrite). MoR appends changes to log files alongside base Parquet files — writes are fast, reads require merging logs with base files. Use CoW for batch pipelines with infrequent updates; use MoR for near-real-time streaming with frequent updates.

**Q: What is Adaptive Query Execution (AQE) and what problems does it solve?**
A: AQE re-optimizes query plans at runtime using actual statistics from completed shuffle stages. It solves: (1) too many shuffle partitions → coalesces small partitions, (2) sort-merge join could be broadcast join → switches dynamically when shuffled data is smaller than expected, (3) data skew → splits skewed partitions.

**Q: What is the difference between MANAGED and EXTERNAL tables in Spark?**
A: For managed tables, Spark controls both metadata and data — `DROP TABLE` deletes the data files. For external tables, Spark controls only metadata — `DROP TABLE` only removes the catalog entry, data files remain in their location. Always use external tables in production to prevent accidental data deletion.

**Q: What does MSCK REPAIR TABLE do?**
A: It synchronizes the Hive metastore with the actual partition directories in S3. If you added partition directories to S3 directly (without registering them via SQL), MSCK REPAIR discovers and registers them so they appear in queries. Necessary after bulk loading files directly to S3 for Hive/Spark external tables.
