# 27 — Metadata & System Queries

---

## INFORMATION_SCHEMA

ANSI-standard schema containing metadata about database objects. Available in PostgreSQL, BigQuery, Snowflake, SQL Server, MySQL.

```sql
-- List all tables in current schema:
SELECT table_name, table_type
FROM information_schema.tables
WHERE table_schema = 'public'
ORDER BY table_name;

-- List columns for a specific table:
SELECT column_name, data_type, is_nullable, column_default
FROM information_schema.columns
WHERE table_schema = 'public'
  AND table_name   = 'orders'
ORDER BY ordinal_position;

-- List all views:
SELECT table_name AS view_name, view_definition
FROM information_schema.views
WHERE table_schema = 'public';

-- List constraints (PKs, FKs, UNIQUEs):
SELECT
    tc.constraint_name,
    tc.table_name,
    tc.constraint_type,
    kcu.column_name
FROM information_schema.table_constraints tc
JOIN information_schema.key_column_usage kcu
    ON tc.constraint_name = kcu.constraint_name
WHERE tc.table_schema = 'public'
ORDER BY tc.table_name, tc.constraint_type;

-- Referential constraints (FK targets):
SELECT
    rc.constraint_name,
    kcu.table_name AS fk_table,
    kcu.column_name AS fk_column,
    ccu.table_name AS pk_table,
    ccu.column_name AS pk_column
FROM information_schema.referential_constraints rc
JOIN information_schema.key_column_usage kcu ON rc.constraint_name = kcu.constraint_name
JOIN information_schema.constraint_column_usage ccu ON rc.unique_constraint_name = ccu.constraint_name;
```

---

## Querying Table Sizes (PostgreSQL)

```sql
-- Size of a specific table (heap + TOAST):
SELECT pg_size_pretty(pg_total_relation_size('orders')) AS total_size;

-- Size breakdown: heap, indexes, TOAST:
SELECT
    pg_size_pretty(pg_relation_size('orders'))           AS heap_size,
    pg_size_pretty(pg_indexes_size('orders'))            AS indexes_size,
    pg_size_pretty(pg_total_relation_size('orders'))     AS total_size;

-- Top 20 largest tables:
SELECT
    schemaname,
    tablename,
    pg_size_pretty(pg_total_relation_size(schemaname || '.' || tablename)) AS total_size,
    pg_total_relation_size(schemaname || '.' || tablename) AS size_bytes
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY size_bytes DESC
LIMIT 20;

-- BigQuery:
SELECT table_name, size_bytes / 1e9 AS size_gb, row_count
FROM `project.dataset`.INFORMATION_SCHEMA.TABLE_STORAGE;

-- Snowflake:
SELECT TABLE_NAME, TABLE_SCHEMA, BYTES / 1024 / 1024 AS size_mb, ROW_COUNT
FROM information_schema.tables
WHERE TABLE_SCHEMA = 'PUBLIC'
ORDER BY BYTES DESC;
```

---

## Row Counts Across Tables

```sql
-- PostgreSQL: approximate counts from statistics (fast):
SELECT
    schemaname,
    tablename,
    n_live_tup AS approx_row_count
FROM pg_stat_user_tables
ORDER BY n_live_tup DESC;

-- PostgreSQL: exact counts (slow for large tables):
SELECT schemaname, tablename,
    (SELECT COUNT(*) FROM pg_class c
     JOIN pg_namespace n ON c.relnamespace = n.oid
     WHERE n.nspname = schemaname AND c.relname = tablename) AS exact_count
FROM pg_tables WHERE schemaname = 'public';

-- Dynamic SQL to count all tables (PostgreSQL function):
SELECT
    schemaname || '.' || tablename AS full_table,
    n_live_tup AS approx_count
FROM pg_stat_user_tables
WHERE schemaname = 'public'
ORDER BY approx_count DESC;

-- Snowflake:
SELECT TABLE_NAME, ROW_COUNT FROM information_schema.tables
WHERE TABLE_SCHEMA = 'PUBLIC' ORDER BY ROW_COUNT DESC;
```

---

## Finding Missing Primary Keys

```sql
-- Tables without a primary key:
SELECT table_name
FROM information_schema.tables
WHERE table_schema = 'public'
  AND table_type = 'BASE TABLE'
  AND table_name NOT IN (
    SELECT table_name
    FROM information_schema.table_constraints
    WHERE constraint_type = 'PRIMARY KEY'
      AND table_schema = 'public'
  );

-- PostgreSQL: using system catalog:
SELECT c.relname AS table_name
FROM pg_class c
JOIN pg_namespace n ON c.relnamespace = n.oid
WHERE c.relkind = 'r'  -- regular table
  AND n.nspname = 'public'
  AND NOT EXISTS (
    SELECT 1 FROM pg_constraint pk
    WHERE pk.conrelid = c.oid AND pk.contype = 'p'
  );
```

---

## Listing Indexes

```sql
-- PostgreSQL: list all indexes with size:
SELECT
    schemaname,
    tablename,
    indexname,
    indexdef,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_indexes
JOIN pg_stat_user_indexes ON indexname = relname
WHERE schemaname = 'public'
ORDER BY pg_relation_size(indexrelid) DESC;

-- Index usage stats (find unused indexes):
SELECT
    schemaname,
    tablename,
    indexname,
    idx_scan AS times_used,
    idx_tup_read,
    pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE schemaname = 'public'
ORDER BY idx_scan ASC;  -- low scan count = potentially unused

-- MySQL: show indexes on a table:
SHOW INDEX FROM orders;

-- SQL Server:
SELECT i.name AS index_name, c.name AS column_name, i.type_desc
FROM sys.indexes i
JOIN sys.index_columns ic ON i.object_id = ic.object_id AND i.index_id = ic.index_id
JOIN sys.columns c ON ic.object_id = c.object_id AND ic.column_id = c.column_id
WHERE OBJECT_NAME(i.object_id) = 'orders';
```

---

## Query History

```sql
-- PostgreSQL: pg_stat_statements (requires extension)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;

SELECT
    query,
    calls,
    total_exec_time / calls AS avg_ms,
    total_exec_time,
    rows,
    shared_blks_hit,
    shared_blks_read
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;

-- Reset statistics:
SELECT pg_stat_statements_reset();

-- Snowflake: query history view
SELECT
    QUERY_ID,
    QUERY_TEXT,
    DATABASE_NAME,
    SCHEMA_NAME,
    USER_NAME,
    ROLE_NAME,
    WAREHOUSE_NAME,
    EXECUTION_TIME,
    BYTES_SCANNED,
    ROWS_RETURNED,
    START_TIME
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY(
    DATE_RANGE_START => DATEADD('hour', -24, CURRENT_TIMESTAMP),
    RESULT_LIMIT => 100
))
ORDER BY EXECUTION_TIME DESC;

-- BigQuery: job history
SELECT
    job_id,
    creation_time,
    user_email,
    total_bytes_processed / 1e9 AS gb_processed,
    total_slot_ms / 1000 AS slot_seconds,
    statement_type,
    query
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)
ORDER BY total_bytes_processed DESC
LIMIT 20;
```

---

## Running Queries

```sql
-- PostgreSQL: currently executing queries
SELECT
    pid,
    now() - pg_stat_activity.query_start AS duration,
    query,
    state,
    usename,
    application_name,
    client_addr
FROM pg_stat_activity
WHERE state = 'active'
  AND query NOT LIKE '%pg_stat_activity%'
ORDER BY duration DESC;

-- Kill a long-running query:
SELECT pg_cancel_backend(pid);      -- send SIGINT (graceful cancel)
SELECT pg_terminate_backend(pid);   -- send SIGTERM (force terminate)

-- Snowflake: currently running queries
SELECT *
FROM TABLE(INFORMATION_SCHEMA.CURRENT_WAREHOUSE_QUERY_HISTORY())
WHERE EXECUTION_STATUS = 'RUNNING';

-- BigQuery: running jobs (from console or bq CLI)
-- In SQL:
SELECT * FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE state = 'RUNNING';
```

---

## Locks

```sql
-- PostgreSQL: view all locks
SELECT
    pg_locks.pid,
    pg_locks.locktype,
    pg_locks.relation::regclass AS locked_relation,
    pg_locks.mode,
    pg_locks.granted,
    pg_stat_activity.query,
    now() - pg_stat_activity.query_start AS lock_duration
FROM pg_locks
JOIN pg_stat_activity ON pg_locks.pid = pg_stat_activity.pid
WHERE pg_locks.locktype = 'relation'
ORDER BY lock_duration DESC;

-- Find blocking locks:
SELECT
    blocked.pid    AS blocked_pid,
    blocked.query  AS blocked_query,
    blocking.pid   AS blocking_pid,
    blocking.query AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))
WHERE cardinality(pg_blocking_pids(blocked.pid)) > 0;

-- MySQL: show locks
SHOW ENGINE INNODB STATUS;
SELECT * FROM information_schema.INNODB_LOCKS;

-- SQL Server: show blocking
SELECT
    request_session_id AS blocked_spid,
    blocking_session_id AS blocking_spid,
    wait_type,
    wait_time / 1000.0 AS wait_seconds
FROM sys.dm_exec_requests
WHERE blocking_session_id > 0;
```

---

## SHOW TABLES / SHOW COLUMNS / DESCRIBE TABLE

```sql
-- MySQL:
SHOW TABLES;                     -- list all tables
SHOW COLUMNS FROM orders;        -- list columns
DESCRIBE orders;                 -- same as SHOW COLUMNS

-- PostgreSQL:
\dt                              -- psql: list tables
\d orders                        -- psql: describe table (columns, constraints, indexes)
SELECT * FROM pg_tables WHERE schemaname = 'public';  -- SQL version

-- Snowflake:
SHOW TABLES IN SCHEMA my_db.public;
SHOW COLUMNS IN TABLE orders;
DESCRIBE TABLE orders;

-- BigQuery (bq CLI):
-- bq show --format=prettyjson project:dataset.orders

-- SQL Server:
SELECT name FROM sys.tables;    -- list tables
EXEC sp_columns 'orders';       -- describe columns
```

---

## Audit Logging

```sql
-- PostgreSQL: log all queries to pg_log (configure in postgresql.conf)
-- log_statement = 'all'  (or 'mod' for write operations only)
-- log_min_duration_statement = 1000  (log queries taking > 1 second)

-- View recent audit entries via pg_stat_statements (if extension enabled):
SELECT query, calls, last_execution_time FROM pg_stat_statements;

-- Snowflake: access history (who accessed what data)
SELECT
    USER_NAME,
    QUERY_TEXT,
    OBJECTS_ACCESSED,        -- tables/views read
    BASE_OBJECTS_ACCESSED,   -- underlying base tables
    QUERY_START_TIME
FROM SNOWFLAKE.ACCOUNT_USAGE.ACCESS_HISTORY
WHERE QUERY_START_TIME > DATEADD('day', -7, CURRENT_TIMESTAMP)
ORDER BY QUERY_START_TIME DESC;

-- Snowflake: who created/dropped tables:
SELECT
    USER_NAME,
    EVENT_TYPE,
    OBJECT_NAME,
    EVENT_TIMESTAMP
FROM SNOWFLAKE.ACCOUNT_USAGE.LOGIN_HISTORY
ORDER BY EVENT_TIMESTAMP DESC;

-- BigQuery: audit logs in Cloud Logging
-- query via: protoPayload.methodName = "jobservice.query"

-- Best practice: enable audit logging at DB level + forward to centralized log store
```

---

## Data Lineage Basics

```sql
-- Column-level lineage: tracking which columns flow from which source tables

-- Example: document lineage in dbt YAML:
-- In schema.yml:
-- models:
--   - name: fact_orders
--     columns:
--       - name: revenue
--         description: "Calculated as quantity * unit_price. Source: orders.quantity, orders.unit_price"

-- PostgreSQL: query view definitions to extract source tables:
SELECT
    v.viewname,
    v.definition
FROM pg_views v
WHERE v.schemaname = 'public';

-- Parse the definition to find FROM clause sources

-- Snowflake: query lineage available via Snowsight UI and ACCOUNT_USAGE views
-- data lineage graph shows table → view → downstream query relationships

-- Modern lineage tools: OpenLineage (standard), dbt docs, Atlan, DataHub, Marquez
```

---

## Key Interview Questions

**Q: How do you find slow queries in PostgreSQL?**
A: Enable `pg_stat_statements` extension and query it: `SELECT query, total_exec_time/calls AS avg_ms FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 20`. For actively running queries: `SELECT pid, query, now()-query_start AS duration FROM pg_stat_activity WHERE state='active'`.

**Q: How do you find unused indexes in PostgreSQL?**
A: Query `pg_stat_user_indexes`: `SELECT indexname, idx_scan AS usage_count FROM pg_stat_user_indexes WHERE idx_scan = 0`. Zero scans = unused index. Consider dropping these — they slow down writes without helping reads.

**Q: How do you find blocking queries in PostgreSQL?**
A: Use `pg_blocking_pids()`: `SELECT blocked.pid, blocked.query, blocking.pid, blocking.query FROM pg_stat_activity blocked JOIN pg_stat_activity blocking ON blocking.pid = ANY(pg_blocking_pids(blocked.pid))`. Then `pg_terminate_backend(blocking_pid)` if needed.

**Q: How do you audit who ran what query in Snowflake?**
A: Use `SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY` for query-level audit and `ACCESS_HISTORY` for column-level access tracking. These views show user, role, timestamp, SQL text, and objects accessed. Requires the ACCOUNTADMIN role or appropriate grants.

**Q: How do you find the largest tables in a PostgreSQL database?**
A: Query `pg_total_relation_size()`: `SELECT tablename, pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) FROM pg_tables WHERE schemaname='public' ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC`.
