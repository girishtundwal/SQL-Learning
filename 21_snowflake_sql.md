# 21 — Snowflake SQL

---

## VARIANT / OBJECT / ARRAY

Snowflake's semi-structured data types:

```sql
-- VARIANT: can hold any JSON-compatible value (scalar, object, array)
CREATE TABLE raw_events (
    event_id   INT AUTOINCREMENT PRIMARY KEY,
    payload    VARIANT,                        -- holds any semi-structured data
    loaded_at  TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO raw_events (payload) SELECT
    PARSE_JSON('{"user_id":42,"action":"login","tags":["web","mobile"]}');

-- OBJECT: VARIANT specifically holding a JSON object
-- ARRAY: VARIANT specifically holding a JSON array

-- Access with : notation (Snowflake's path operator):
SELECT payload:user_id::INT    AS user_id  FROM raw_events;
SELECT payload:action::STRING  AS action   FROM raw_events;
SELECT payload:tags[0]::STRING AS first_tag FROM raw_events;  -- first array element

-- Nested:
SELECT payload:metadata:browser::STRING AS browser FROM raw_events;

-- Type casting (always cast VARIANT to a concrete type for analysis):
SELECT
    payload:user_id::INT        AS user_id,
    payload:amount::DECIMAL     AS amount,
    payload:occurred_at::TIMESTAMP AS occurred_at
FROM raw_events;
```

---

## FLATTEN (LATERAL FLATTEN)

Expands a nested array within VARIANT into individual rows:

```sql
-- Event with nested line items:
INSERT INTO raw_events (payload) SELECT
    PARSE_JSON('{"order_id":101,"items":[{"id":10,"qty":2,"price":99.99},{"id":11,"qty":1,"price":49.99}]}');

-- Flatten items array:
SELECT
    e.payload:order_id::INT    AS order_id,
    f.value:id::INT            AS item_id,
    f.value:qty::INT           AS quantity,
    f.value:price::DECIMAL     AS unit_price,
    f.index                    AS array_position
FROM raw_events e,
     LATERAL FLATTEN(input => e.payload:items) f;

-- Flatten keys of an object:
SELECT f.key, f.value
FROM raw_events e,
     LATERAL FLATTEN(input => e.payload) f;
```

---

## Time Travel

Query historical versions of a table at any point within the retention period (1–90 days).

```sql
-- Query data as of a specific timestamp:
SELECT * FROM orders AT (TIMESTAMP => '2024-01-15 09:00:00'::TIMESTAMP);

-- Query data N seconds ago:
SELECT * FROM orders AT (OFFSET => -3600);   -- 1 hour ago

-- Query data as of a specific transaction (statement ID):
SELECT * FROM orders AT (STATEMENT => '01a2b3c4-...');

-- Query data BEFORE a statement ran:
SELECT * FROM orders BEFORE (STATEMENT => '01a2b3c4-...');

-- Recover dropped table (within Time Travel window):
UNDROP TABLE orders;

-- Clone historical data:
CREATE TABLE orders_backup CLONE orders
AT (TIMESTAMP => '2024-01-01 00:00:00'::TIMESTAMP);

-- Configure retention period:
ALTER TABLE orders SET DATA_RETENTION_TIME_IN_DAYS = 30;  -- up to 90 for Enterprise
```

---

## Fail-Safe

Snowflake's disaster recovery — 7 additional days beyond Time Travel for Snowflake to recover data. NOT user-queryable.

```
Time Travel window (1-90 days, configurable)
    ↓
Fail-Safe period (7 days, Snowflake-managed)
    ↓
Data permanently deleted
```

---

## Zero-Copy Cloning

Create instant copies of a table, database, or schema without copying data. Uses metadata only — both share underlying micro-partitions until one is modified.

```sql
-- Clone a table (instant, no data copied):
CREATE TABLE orders_dev CLONE orders;

-- Clone with Time Travel:
CREATE TABLE orders_backup CLONE orders AT (TIMESTAMP => '2024-01-01');

-- Clone an entire schema:
CREATE SCHEMA dev_schema CLONE prod_schema;

-- Clone an entire database:
CREATE DATABASE dev_db CLONE prod_db;

-- When you modify the clone, only changed micro-partitions are newly written
-- Original and clone share unmodified micro-partitions (copy-on-write)
-- Use case: dev/test environments, audit snapshots, quick rollback points
```

---

## Streams (CDC)

A Stream tracks DML changes (INSERT, UPDATE, DELETE) on a source table.

```sql
-- Create a stream on the orders table:
CREATE STREAM orders_stream ON TABLE orders;

-- After some changes to orders table, query the stream:
SELECT * FROM orders_stream;
-- Shows new/changed/deleted rows with metadata:
-- METADATA$ACTION: 'INSERT' or 'DELETE' (UPDATE = DELETE old + INSERT new)
-- METADATA$ISUPDATE: TRUE if this row was part of an UPDATE
-- METADATA$ROW_ID: unique identifier for tracking the row

-- Consume stream in a task:
CREATE TABLE orders_changes AS
SELECT
    METADATA$ACTION,
    METADATA$ISUPDATE,
    order_id,
    customer_id,
    amount
FROM orders_stream;

-- Stream is consumed (offset advances) when you SELECT from it in a DML transaction
-- Stream shows only changes since last consumption

-- Append-only stream (more efficient — only captures INSERTs):
CREATE STREAM orders_insert_stream ON TABLE orders APPEND_ONLY = TRUE;
```

---

## Tasks

Scheduled SQL execution — Snowflake's native cron scheduler.

```sql
-- Simple task:
CREATE TASK refresh_summary
    WAREHOUSE = COMPUTE_WH
    SCHEDULE = 'USING CRON 0 2 * * * America/New_York'  -- daily at 2am ET
AS
    REFRESH MATERIALIZED VIEW monthly_summary;

-- Task with condition (stream-triggered — no schedule):
CREATE TASK process_new_orders
    WAREHOUSE = COMPUTE_WH
    WHEN SYSTEM$STREAM_HAS_DATA('orders_stream')
AS
    INSERT INTO orders_fact
    SELECT order_id, customer_id, amount, CURRENT_TIMESTAMP
    FROM orders_stream WHERE METADATA$ACTION = 'INSERT';

-- Resume / suspend task:
ALTER TASK refresh_summary RESUME;
ALTER TASK refresh_summary SUSPEND;

-- Task history:
SELECT * FROM TABLE(INFORMATION_SCHEMA.TASK_HISTORY()) ORDER BY SCHEDULED_TIME DESC LIMIT 20;

-- DAG of tasks (child depends on parent):
CREATE TASK child_task
    AFTER parent_task
AS SELECT ...;
```

---

## Dynamic Data Masking

Column-level security policies that mask sensitive data for unauthorized users.

```sql
-- Create a masking policy:
CREATE MASKING POLICY email_mask AS (val STRING)
RETURNS STRING ->
    CASE
        WHEN CURRENT_ROLE() IN ('ANALYST', 'ADMIN') THEN val    -- see real email
        ELSE REGEXP_REPLACE(val, '.+@', '****@')                 -- mask local part
    END;

-- Apply to column:
ALTER TABLE customers MODIFY COLUMN email
    SET MASKING POLICY email_mask;

-- Test: query as different roles:
USE ROLE ANALYST;
SELECT email FROM customers;  -- alice@example.com

USE ROLE DEVELOPER;
SELECT email FROM customers;  -- ****@example.com

-- View active masking policies:
SELECT * FROM INFORMATION_SCHEMA.POLICY_REFERENCES
WHERE policy_kind = 'MASKING_POLICY';
```

---

## Clustering Keys

Snowflake clusters data within micro-partitions for query performance. An alternative to traditional partitioning.

```sql
-- Set clustering key (Snowflake reclusters in background):
ALTER TABLE orders CLUSTER BY (TO_DATE(order_timestamp), region);

-- Check clustering information:
SELECT SYSTEM$CLUSTERING_INFORMATION('orders', '(TO_DATE(order_timestamp), region)');
-- Returns average_depth (lower = better clustering), average_overlaps

-- Query benefits from clustering:
-- WHERE order_timestamp >= '2024-01-01'  → prune micro-partitions by date
-- WHERE region = 'West'                  → prune by region

-- Disable clustering:
ALTER TABLE orders SUSPEND RECLUSTER;
ALTER TABLE orders DROP CLUSTERING KEY;
```

---

## Automatic Clustering

Snowflake continuously reclusters data in the background without manual intervention.

```sql
-- Enable automatic clustering (default when cluster key is set):
ALTER TABLE orders RESUME RECLUSTER;

-- View reclustering history:
SELECT * FROM TABLE(INFORMATION_SCHEMA.AUTOMATIC_CLUSTERING_HISTORY(
    TABLE_NAME => 'orders',
    DATE_RANGE_START => DATEADD('day', -7, CURRENT_TIMESTAMP),
    DATE_RANGE_END => CURRENT_TIMESTAMP
));
```

---

## Search Optimization Service

Improves point lookup performance (equality searches on non-clustered columns).

```sql
-- Enable search optimization on a table:
ALTER TABLE customers ADD SEARCH OPTIMIZATION;

-- Enable on specific columns (more targeted):
ALTER TABLE customers ADD SEARCH OPTIMIZATION ON EQUALITY(email, customer_id);

-- Cost: background maintenance on the search access path
-- Best for: highly selective equality lookups on large tables
-- Not for: range queries, LIKE queries (use clustering for those)
```

---

## Result Cache

Snowflake caches query results for 24 hours. If the same query is run again (same SQL, same data), the result is served from cache — free.

```sql
-- Result cache is automatic — no configuration needed
-- Conditions for cache hit:
-- 1. Same SQL text (identical, including whitespace)
-- 2. Table data hasn't changed since the cached result was created
-- 3. No non-deterministic functions (CURRENT_TIMESTAMP, RANDOM)
-- 4. Same role/database/schema context

-- Check if a result came from cache:
-- EXPLAIN output shows "query result reuse"

-- Disable result cache (for benchmarking):
ALTER SESSION SET USE_CACHED_RESULT = FALSE;

-- Disable at warehouse level:
ALTER WAREHOUSE my_wh SET ... ;  -- no direct setting; use ALTER SESSION per connection
```

---

## Micro-Partitions

Snowflake's fundamental storage unit — automatically managed:

```
- Each micro-partition is 50-500 MB of compressed data
- Data is columnar within each micro-partition
- Snowflake stores min/max statistics per column per micro-partition
- Used for automatic partition pruning

Micro-partition 1: orders Jan 1-10
Micro-partition 2: orders Jan 11-20
Micro-partition 3: orders Jan 21-31

Query: WHERE order_date = '2024-01-15'
→ Only micro-partition 2 scanned (pruned 1 and 3 via min/max stats)
```

---

## Virtual Warehouses

Compute clusters that execute queries. Completely separate from storage.

```sql
-- Create a warehouse:
CREATE WAREHOUSE analytics_wh
    WAREHOUSE_SIZE = 'LARGE'        -- XS, S, M, L, XL, 2XL, 3XL, 4XL, 5XL, 6XL
    AUTO_SUSPEND = 60               -- suspend after 60 seconds of inactivity
    AUTO_RESUME = TRUE              -- auto-start on query
    MIN_CLUSTER_COUNT = 1           -- for multi-cluster
    MAX_CLUSTER_COUNT = 3           -- for multi-cluster
    SCALING_POLICY = 'STANDARD';   -- STANDARD or ECONOMY

-- Use a specific warehouse:
USE WAREHOUSE analytics_wh;

-- Scale up for heavy workload:
ALTER WAREHOUSE analytics_wh SET WAREHOUSE_SIZE = 'XLARGE';

-- Check warehouse activity:
SELECT * FROM TABLE(INFORMATION_SCHEMA.WAREHOUSE_METERING_HISTORY(
    DATE_RANGE_START => DATEADD('day', -7, CURRENT_DATE)
));
```

---

## Multi-Cluster Warehouses

Auto-scale horizontally for concurrency:

```sql
-- With MIN=1, MAX=3: Snowflake adds clusters when queue builds up
CREATE WAREHOUSE high_concurrency_wh
    WAREHOUSE_SIZE = 'MEDIUM'
    MIN_CLUSTER_COUNT = 1
    MAX_CLUSTER_COUNT = 5
    SCALING_POLICY = 'ECONOMY';   -- waits longer before adding cluster

-- STANDARD: adds cluster immediately on queue
-- ECONOMY: waits to avoid spinning up clusters unnecessarily
```

---

## QUALIFY

Filter rows based on window function results without a subquery:

```sql
-- Get top sale per region:
SELECT rep_name, region, amount
FROM sales
QUALIFY ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) = 1;

-- Get only the second-highest earner per department:
SELECT name, department, salary
FROM employees
QUALIFY RANK() OVER(PARTITION BY department ORDER BY salary DESC) = 2;

-- Standard SQL equivalent:
WITH ranked AS (
    SELECT *, RANK() OVER(PARTITION BY department ORDER BY salary DESC) AS rnk
    FROM employees
)
SELECT * FROM ranked WHERE rnk = 2;
```

---

## PIVOT / UNPIVOT

```sql
-- PIVOT:
SELECT *
FROM sales
PIVOT (SUM(amount) FOR category IN ('Electronics', 'Furniture', 'Clothing'))
AS pvt;

-- Result: one column per category value
-- rep_name | Electronics | Furniture | Clothing

-- UNPIVOT:
SELECT rep_name, month, revenue
FROM monthly_sales_wide
UNPIVOT (revenue FOR month IN (jan_revenue, feb_revenue, mar_revenue))
AS unpvt;
```

---

## MATCH_RECOGNIZE

Pattern matching across sequences of rows (event sequences):

```sql
-- Find sessions where user had login → purchase → logout pattern:
SELECT *
FROM user_events
MATCH_RECOGNIZE (
    PARTITION BY user_id
    ORDER BY occurred_at
    MEASURES
        FIRST(LOGIN.occurred_at)   AS session_start,
        LAST(LOGOUT.occurred_at)   AS session_end,
        PURCHASE.occurred_at       AS purchase_time
    PATTERN (LOGIN PURCHASE* LOGOUT)
    DEFINE
        LOGIN    AS event_type = 'login',
        PURCHASE AS event_type = 'purchase',
        LOGOUT   AS event_type = 'logout'
);
```

---

## Stages

Snowflake Stages are named storage locations for loading/unloading data:

```sql
-- Internal stage:
CREATE STAGE my_internal_stage;  -- Snowflake manages this storage

-- External S3 stage:
CREATE STAGE my_s3_stage
    URL = 's3://my-bucket/data/'
    CREDENTIALS = (AWS_KEY_ID = '...' AWS_SECRET_KEY = '...');

-- List files in stage:
LIST @my_s3_stage;

-- Put file to internal stage (client upload):
PUT file:///tmp/orders.csv @my_internal_stage AUTO_COMPRESS=TRUE;

-- Remove file:
REMOVE @my_internal_stage/orders.csv;
```

---

## COPY INTO

Bulk load data from a stage into a table:

```sql
-- Load CSV from S3 stage:
COPY INTO orders
FROM @my_s3_stage/orders/
FILE_FORMAT = (TYPE = 'CSV' FIELD_DELIMITER = ',' SKIP_HEADER = 1
               NULL_IF = ('NULL', 'null', '') EMPTY_FIELD_AS_NULL = TRUE)
ON_ERROR = 'CONTINUE'   -- skip bad rows (or ABORT_STATEMENT, SKIP_FILE)
PURGE = TRUE;           -- delete staged files after load

-- Load JSON:
COPY INTO raw_events (payload)
FROM @my_s3_stage/events/
FILE_FORMAT = (TYPE = 'JSON' STRIP_OUTER_ARRAY = TRUE);

-- Check load history:
SELECT * FROM TABLE(INFORMATION_SCHEMA.COPY_HISTORY(
    TABLE_NAME => 'orders',
    START_TIME => DATEADD('hour', -1, CURRENT_TIMESTAMP)
));
```

---

## Snowpipe

Continuous micro-batch ingestion — event-driven, automatically loads new files from a stage.

```sql
-- Create a Snowpipe:
CREATE PIPE orders_pipe
    AUTO_INGEST = TRUE   -- triggered by S3 event notifications
AS
    COPY INTO orders
    FROM @my_s3_stage/orders/
    FILE_FORMAT = (TYPE = 'CSV' SKIP_HEADER = 1);

-- Get SQS ARN to configure S3 event notification:
SHOW PIPES LIKE 'orders_pipe';
-- Note the notification_channel field → configure S3 bucket → SQS → Snowpipe

-- Check pipe status:
SELECT SYSTEM$PIPE_STATUS('orders_pipe');

-- Manual trigger (for testing):
ALTER PIPE orders_pipe REFRESH;
```

---

## Snowflake Cheat Sheet

| Feature | Command |
|---|---|
| Query historical data | `AT (TIMESTAMP => '...')` |
| Clone table instantly | `CREATE TABLE t2 CLONE t1` |
| Recover dropped table | `UNDROP TABLE t` |
| Track changes | `CREATE STREAM s ON TABLE t` |
| Schedule SQL | `CREATE TASK` |
| Bulk load | `COPY INTO table FROM @stage` |
| Continuous ingestion | `CREATE PIPE ... AUTO_INGEST = TRUE` |
| Top-N without subquery | `QUALIFY ROW_NUMBER() OVER(...) = 1` |
| Access JSON field | `col:field::TYPE` |
| Flatten JSON array | `LATERAL FLATTEN(input => col:array)` |

---

## Key Interview Questions

**Q: What are Snowflake micro-partitions and how do they enable partition pruning?**
A: Micro-partitions are Snowflake's storage units (50-500MB compressed columnar data). Snowflake stores min/max statistics for each column in each micro-partition. When a query filters on a column, Snowflake skips micro-partitions where the filter value falls outside the [min, max] range — without any user-managed partitioning schema.

**Q: What is a Snowflake Stream and how does it enable CDC?**
A: A Stream captures a change log of DML operations (INSERT/UPDATE/DELETE) on a table since the last consumption. It tracks changes via hidden metadata columns (METADATA$ACTION, METADATA$ISUPDATE). Combine with Tasks to build automated CDC pipelines: "process changes from stream → consume stream → advance offset."

**Q: What is zero-copy cloning and why is it useful?**
A: Cloning creates an instant copy without physically copying data — both table and clone share the same underlying micro-partitions until one is modified (copy-on-write). Useful for: instant dev/test environments, snapshots for audit, rollback points. No storage cost until data diverges.

**Q: When does Snowflake's result cache apply?**
A: When the exact same query (same SQL text) is re-run against unchanged data within 24 hours. Non-deterministic functions (NOW(), RANDOM()) bypass cache. First run is computed + cached; subsequent identical runs are free. Disable with `USE_CACHED_RESULT = FALSE` for benchmarking.

**Q: What is the difference between a Snowflake Stage and a table?**
A: A Stage is a storage location for files (internal Snowflake storage or external S3/GCS/Azure) used as the landing zone for data loading (COPY INTO) or unloading (COPY INTO location). A table is where queryable, structured data lives after loading.
