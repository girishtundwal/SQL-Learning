# 23 — Redshift SQL

Amazon Redshift is a fully managed petabyte-scale data warehouse based on PostgreSQL. Key difference: it's a **columnar, distributed** MPP (Massively Parallel Processing) database.

---

## Distribution Styles

Distribution style determines **how data is spread across compute nodes**. Choosing correctly minimizes shuffle (redistribution) during joins and aggregations.

```sql
-- EVEN: rows distributed round-robin across all nodes (default)
-- Good for: tables with no common join key, tables not frequently joined
CREATE TABLE staging_events (
    event_id    BIGINT,
    event_type  VARCHAR(50),
    occurred_at TIMESTAMP
) DISTSTYLE EVEN;

-- KEY: rows with the same key value go to the same node
-- Good for: large tables frequently joined on this column
-- Both sides of a join on the distribution key → no redistribution!
CREATE TABLE orders (
    order_id    BIGINT,
    customer_id INT,
    amount      DECIMAL(10,2)
) DISTSTYLE KEY DISTKEY (customer_id);

-- ALL: entire table copied to EVERY node
-- Good for: small dimension tables frequently joined (eliminates shuffle)
CREATE TABLE dim_region (
    region_id   INT,
    region_name VARCHAR(50)
) DISTSTYLE ALL;

-- AUTO: Redshift chooses style automatically (recommended for new tables)
CREATE TABLE orders_auto (order_id BIGINT, ...) DISTSTYLE AUTO;
```

---

## Sort Keys

Defines the **sort order of data on disk** within each node. Enables zone map pruning — skip blocks where the filter value is outside the block's min/max range.

```sql
-- COMPOUND sort key: primary sort by first column, secondary by second
-- Best for queries filtering on the first (or first + second) column
CREATE TABLE orders (
    order_id    BIGINT,
    order_date  DATE,
    customer_id INT,
    amount      DECIMAL(10,2)
)
SORTKEY (order_date, customer_id);
-- Great for: WHERE order_date >= '2024-01-01' AND customer_id = 42

-- INTERLEAVED sort key: equal weight to all columns
-- Better for queries that filter on any subset of columns independently
-- Cost: higher maintenance overhead on VACUUM
CREATE TABLE orders (
    order_id    BIGINT,
    order_date  DATE,
    customer_id INT,
    amount      DECIMAL(10,2)
)
INTERLEAVED SORTKEY (order_date, customer_id);

-- AUTO sort key: Redshift picks sort key automatically
CREATE TABLE orders (...) SORTKEY AUTO;
```

---

## Distkey & Sortkey Selection Guidelines

```sql
-- Choosing DISTKEY:
-- 1. Pick the column most commonly used in JOIN conditions
-- 2. Should have high cardinality (many distinct values → even distribution)
-- 3. Match the distkey of the table you most often join with
-- If orders.customer_id DISTKEY matches customers.customer_id DISTKEY:
--   → Join is co-located (no shuffle) → very fast

-- Choosing SORTKEY:
-- 1. Columns most frequently in WHERE/GROUP BY
-- 2. Date column for time-series tables (most common)
-- 3. Use compound if queries always filter leading column
-- 4. Use interleaved if queries filter on any combination

-- Check distribution quality:
SELECT
    slice,
    COUNT(*) AS row_count
FROM stv_tbl_perm
WHERE name = 'orders'
GROUP BY slice
ORDER BY slice;
-- Ideally similar row_count across all slices (even distribution)
-- Large variation → skew → some slices do much more work
```

---

## VACUUM

Reclaims space and re-sorts data. Essential maintenance after bulk deletes/updates.

```sql
-- VACUUM FULL: reclaim space + re-sort (slowest)
VACUUM FULL orders;

-- VACUUM DELETE ONLY: only reclaim deleted space, no re-sort
VACUUM DELETE ONLY orders;

-- VACUUM SORT ONLY: only re-sort (no space reclaim)
VACUUM SORT ONLY orders;

-- VACUUM REINDEX: rebuild indexes for interleaved sort keys
VACUUM REINDEX orders;

-- View tables needing vacuum:
SELECT "table", unsorted, vacuum_sort_benefit
FROM svv_table_info
WHERE vacuum_sort_benefit > 0
ORDER BY vacuum_sort_benefit DESC;

-- After bulk DELETE or UPDATE, always VACUUM to reclaim space:
DELETE FROM events WHERE event_date < '2022-01-01';
VACUUM DELETE ONLY events;
ANALYZE events;
```

---

## ANALYZE

Updates column statistics used by the query planner:

```sql
-- Analyze a single table:
ANALYZE orders;

-- Analyze a specific column:
ANALYZE orders (customer_id);

-- Analyze all tables in schema:
ANALYZE;

-- View last analyze time:
SELECT "table", last_analyze
FROM svv_table_info
WHERE "schema" = 'public'
ORDER BY last_analyze;

-- Auto-analyze: Redshift runs ANALYZE automatically in the background
-- After large data loads, still run ANALYZE explicitly for immediate effect
```

---

## WLM (Workload Management)

Controls how queries are queued and allocated resources:

```sql
-- WLM queues define priority, concurrency, and memory limits
-- Configured in Redshift console or via parameter groups

-- Automatic WLM (recommended): Redshift dynamically manages memory + concurrency
-- Manual WLM: you define queues with static memory allocations

-- View queue assignments:
SELECT * FROM stv_wlm_service_class_config;

-- View current query queue:
SELECT * FROM stv_wlm_query_state;

-- Assign queries to specific WLM queue:
SET query_group TO 'reporting';     -- match queue label in WLM config
RESET query_group;

-- View WLM queue metrics:
SELECT service_class, num_queued_queries, num_executing_queries
FROM stv_wlm_service_class_state;
```

---

## Concurrency Scaling

Automatically adds read-only compute capacity when queries are queued:

```sql
-- Concurrency scaling is automatic — enabled per WLM queue
-- Enable in WLM configuration: set "Concurrency Scaling Mode" to "auto"

-- When main cluster is busy, overflow queries route to temporary concurrency scaling clusters
-- Cost: charged per second of concurrency scaling usage
-- First 1 hour per day is free per cluster

-- Monitor concurrency scaling activity:
SELECT *
FROM SVL_CONCURRENCY_SCALING_USAGE
WHERE start_time > DATEADD(hour, -24, GETDATE())
ORDER BY start_time DESC;
```

---

## Redshift Spectrum

Query data directly in S3 without loading it into Redshift tables. Queries combine Redshift tables with external S3 data.

```sql
-- Create external schema pointing to S3 data catalog (Glue/Hive):
CREATE EXTERNAL SCHEMA spectrum_schema
FROM DATA CATALOG
DATABASE 'my_glue_database'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftSpectrumRole'
CREATE EXTERNAL DATABASE IF NOT EXISTS;

-- Create external table (metadata only — data stays in S3):
CREATE EXTERNAL TABLE spectrum_schema.orders (
    order_id    BIGINT,
    customer_id INT,
    amount      DECIMAL(10,2),
    order_date  DATE
)
PARTITIONED BY (year INT, month INT)
ROW FORMAT DELIMITED
FIELDS TERMINATED BY ','
STORED AS TEXTFILE
LOCATION 's3://my-bucket/orders/';

-- Query (Redshift processes locally; Spectrum processes S3):
SELECT r.customer_id, SUM(r.revenue) AS redshift_rev, SUM(s.amount) AS s3_amount
FROM redshift_orders r
JOIN spectrum_schema.orders s ON r.customer_id = s.customer_id
WHERE s.year = 2024 AND s.month = 1
GROUP BY r.customer_id;

-- Add partition to external table:
ALTER TABLE spectrum_schema.orders ADD PARTITION (year=2024, month=1)
LOCATION 's3://my-bucket/orders/year=2024/month=1/';
```

---

## Late Binding Views

Views that don't check referenced columns at creation time — useful for schema evolution.

```sql
-- Normal view: validated at CREATE time (fails if table/column doesn't exist)
CREATE VIEW order_summary AS
SELECT order_id, amount FROM orders;

-- Late binding view: NOT validated at create time
CREATE VIEW order_summary_lb AS
SELECT order_id, amount FROM orders
WITH NO SCHEMA BINDING;

-- Use case: create view before external table is created
-- Use case: view survives column renames in source table (doesn't fail at create)
-- Limitation: query may fail at runtime if referenced column doesn't exist

-- Late binding views can reference both Redshift and Spectrum tables
CREATE VIEW combined_orders AS
SELECT order_id, amount FROM spectrum_schema.orders   -- external S3 table
UNION ALL
SELECT order_id, amount FROM redshift_orders          -- Redshift table
WITH NO SCHEMA BINDING;
```

---

## COPY Command

Bulk load data from S3 (or other sources) into Redshift. Much faster than INSERT.

```sql
-- Load CSV from S3:
COPY orders
FROM 's3://my-bucket/orders/2024/01/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftLoadRole'
FORMAT AS CSV
IGNOREHEADER 1
DELIMITER ','
NULL AS 'NULL'
DATEFORMAT 'auto'
TIMEFORMAT 'auto'
GZIP;                -- if files are gzip-compressed

-- Load Parquet from S3:
COPY orders
FROM 's3://my-bucket/orders/2024/01/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftLoadRole'
FORMAT AS PARQUET;

-- Load JSON from S3:
COPY raw_events
FROM 's3://my-bucket/events/2024/01/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftLoadRole'
FORMAT AS JSON 'auto';

-- Check load errors:
SELECT * FROM stl_load_errors ORDER BY starttime DESC LIMIT 20;
```

---

## UNLOAD Command

Export query results to S3:

```sql
-- Export query result to S3 as CSV:
UNLOAD ('SELECT * FROM orders WHERE order_date >= ''2024-01-01''')
TO 's3://my-bucket/exports/orders/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftLoadRole'
FORMAT AS CSV
PARALLEL ON         -- write multiple files in parallel
HEADER              -- include column names
GZIP;

-- Export as Parquet:
UNLOAD ('SELECT * FROM orders')
TO 's3://my-bucket/exports/orders_parquet/'
IAM_ROLE 'arn:aws:iam::123456789:role/RedshiftLoadRole'
FORMAT PARQUET
MAXFILESIZE 256 MB;  -- target file size

-- Check unload manifest:
UNLOAD ('SELECT * FROM orders')
TO 's3://my-bucket/exports/'
IAM_ROLE '...'
MANIFEST;            -- creates a manifest JSON file listing all output files
```

---

## Compression Encodings

Redshift compresses each column independently for storage efficiency:

| Encoding | Best For |
|---|---|
| RAW | No compression (fast writes, no savings) |
| BYTEDICT | Low-cardinality strings (region, status, category) |
| DELTA / DELTA32K | Incrementing integers or dates (IDs, timestamps) |
| LZO | Long strings, text, general purpose |
| ZSTD | High compression with good speed (recommended default) |
| RUNLENGTH | Columns with long runs of same value |
| MOSTLY8/16/32 | Small integers stored in wider types |
| AZ64 | Amazon's algorithm — good for numeric + datetime |

```sql
-- Define encoding at column level:
CREATE TABLE orders (
    order_id    BIGINT          ENCODE DELTA,
    customer_id INT             ENCODE BYTEDICT,
    status      VARCHAR(20)     ENCODE BYTEDICT,
    amount      DECIMAL(10,2)   ENCODE AZ64,
    order_date  DATE            ENCODE AZ64,
    notes       VARCHAR(1000)   ENCODE LZO
);

-- Analyze compression recommendations:
ANALYZE COMPRESSION orders;

-- Auto encoding (recommended — Redshift picks optimal encoding):
CREATE TABLE orders (order_id BIGINT, ...) ENCODE AUTO;
```

---

## Redshift Cheat Sheet

| Feature | Command/Concept |
|---|---|
| Distribute by column | `DISTKEY (column)` |
| Copy to all nodes | `DISTSTYLE ALL` |
| Sort data on disk | `SORTKEY (column)` |
| Bulk load from S3 | `COPY table FROM 's3://...' IAM_ROLE '...'` |
| Export to S3 | `UNLOAD (...) TO 's3://...'` |
| Query S3 data | Redshift Spectrum + external schema |
| Reclaim space + resort | `VACUUM orders` |
| Update statistics | `ANALYZE orders` |
| Column compression | `ENCODE ZSTD` or `ENCODE AUTO` |
| Check skew | Query `stv_tbl_perm` by slice |

---

## Key Interview Questions

**Q: What is a DISTKEY and how does it affect query performance?**
A: DISTKEY assigns all rows with the same key value to the same compute node. When two tables are joined on matching DISTKEY columns, both sides are co-located — no network shuffle needed. Wrong DISTKEY → redistribution → slow joins. Choose the DISTKEY column that appears most frequently in JOIN conditions.

**Q: When would you use DISTSTYLE ALL vs KEY vs EVEN?**
A: ALL copies the entire table to every node — use for small dimension tables (< few hundred MB) to enable co-located joins. KEY distributes by a column value — use for large fact tables in star schema joins. EVEN distributes round-robin — use for staging tables or tables without a natural join key.

**Q: What is the difference between compound and interleaved sort keys?**
A: Compound sort keys are effective when queries filter on the leading columns — performance degrades for non-leading columns. Interleaved sort keys give equal weight to each column — good when queries filter on any subset, but VACUUM REINDEX is required to maintain performance and is expensive.

**Q: What is Redshift Spectrum and when would you use it?**
A: Spectrum extends Redshift to query data directly in S3 using external tables — no loading required. Use it for: cold data you rarely query (query from S3 occasionally), data too large to fit in Redshift nodes, or querying the same data from both Redshift and EMR/Athena. Spectrum uses separate compute from your Redshift cluster.

**Q: Why is COPY preferred over INSERT for loading data into Redshift?**
A: COPY parallelizes loading across all compute nodes, loads directly from S3 with compression, bypasses the single-leader parse/plan bottleneck, and is dramatically faster (100x+) for bulk loads. INSERT sends data through the leader node, is serialized, and is only appropriate for small row counts.
