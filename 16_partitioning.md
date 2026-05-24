# 16 — Partitioning

Partitioning divides a large table into smaller physical pieces (partitions) while presenting them as a single logical table. The primary benefit is **partition pruning** — skipping irrelevant partitions at query time.

---

## Why Partitioning Matters

```
Without partitioning:
SELECT * FROM orders WHERE order_date >= '2024-01-01';
→ Scans ALL 10 billion rows

With monthly partitioning:
→ Only scans the 2024-01-* partitions (1/120 of data if 10 years of data)
→ 120x faster for date-filtered queries
```

Other benefits:
- **Easier data management**: drop old partition instead of DELETE (instant)
- **Parallelism**: each partition can be scanned by a separate worker
- **Tiered storage**: move old partitions to cheaper storage (Snowflake, BigQuery)

---

## Range Partitioning

Rows are assigned to partitions based on a value **range**. Most common for dates.

```sql
-- PostgreSQL declarative partitioning:
CREATE TABLE orders (
    order_id    BIGINT,
    order_date  DATE NOT NULL,
    customer_id INT,
    amount      DECIMAL(10,2)
) PARTITION BY RANGE (order_date);

-- Create monthly partitions:
CREATE TABLE orders_2024_01 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2024-02-01');  -- exclusive upper bound

CREATE TABLE orders_2024_02 PARTITION OF orders
    FOR VALUES FROM ('2024-02-01') TO ('2024-03-01');

CREATE TABLE orders_2024_03 PARTITION OF orders
    FOR VALUES FROM ('2024-03-01') TO ('2024-04-01');

-- Queries automatically route to correct partition:
SELECT * FROM orders WHERE order_date >= '2024-01-01' AND order_date < '2024-02-01';
-- Only orders_2024_01 is scanned

-- Default partition for out-of-range values:
CREATE TABLE orders_default PARTITION OF orders DEFAULT;
```

```sql
-- Snowflake: no declarative partitioning — uses micro-partitions automatically
-- Use CLUSTER KEY to encourage co-location:
ALTER TABLE orders CLUSTER BY (TO_DATE(order_date));

-- BigQuery: date partitioning
CREATE TABLE orders
PARTITION BY DATE(order_date)
OPTIONS (partition_expiration_days = 365);

-- Range-based integer partitioning in BigQuery:
CREATE TABLE events
PARTITION BY RANGE_BUCKET(event_type_id, GENERATE_ARRAY(0, 100, 10));

-- Redshift: no declarative partitioning — uses sort keys instead
-- Sort key on date → effective partition pruning via zone maps
```

---

## List Partitioning

Rows assigned to partitions based on discrete **values** in a column.

```sql
-- PostgreSQL:
CREATE TABLE sales (
    sale_id   INT,
    region    VARCHAR(20),
    amount    DECIMAL(10,2)
) PARTITION BY LIST (region);

CREATE TABLE sales_north  PARTITION OF sales FOR VALUES IN ('North', 'Northeast');
CREATE TABLE sales_south  PARTITION OF sales FOR VALUES IN ('South', 'Southeast');
CREATE TABLE sales_west   PARTITION OF sales FOR VALUES IN ('West',  'Northwest');
CREATE TABLE sales_other  PARTITION OF sales DEFAULT;

-- Query: WHERE region = 'North' → only sales_north scanned

-- BigQuery: list partitioning for integer column (using RANGE_BUCKET)
-- Snowflake: no list partitioning — use CLUSTER BY on categorical columns
```

---

## Hash Partitioning

Rows are distributed evenly across N partitions using a **hash function** on the partition key. No natural order — use when you need even distribution without a natural range.

```sql
-- PostgreSQL:
CREATE TABLE user_events (
    event_id    BIGINT,
    user_id     INT,
    event_type  VARCHAR(50),
    occurred_at TIMESTAMP
) PARTITION BY HASH (user_id);

-- Create 4 hash partitions (0 through 3):
CREATE TABLE user_events_0 PARTITION OF user_events FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE user_events_1 PARTITION OF user_events FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE user_events_2 PARTITION OF user_events FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE user_events_3 PARTITION OF user_events FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- user_id=42: hash(42) % 4 → goes to partition (REMAINDER = hash(42) % 4)
-- Even distribution, but partition pruning only works for exact user_id filter

-- Use case: distribute OLTP workload across multiple physical storage units
```

---

## Composite Partitioning

Combine two partitioning strategies (partition of a partition).

```sql
-- PostgreSQL: RANGE + HASH
CREATE TABLE orders (
    order_id    BIGINT,
    order_date  DATE,
    customer_id INT,
    amount      DECIMAL(10,2)
) PARTITION BY RANGE (order_date);

-- Create a range partition that is itself hash-partitioned:
CREATE TABLE orders_2024 PARTITION OF orders
    FOR VALUES FROM ('2024-01-01') TO ('2025-01-01')
    PARTITION BY HASH (customer_id);

CREATE TABLE orders_2024_c0 PARTITION OF orders_2024 FOR VALUES WITH (MODULUS 4, REMAINDER 0);
CREATE TABLE orders_2024_c1 PARTITION OF orders_2024 FOR VALUES WITH (MODULUS 4, REMAINDER 1);
CREATE TABLE orders_2024_c2 PARTITION OF orders_2024 FOR VALUES WITH (MODULUS 4, REMAINDER 2);
CREATE TABLE orders_2024_c3 PARTITION OF orders_2024 FOR VALUES WITH (MODULUS 4, REMAINDER 3);

-- Benefit: range pruning by date, hash distribution within year
```

---

## Partition Pruning

The optimizer skips partitions that cannot contain relevant rows.

```sql
-- See partition pruning in EXPLAIN:
EXPLAIN SELECT * FROM orders WHERE order_date = '2024-01-15';

-- Output shows:
-- Append
--   -> Seq Scan on orders_2024_01  ← only January partition scanned!
-- (orders_2024_02 through orders_default are pruned)

-- Static pruning: happens at plan time (literal values in WHERE)
-- Dynamic pruning: happens at execution time (parameter/subquery values)
SET enable_partition_pruning = on;  -- PostgreSQL (on by default)

-- Anti-patterns that BREAK partition pruning:
WHERE TO_CHAR(order_date, 'YYYY-MM') = '2024-01'   -- function on partition key!
WHERE DATE_TRUNC('month', order_date) = '2024-01-01'  -- function → no pruning

-- Fix: use raw column comparisons
WHERE order_date >= '2024-01-01' AND order_date < '2024-02-01'
```

---

## Partition Key Selection

Good partition key choices:
1. **Date/time column** (most common) — aligns with time-series query patterns
2. **Should appear frequently in WHERE clauses** of production queries
3. **High enough cardinality** to distribute data meaningfully
4. **Low enough cardinality** to not create too many partitions

```sql
-- Good partition keys:
-- order_date, event_date, created_at (for time-series)
-- region, country (for geographic distribution)
-- status combined with date (composite)

-- Bad partition keys:
-- user_id (can be 1B values → too many partitions)
-- amount (continuous range → arbitrary splits)
-- id column (if queries don't filter on it)
```

---

## Over-Partitioning Problems

Too many small partitions create performance problems:

```sql
-- Anti-pattern: partition by day for 10 years = 3650 partitions
-- Problems:
-- 1. Query planner must consider thousands of partitions → slow planning
-- 2. Metadata overhead (each partition has its own catalog entries)
-- 3. Tiny files → many I/O operations for large scans

-- Better:
-- Monthly partitions: 120 for 10 years (manageable)
-- Quarterly partitions: 40 for 10 years

-- BigQuery specific:
-- Max 4000 partitions per table — choose partition granularity accordingly
-- If you need daily with 10 years: monthly at BigQuery scale

-- Small files problem in object storage (S3/GCS):
-- Each partition = separate files
-- 10K tiny files of 1KB each is worse than 10 files of 1MB each
-- Many small file I/O operations → high latency
```

---

## Clustering vs Partitioning

| Aspect | Partitioning | Clustering |
|---|---|---|
| Data organization | Separate physical files per partition | Sorted order within a file/partition |
| Query benefit | Skip irrelevant partitions entirely | Skip row groups within a partition |
| Granularity | Coarse (whole partitions) | Fine (row groups within a partition) |
| Storage | Separate files | Same file, different byte ranges |
| Use case | Very large tables, time-series, region | Within-partition sorting for common filters |

```sql
-- BigQuery: clustered + partitioned table
CREATE TABLE orders
PARTITION BY DATE(order_date)
CLUSTER BY customer_id, region;
-- Partition pruning by date, then cluster skipping by customer_id/region

-- Snowflake: cluster key
ALTER TABLE orders CLUSTER BY (TO_DATE(order_date), region);
-- No physical partition files — micro-partitions are rearranged by these keys

-- Redshift: sort key (analogous to clustering within distribution)
CREATE TABLE orders (...)
SORTKEY (order_date, customer_id);
-- Rows within each node sorted by order_date, customer_id → zone map skipping
```

---

## Small Files Problem

```sql
-- Scenario: streaming pipeline writes one file per minute to S3
-- After 1 year: 525,600 tiny files (1MB each)
-- Query: SELECT SUM(amount) FROM orders WHERE order_date = '2024-01-01'
-- → Must open 1440 files (one per minute for that day) → huge overhead

-- Solutions:
-- 1. Compaction job: periodically merge small files
--    Spark: spark.read.parquet(path).repartition(N).write.parquet(new_path)
--    Delta Lake: OPTIMIZE command
--    Iceberg: table maintenance with bin packing

-- 2. Target file size: aim for 128MB-512MB per file in object storage
-- 3. Coalescing before write:
df.coalesce(10).write.parquet(path)  -- reduce partitions before writing

-- 4. Auto-optimize (Databricks Delta Lake):
ALTER TABLE orders SET TBLPROPERTIES (
    'delta.autoOptimize.optimizeWrite' = 'true',
    'delta.autoOptimize.autoCompact' = 'true'
);
```

---

## Key Interview Questions

**Q: What is the difference between partitioning and indexing?**
A: Partitioning physically splits the table into separate files/segments — queries skip entire partitions (coarse-grained). Indexing creates a separate lookup structure that points to individual rows — useful for high-selectivity point lookups (fine-grained). Partitioning is better for range scans on the partition key; indexing is better for equality lookups on high-cardinality columns.

**Q: What breaks partition pruning?**
A: Applying a function to the partition key in WHERE: `WHERE YEAR(order_date) = 2024` → no pruning because the engine can't determine which partitions satisfy YEAR(...)=2024. Always use raw column range conditions: `WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'`.

**Q: When would you use hash partitioning vs range partitioning?**
A: Range partitioning for time-series data where queries filter by date ranges — you can prune entire time periods. Hash partitioning for even distribution when there's no natural order and queries don't range-scan on the key — useful for load balancing writes across storage nodes.

**Q: What is the small files problem and how do you solve it?**
A: Many tiny files (< few MB) cause excessive I/O overhead — each file requires an open/read/close operation, and file metadata listing is slow at scale. Solve with compaction: periodically merge small files into larger ones (128MB-512MB). Delta Lake OPTIMIZE, Spark coalesce/repartition, or scheduled CTAS operations.

**Q: What is the difference between Snowflake's clustering and traditional partitioning?**
A: Traditional partitioning creates physically separate files per partition value. Snowflake stores data in micro-partitions (50-500MB compressed) and CLUSTER BY re-orders data so related rows land in the same micro-partitions. It's more like clustering/sorting than strict partitioning — pruning works by skipping micro-partitions based on their min/max metadata.
