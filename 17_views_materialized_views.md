# 17 — Views & Materialized Views

---

## CREATE VIEW

A view is a **named saved query** — it stores the SQL, not the data. Every time you query a view, the underlying SQL is executed.

```sql
-- Create a view:
CREATE VIEW active_employees AS
SELECT employee_id, name, department, salary
FROM employees
WHERE status = 'active';

-- Query the view like a table:
SELECT * FROM active_employees WHERE department = 'Engineering';

-- The view expands to:
-- SELECT employee_id, name, department, salary
-- FROM (SELECT employee_id, name, department, salary FROM employees WHERE status = 'active') v
-- WHERE department = 'Engineering';

-- List views (PostgreSQL):
SELECT viewname, definition FROM pg_views WHERE schemaname = 'public';

-- Drop a view:
DROP VIEW IF EXISTS active_employees;

-- Replace view (PostgreSQL — must keep column names/types):
CREATE OR REPLACE VIEW active_employees AS
SELECT employee_id, name, department, salary, email
FROM employees
WHERE status = 'active';
```

---

## Updatable Views

A view is updatable if it maps directly to one underlying table without aggregations, DISTINCT, GROUP BY, or set operations.

```sql
-- Updatable view (simple filter on one table):
CREATE VIEW engineering_dept AS
SELECT employee_id, name, salary, status
FROM employees
WHERE department = 'Engineering';

-- These DML operations work on an updatable view:
UPDATE engineering_dept SET salary = 100000 WHERE employee_id = 1;
INSERT INTO engineering_dept (employee_id, name, salary, status)
    VALUES (10, 'New Hire', 80000, 'active');
DELETE FROM engineering_dept WHERE employee_id = 1;

-- WITH CHECK OPTION: prevents inserts/updates that would make row invisible to view
CREATE VIEW active_only AS
SELECT * FROM employees WHERE status = 'active'
WITH CHECK OPTION;
-- Now you cannot INSERT with status='inactive' through this view — it would disappear

-- Non-updatable views (cause errors on DML):
-- SELECT with aggregation (SUM, COUNT, etc.)
-- SELECT with DISTINCT
-- SELECT with GROUP BY / HAVING
-- SELECT with UNION
-- SELECT on multiple tables (JOIN)
```

---

## Materialized Views

A materialized view **stores the query result** as a physical table. Unlike regular views, queries read the stored data (fast), not the underlying base tables.

```sql
-- PostgreSQL: create and populate on creation:
CREATE MATERIALIZED VIEW monthly_sales AS
SELECT
    DATE_TRUNC('month', order_date) AS month,
    region,
    SUM(amount) AS total_revenue,
    COUNT(*)    AS order_count
FROM orders
GROUP BY DATE_TRUNC('month', order_date), region;

-- Query the materialized view (reads cached data, very fast):
SELECT * FROM monthly_sales WHERE month = '2024-01-01' ORDER BY total_revenue DESC;

-- Data is STALE until refreshed — this is the tradeoff
-- Refresh (blocking by default):
REFRESH MATERIALIZED VIEW monthly_sales;

-- Refresh without blocking reads (requires unique index on MV):
CREATE UNIQUE INDEX ON monthly_sales (month, region);
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales;

-- Drop:
DROP MATERIALIZED VIEW monthly_sales;
```

---

## Indexed Views (SQL Server)

SQL Server's equivalent of materialized views — views with a clustered index (persists the data).

```sql
-- SQL Server: first create the view with SCHEMABINDING
CREATE VIEW dbo.order_summary
WITH SCHEMABINDING AS
SELECT
    customer_id,
    COUNT_BIG(*) AS order_count,     -- COUNT_BIG required (not COUNT)
    SUM(amount) AS total_amount
FROM dbo.orders
GROUP BY customer_id;

-- Create unique clustered index to materialize it:
CREATE UNIQUE CLUSTERED INDEX idx_order_summary ON dbo.order_summary (customer_id);

-- Now the view data is persisted and auto-updated on base table changes
-- SQL Server can use this view even without explicit reference (query rewriting)
```

---

## REFRESH MATERIALIZED VIEW

```sql
-- Basic refresh (acquires exclusive lock, blocks reads):
REFRESH MATERIALIZED VIEW monthly_sales;

-- Concurrent refresh (requires unique index, no read block):
REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales;
-- Creates a new version, swaps them atomically

-- When to refresh:
-- 1. Scheduled (cron job): daily, hourly depending on staleness tolerance
-- 2. After source data loads: refresh after ETL completes
-- 3. On demand: applications trigger refresh when needed

-- Schedule refresh with pg_cron (PostgreSQL extension):
SELECT cron.schedule('refresh_monthly_sales', '0 1 * * *',
    'REFRESH MATERIALIZED VIEW CONCURRENTLY monthly_sales');

-- Check last refresh:
SELECT schemaname, matviewname, last_refresh
FROM pg_matviews;
```

---

## Incremental Refresh Concepts

Full refresh rescans all base data. Incremental refresh only processes changed rows.

```sql
-- PostgreSQL: no native incremental refresh — must implement manually
-- Pattern: track changes with a watermark table

CREATE TABLE mv_refresh_state (
    mv_name      VARCHAR(100) PRIMARY KEY,
    last_refreshed_at TIMESTAMPTZ
);

-- Manual incremental update:
INSERT INTO mv_refresh_state VALUES ('monthly_sales', '1970-01-01');

WITH new_orders AS (
    SELECT order_id, order_date, region, amount
    FROM orders
    WHERE created_at > (SELECT last_refreshed_at FROM mv_refresh_state
                        WHERE mv_name = 'monthly_sales')
)
-- Merge new aggregations into existing materialized result
UPDATE monthly_sales ms
SET total_revenue = ms.total_revenue + na.sum_amount,
    order_count   = ms.order_count + na.new_count
FROM (
    SELECT DATE_TRUNC('month', order_date) AS month, region,
           SUM(amount) AS sum_amount, COUNT(*) AS new_count
    FROM new_orders GROUP BY 1, 2
) na
WHERE ms.month = na.month AND ms.region = na.region;

UPDATE mv_refresh_state SET last_refreshed_at = NOW() WHERE mv_name = 'monthly_sales';
```

---

## Views vs CTEs vs Subqueries

| Aspect | View | CTE | Subquery |
|---|---|---|---|
| Persistence | Permanent (stored in DB) | Session-only (current query) | Inline (current query) |
| Reusable across queries | Yes | No (only within one query) | No |
| Materialized? | No (by default) | Depends on engine | No |
| Debuggable | Yes (query view def) | Yes (isolate + test) | Harder |
| Performance | View is re-executed each time | May inline or materialize | Always inlined |

```sql
-- Use a VIEW when:
-- Logic needs to be shared across many different queries
-- You want access control (grant on view, not base table)
-- You need to hide complexity (joins, filters)

-- Use a CTE when:
-- Logic is complex but only needed in this query
-- Need intermediate steps within one query
-- Recursive traversal

-- Use a subquery when:
-- Simple one-off logic
-- Short, doesn't obscure reading
```

---

## Materialized Views in Snowflake

```sql
-- Snowflake: materialized views auto-refresh in the background (no manual refresh)
CREATE OR REPLACE MATERIALIZED VIEW mv_customer_summary AS
SELECT
    customer_id,
    COUNT(*) AS order_count,
    SUM(amount) AS total_spent
FROM orders
GROUP BY customer_id;

-- Limitations in Snowflake:
-- Cannot use JOINs (single table or single table + subquery only)
-- Cannot use window functions
-- Cannot use GROUP BY with ROLLUP/CUBE
-- Cannot use LIMIT, HAVING, or outer queries

-- Auto-refresh: happens transparently when base table changes
-- Query: SELECT * FROM mv_customer_summary WHERE customer_id = 5;
-- If base table changed since last refresh, Snowflake refreshes first

-- Cost: materialized view maintenance uses compute credits
-- Cluster keys can be applied to MVs for further optimization
```

---

## Materialized Views in BigQuery

```sql
-- BigQuery: materialized views with scheduled refresh
CREATE MATERIALIZED VIEW my_dataset.mv_monthly_revenue AS
SELECT
    DATE_TRUNC(order_date, MONTH) AS month,
    region,
    SUM(amount) AS revenue
FROM my_dataset.orders
GROUP BY month, region;

-- Key behaviors:
-- BigQuery MVs are NOT user-refreshable — they refresh automatically
-- Incremental refresh: BigQuery detects changed partitions and refreshes only those
-- Smart query rewriting: BigQuery may automatically use an MV even if you query the base table

-- Staleness: base table data is visible in MV within a few minutes
-- If more than 30 minutes stale, BigQuery reads from base table directly

-- Limitations:
-- Supported: aggregations, simple joins
-- Not supported: window functions, non-deterministic functions, complex subqueries
```

---

## Materialized Views in Redshift

```sql
-- Redshift: manual or automatic refresh
CREATE MATERIALIZED VIEW mv_sales_summary AS
SELECT
    DATE_TRUNC('month', order_date) AS month,
    region,
    SUM(amount) AS revenue
FROM orders
GROUP BY 1, 2;

-- Manual refresh:
REFRESH MATERIALIZED VIEW mv_sales_summary;

-- Auto refresh (enable with table property):
CREATE MATERIALIZED VIEW mv_sales_summary
AUTO REFRESH YES AS
SELECT ...;

-- Incremental refresh support:
-- Works when base table uses Amazon Redshift's change tracking
-- Only aggregation and filter MVs support incremental refresh

-- Query the MV:
SELECT * FROM mv_sales_summary WHERE month = '2024-01-01';
```

---

## Key Interview Questions

**Q: What is the difference between a view and a materialized view?**
A: A view stores only the SQL definition — every query re-executes the SQL against the base tables (data is always current, but can be slow). A materialized view stores the actual query result — queries are fast because they read cached data, but data can become stale until refreshed.

**Q: When would you choose a materialized view over a regular view?**
A: When the underlying query is expensive (large aggregations, complex joins) and you can tolerate some staleness. Materialized views trade freshness for speed. Use them for dashboards, summary tables, and pre-aggregated metrics where refreshing every N minutes or on a schedule is acceptable.

**Q: What is REFRESH MATERIALIZED VIEW CONCURRENTLY and when should you use it?**
A: It rebuilds the materialized view without blocking concurrent reads — a new version is built, then swapped atomically. Requires a unique index on the materialized view. Use in production when you can't afford downtime/read blocking during refresh.

**Q: What are the limitations of Snowflake materialized views?**
A: No JOINs (single source table only), no window functions, no LIMIT, no HAVING, no ROLLUP/CUBE. They auto-refresh transparently in the background. Cost is incurred for background maintenance.

**Q: What is query rewriting in BigQuery materialized views?**
A: BigQuery can automatically route queries against the base table to the materialized view instead, even if you don't reference the MV in your query. If the MV contains the required data and is sufficiently fresh, BigQuery rewrites the query to use it — faster and cheaper than the original query.
