# 22 — BigQuery SQL

---

## Partitioned Tables

BigQuery partitions divide a table into segments for efficient querying and cost control.

```sql
-- Partition by DATE column (most common):
CREATE TABLE `project.dataset.orders`
(
    order_id    INT64,
    order_date  DATE,
    customer_id INT64,
    amount      FLOAT64
)
PARTITION BY order_date
OPTIONS (require_partition_filter = TRUE,   -- force queries to filter on partition col
         partition_expiration_days = 365);   -- auto-delete partitions older than 365 days

-- Partition by ingestion time (no explicit partition column):
CREATE TABLE `project.dataset.events`
(
    event_type STRING,
    payload    JSON
)
PARTITION BY _PARTITIONDATE;   -- implicit partition column

-- Partition by TIMESTAMP column:
CREATE TABLE `project.dataset.logs`
(
    log_id    INT64,
    logged_at TIMESTAMP
)
PARTITION BY TIMESTAMP_TRUNC(logged_at, DAY);

-- INTEGER RANGE partitioning:
CREATE TABLE `project.dataset.user_events`
(
    user_id    INT64,
    event_type STRING
)
PARTITION BY RANGE_BUCKET(user_id, GENERATE_ARRAY(0, 1000000, 10000));
-- Creates buckets: [0,10000), [10000,20000), ...
```

---

## Clustered Tables

Rows within each partition are sorted by cluster columns, enabling sub-partition pruning.

```sql
-- Partition by date + cluster by customer_id and region:
CREATE TABLE `project.dataset.orders`
(
    order_id    INT64,
    order_date  DATE,
    customer_id INT64,
    region      STRING,
    amount      FLOAT64
)
PARTITION BY order_date
CLUSTER BY customer_id, region;

-- Query benefits:
-- WHERE order_date = '2024-01-15'         → partition pruning (one partition)
-- AND customer_id = 42                    → cluster pruning (few blocks within partition)
-- AND region = 'East'                     → further cluster pruning

-- Clustering column order matters (left-to-right cardinality, like composite index)
-- Maximum 4 clustering columns
```

---

## Partition Pruning

BigQuery only scans partitions whose dates/ranges match the WHERE clause.

```sql
-- Good: explicit partition filter (prunes partitions)
SELECT * FROM `project.dataset.orders`
WHERE order_date = '2024-01-15';            -- exact partition match

WHERE order_date BETWEEN '2024-01-01' AND '2024-01-31';  -- range

-- Bad: function on partition column (no pruning)
WHERE DATE_TRUNC(order_date, MONTH) = '2024-01-01';  -- function prevents pruning
WHERE EXTRACT(YEAR FROM order_date) = 2024;           -- function prevents pruning

-- Fix:
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01';

-- Query job statistics show bytes processed (partition pruning = fewer bytes):
-- Check in BigQuery console or:
SELECT total_bytes_processed
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE job_id = 'your-job-id';
```

---

## UNNEST()

Expand ARRAY type to rows:

```sql
-- Simple unnest:
SELECT user_id, tag
FROM `project.dataset.user_tags`,
     UNNEST(tags) AS tag;

-- Unnest with offset (position in array):
SELECT user_id, tag, pos
FROM `project.dataset.user_tags`,
     UNNEST(tags) AS tag WITH OFFSET AS pos;

-- Unnest inline array:
SELECT *
FROM UNNEST([1, 2, 3, 4, 5]) AS num;

-- Unnest ARRAY of STRUCT:
SELECT order_id, item.product, item.qty
FROM `project.dataset.orders`,
     UNNEST(items) AS item;

-- Generate date array and unnest:
SELECT dt
FROM UNNEST(GENERATE_DATE_ARRAY('2024-01-01', '2024-12-31', INTERVAL 1 DAY)) AS dt;
```

---

## STRUCT / RECORD

Nested structured type — a named tuple:

```sql
-- Column of STRUCT type:
SELECT
    STRUCT('Alice' AS name, 30 AS age) AS customer;

-- Query nested STRUCT field:
SELECT customer.name, customer.age
FROM `project.dataset.customers`;

-- Table with nested STRUCT:
-- Schema:
-- order_id: INTEGER
-- customer: RECORD
--   customer.name: STRING
--   customer.email: STRING

SELECT order_id, customer.name, customer.email
FROM `project.dataset.orders`;

-- STRUCT in array (repeated RECORD):
SELECT order_id, item.product, item.qty
FROM `project.dataset.orders`,
     UNNEST(line_items) AS item;
```

---

## Repeated Fields (ARRAY of STRUCT)

BigQuery's native way to represent one-to-many relationships without joins:

```sql
-- Schema:
-- order_id: INT64
-- items: ARRAY<STRUCT<product_id INT64, quantity INT64, price FLOAT64>>

-- Query all items in all orders:
SELECT order_id, item.product_id, item.quantity, item.price
FROM orders, UNNEST(items) AS item;

-- Aggregate within repeated field (without unnesting):
SELECT
    order_id,
    (SELECT SUM(item.price * item.quantity) FROM UNNEST(items) AS item) AS order_total,
    (SELECT COUNT(*) FROM UNNEST(items)) AS item_count
FROM orders;

-- Filter orders by item criteria:
SELECT order_id
FROM orders
WHERE EXISTS (SELECT 1 FROM UNNEST(items) AS item WHERE item.product_id = 42);
```

---

## WITH RECURSIVE

BigQuery supports recursive CTEs:

```sql
-- Employee hierarchy traversal:
WITH RECURSIVE org_chart AS (
    SELECT employee_id, name, manager_id, 0 AS depth
    FROM employees
    WHERE manager_id IS NULL  -- root nodes

    UNION ALL

    SELECT e.employee_id, e.name, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT * FROM org_chart ORDER BY depth, name;

-- Generate date series (alternative to GENERATE_DATE_ARRAY):
WITH RECURSIVE date_series AS (
    SELECT DATE '2024-01-01' AS dt
    UNION ALL
    SELECT DATE_ADD(dt, INTERVAL 1 DAY)
    FROM date_series
    WHERE dt < DATE '2024-12-31'
)
SELECT dt FROM date_series;
```

---

## APPROX_COUNT_DISTINCT

Approximate unique count using HyperLogLog++ — much faster than exact COUNT(DISTINCT):

```sql
-- Exact (slow, large memory):
SELECT COUNT(DISTINCT user_id) FROM events;

-- Approximate (fast, ~1% error):
SELECT APPROX_COUNT_DISTINCT(user_id) FROM events;

-- For large-scale analytics where exact count isn't critical:
SELECT
    event_date,
    APPROX_COUNT_DISTINCT(user_id) AS approx_dau
FROM events
GROUP BY event_date
ORDER BY event_date;
```

---

## APPROX_QUANTILES

Approximate percentiles using quantile algorithms:

```sql
-- Get approximate percentiles (100 buckets = percentiles):
SELECT APPROX_QUANTILES(amount, 100) AS percentiles FROM orders;
-- Returns an ARRAY of 101 values (0th through 100th percentile)

-- Extract specific percentile:
SELECT APPROX_QUANTILES(amount, 100)[OFFSET(50)]  AS p50_median FROM orders;
SELECT APPROX_QUANTILES(amount, 100)[OFFSET(95)]  AS p95         FROM orders;
SELECT APPROX_QUANTILES(amount, 100)[OFFSET(99)]  AS p99         FROM orders;

-- Compare to exact PERCENTILE_CONT:
SELECT PERCENTILE_CONT(amount, 0.5) OVER() AS exact_p50 FROM orders LIMIT 1;
```

---

## TABLESAMPLE

Sample a fraction of a table for exploration or approximate analytics:

```sql
-- Sample 10% of the table:
SELECT * FROM `project.dataset.orders` TABLESAMPLE SYSTEM (10 PERCENT);

-- Sample 1% of a large table for exploration:
SELECT COUNT(*), AVG(amount)
FROM `project.dataset.events` TABLESAMPLE SYSTEM (1 PERCENT);

-- TABLESAMPLE SYSTEM: samples at the storage block level (approximate percentage)
-- Deterministic alternative: use MOD(FARM_FINGERPRINT(user_id), 100) < 10
-- for consistent 10% sample of the same users across queries
```

---

## FOR SYSTEM_TIME AS OF (Time Travel)

Query historical snapshots of data:

```sql
-- Query data as of a past timestamp (up to 7 days for standard tables):
SELECT * FROM `project.dataset.orders`
FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR);

-- As of a specific time:
SELECT * FROM `project.dataset.orders`
FOR SYSTEM_TIME AS OF '2024-01-15 09:00:00 UTC';

-- Compare current vs historical:
SELECT c.customer_id, c.email AS current_email, h.email AS old_email
FROM `project.dataset.customers` c
JOIN (
    SELECT customer_id, email
    FROM `project.dataset.customers`
    FOR SYSTEM_TIME AS OF '2024-01-01'
) h USING (customer_id)
WHERE c.email != h.email;  -- customers who changed email
```

---

## INFORMATION_SCHEMA

BigQuery metadata queries:

```sql
-- List all tables in a dataset:
SELECT table_name, creation_time, row_count, size_bytes
FROM `project.dataset`.INFORMATION_SCHEMA.TABLES;

-- Table column information:
SELECT table_name, column_name, data_type, is_nullable
FROM `project.dataset`.INFORMATION_SCHEMA.COLUMNS
WHERE table_name = 'orders';

-- Partition information:
SELECT table_name, partition_id, total_rows, total_logical_bytes
FROM `project.dataset`.INFORMATION_SCHEMA.PARTITIONS
WHERE table_name = 'orders'
ORDER BY partition_id DESC;

-- Job history (query audit):
SELECT job_id, creation_time, user_email, total_bytes_processed,
       total_slot_ms, state, query
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 DAY)
ORDER BY total_bytes_processed DESC
LIMIT 20;

-- Identify expensive queries:
SELECT query, user_email, total_bytes_processed / 1e9 AS gb_processed
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
ORDER BY total_bytes_processed DESC
LIMIT 10;
```

---

## Slot Usage and Reservations

```sql
-- Slots = BigQuery's unit of compute (1 slot = 1 CPU equivalent)
-- On-demand: billed per byte scanned (no slot management)
-- Capacity reservations: purchase slots, assign to projects

-- Check slot utilization (requires reservation):
SELECT *
FROM `region-us`.INFORMATION_SCHEMA.JOBS_TIMELINE_BY_ORGANIZATION
WHERE period_start BETWEEN '2024-01-01' AND '2024-01-02';

-- BigQuery ML uses slots for model training
-- Use INFORMATION_SCHEMA.RESERVATIONS to see purchased capacity
```

---

## BigQuery ML

Run ML models in SQL without exporting data:

```sql
-- Create a logistic regression model:
CREATE OR REPLACE MODEL `project.dataset.churn_model`
OPTIONS (model_type = 'logistic_reg', input_label_cols = ['churned']) AS
SELECT
    avg_session_duration,
    monthly_purchases,
    days_since_last_login,
    churned
FROM `project.dataset.user_features`
WHERE train_date < '2024-01-01';

-- Predict:
SELECT user_id, predicted_churned, predicted_churned_probs
FROM ML.PREDICT(MODEL `project.dataset.churn_model`,
    (SELECT user_id, avg_session_duration, monthly_purchases, days_since_last_login
     FROM `project.dataset.user_features`
     WHERE train_date >= '2024-01-01'));

-- Evaluate:
SELECT * FROM ML.EVALUATE(MODEL `project.dataset.churn_model`, ...);

-- Supported model types: linear/logistic regression, k-means, boosted trees,
-- neural network, time series (ARIMA+), matrix factorization, PCA, AutoML
```

---

## MERGE INTO

Full MERGE support in BigQuery:

```sql
MERGE INTO `project.dataset.customers` AS t
USING `project.dataset.customer_updates` AS s
ON t.customer_id = s.customer_id

WHEN MATCHED AND t.updated_at < s.updated_at THEN
    UPDATE SET
        t.name       = s.name,
        t.email      = s.email,
        t.updated_at = s.updated_at

WHEN NOT MATCHED THEN
    INSERT (customer_id, name, email, created_at, updated_at)
    VALUES (s.customer_id, s.name, s.email, CURRENT_TIMESTAMP(), s.updated_at)

WHEN NOT MATCHED BY SOURCE THEN
    DELETE;
```

---

## BigQuery Scripting

Procedural SQL — loops, conditionals, variables:

```sql
-- DECLARE and SET:
DECLARE target_date DATE DEFAULT '2024-01-01';
DECLARE max_date DATE;

SET max_date = (SELECT MAX(order_date) FROM `project.dataset.orders`);

-- IF statement:
IF max_date > target_date THEN
    SELECT 'Data is current';
ELSE
    RAISE USING MESSAGE = 'Data is stale!';
END IF;

-- LOOP:
DECLARE i INT64 DEFAULT 1;
LOOP
    INSERT INTO `project.dataset.audit_log` VALUES (i, CURRENT_TIMESTAMP());
    SET i = i + 1;
    IF i > 10 THEN LEAVE; END IF;
END LOOP;

-- FOR loop over query result:
FOR record IN (SELECT table_name FROM INFORMATION_SCHEMA.TABLES) DO
    EXECUTE IMMEDIATE FORMAT("SELECT COUNT(*) FROM %s", record.table_name);
END FOR;

-- CALL a stored procedure:
CALL `project.dataset.refresh_all_materialized_views`();
```

---

## BigQuery Cheat Sheet

| Feature | Syntax |
|---|---|
| Partition by date | `PARTITION BY order_date` |
| Cluster | `CLUSTER BY customer_id, region` |
| Time travel | `FOR SYSTEM_TIME AS OF '2024-01-01'` |
| Approximate distinct | `APPROX_COUNT_DISTINCT(col)` |
| Approximate percentile | `APPROX_QUANTILES(col, 100)[OFFSET(50)]` |
| Generate date array | `GENERATE_DATE_ARRAY(start, end, INTERVAL 1 DAY)` |
| Unnest | `UNNEST(array_col) AS element` |
| Sample | `TABLESAMPLE SYSTEM(10 PERCENT)` |
| Nested struct field | `col.nested_field` |
| Regex match | `REGEXP_CONTAINS(col, r'pattern')` |

---

## Key Interview Questions

**Q: How does BigQuery partitioning differ from traditional database partitioning?**
A: BigQuery partitioning is based on DATE, TIMESTAMP, INTEGER RANGE, or ingestion time. Queries that filter on the partition column only scan matching partitions. Unlike PostgreSQL where you manage partition creation manually, BigQuery manages partition files automatically. With `require_partition_filter = TRUE`, queries without a partition filter are rejected.

**Q: What is the difference between partitioning and clustering in BigQuery?**
A: Partitioning divides data into separate storage segments (different files) — BigQuery skips entire partitions. Clustering sorts rows within each partition by the cluster columns — BigQuery skips blocks within partitions using block-level metadata. Use both together: partition by date, cluster by customer_id and region.

**Q: What is APPROX_COUNT_DISTINCT and when do you use it?**
A: It uses HyperLogLog++ to estimate distinct counts with ~1% error in milliseconds on any dataset size. Use it for DAU/MAU calculations, cardinality estimation, and any analytics where approximate results are acceptable. Exact COUNT(DISTINCT) can be 10-100x slower on large tables.

**Q: What is BigQuery's time travel and how do you use it for debugging?**
A: `FOR SYSTEM_TIME AS OF 'timestamp'` queries data as it existed at that point in time (up to 7 days back). Use it to recover accidentally deleted/overwritten data, compare before/after ETL runs, and audit historical state. Data from before 7 days cannot be time-traveled to — use table snapshots for longer retention.

**Q: How does BigQuery handle nested and repeated fields?**
A: BigQuery supports ARRAY (repeated) and STRUCT (nested record) natively in the table schema — no need to normalize. This "denormalized schema" avoids JOINs: an orders table can contain an array of line items directly. Use UNNEST to expand arrays into rows for analysis.
