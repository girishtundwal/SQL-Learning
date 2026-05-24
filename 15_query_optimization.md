# 15 — Query Optimization & Execution Plans

Understanding how the database plans and executes your query is a core senior DE skill.

---

## EXPLAIN

Shows the **query execution plan** without actually running the query. Shows estimated costs and row counts.

```sql
-- PostgreSQL:
EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';

-- Output:
-- Seq Scan on employees  (cost=0.00..18.50 rows=150 width=120)
--   Filter: ((department)::text = 'Engineering'::text)

-- Reading EXPLAIN output:
-- cost=startup_cost..total_cost   (in arbitrary cost units, not milliseconds)
-- rows=estimated_rows_returned
-- width=estimated_bytes_per_row

-- Snowflake:
EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';

-- BigQuery: Query Execution Plan in BigQuery UI / INFORMATION_SCHEMA.JOBS
```

---

## EXPLAIN ANALYZE

Runs the query AND shows actual vs. estimated statistics. The ground truth for performance tuning.

```sql
EXPLAIN ANALYZE SELECT * FROM employees WHERE department = 'Engineering';

-- Output:
-- Seq Scan on employees  (cost=0.00..18.50 rows=150 width=120)
--                        (actual time=0.012..0.124 rows=143 loops=1)
--   Filter: ((department)::text = 'Engineering'::text)
--   Rows Removed by Filter: 857
-- Planning Time: 0.5 ms
-- Execution Time: 0.8 ms

-- Key things to check:
-- rows estimate ≈ actual rows? (if way off → stale statistics → run ANALYZE)
-- actual time: where is the time being spent?
-- loops: how many times this node executed (important in nested loops)

-- PostgreSQL options:
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, FORMAT JSON)
SELECT * FROM employees WHERE department = 'Engineering';
-- BUFFERS: shows shared_hits (from cache) vs shared_read (from disk)
-- FORMAT JSON/YAML: machine-readable output for tools like pgBadger
```

---

## Query Planner Basics

The **cost-based optimizer** picks a plan by:
1. Generating candidate plans (different join orders, access methods)
2. Estimating cost using **table statistics** (pg_statistic)
3. Picking the plan with the lowest estimated total cost

```sql
-- Update statistics so optimizer has fresh data (PostgreSQL):
ANALYZE employees;
ANALYZE;            -- analyze ALL tables in current database

-- View planner statistics:
SELECT tablename, attname, n_distinct, correlation
FROM pg_stats
WHERE tablename = 'employees';

-- n_distinct: estimated distinct values (-1 = all unique)
-- correlation: how well column order correlates with physical order (1.0 = perfect)
```

---

## Sequential Scan (Seq Scan)

Reads every row in the table. Chosen when:
- No useful index exists
- Index selectivity is low (many rows match)
- Table is small (index overhead not worth it)

```sql
EXPLAIN SELECT * FROM small_table;
-- Seq Scan on small_table (cost=0.00..1.05 rows=5 width=100)

-- Seq Scan is not always bad:
-- Reading many rows → seq scan is faster than many random index reads
-- The optimizer knows this — trust it unless you have a specific reason
```

---

## Index Scan

Navigates the B-tree index to find matching entries, then fetches each row from the heap.

```sql
CREATE INDEX idx_dept ON employees (department);

EXPLAIN SELECT * FROM employees WHERE department = 'Engineering';
-- Index Scan using idx_dept on employees  (cost=0.28..5.50 rows=143 width=120)
--   Index Cond: ((department)::text = 'Engineering'::text)

-- Index Scan is efficient when few rows match (high selectivity)
-- For many rows: random heap access for each row can be slower than seq scan
```

---

## Index-Only Scan

When the index contains all columns needed, the heap is never accessed.

```sql
CREATE INDEX idx_dept_salary ON employees (department, salary);

EXPLAIN SELECT department, salary FROM employees WHERE department = 'Engineering';
-- Index Only Scan using idx_dept_salary on employees
-- All needed columns (department, salary) are in the index — no heap access!

-- Requires: "visibility map" to be up to date (run VACUUM to maintain it)
```

---

## Hash Join

One side (smaller) is loaded into a **hash table**. The other side (larger) is probed against it.

```sql
EXPLAIN ANALYZE
SELECT e.name, d.dept_name
FROM employees e
JOIN departments d ON e.department_id = d.dept_id;

-- Hash Join  (cost=1.09..25.43 rows=500 width=50)
--   Hash Cond: (e.department_id = d.dept_id)
--   ->  Seq Scan on employees e   (build side: larger)
--   ->  Hash                      (probe side)
--       ->  Seq Scan on departments d  (inner: small table → hashed)

-- Best when: no index on join key, no pre-sorted data
-- Memory sensitive: if hash table doesn't fit in work_mem → spills to disk
```

---

## Nested Loop Join

For each row in the outer (driving) table, scan the inner table.

```sql
-- Nested Loop  (cost=0.28..150.00 rows=500 width=50)
--   ->  Seq Scan on employees e      (outer: all rows)
--   ->  Index Scan on departments d  (inner: indexed lookup per outer row)

-- Best when:
-- - Outer table is small
-- - Inner table has an index on the join key
-- - Highly selective join (few matching rows)

-- Worst case: O(n × m) without index on inner table
```

---

## Merge Join

Both sides are sorted on the join key, then merged like two sorted lists.

```sql
-- Merge Join  (cost=50.00..100.00 rows=500 width=50)
--   Merge Cond: (e.department_id = d.dept_id)
--   ->  Sort on employees (sort on department_id)
--   ->  Sort on departments (sort on dept_id)

-- OR if data is already sorted (index scan):
-- Merge Join with pre-sorted inputs (very efficient)

-- Best when:
-- Both sides are large and pre-sorted
-- Already sorted by the join key (clustered index)
```

---

## Cost Estimates

```sql
-- EXPLAIN cost components:
-- cost=startup_cost..total_cost
-- startup_cost: cost before first row is returned (sorting, hashing)
-- total_cost: cost to return ALL rows

-- Cost units are NOT milliseconds — they're relative:
-- seq_page_cost = 1.0 (default)
-- random_page_cost = 4.0 (default — random I/O is 4x more expensive)
-- cpu_tuple_cost = 0.01

-- Tune for SSD:
SET random_page_cost = 1.1;  -- SSD: random I/O almost as fast as sequential

-- Plans with lower total_cost are preferred by the optimizer
```

---

## Predicate Pushdown

Move WHERE filters as close to the data source as possible to reduce rows early.

```sql
-- Without pushdown (bad): join all rows, then filter
SELECT e.name FROM employees e
JOIN orders o ON e.employee_id = o.sales_rep_id
WHERE o.amount > 10000;

-- Good plan: filter orders BEFORE the join
-- Optimizer should push "amount > 10000" down to the orders scan
-- Result: fewer rows in the join → faster

-- In distributed engines (Spark, BigQuery):
-- Pushdown to columnar files: only read relevant row groups/columns
-- "Predicate pushdown to Parquet" = massive I/O reduction

-- Force check with EXPLAIN:
EXPLAIN SELECT e.name FROM employees e
JOIN orders o ON e.employee_id = o.sales_rep_id
WHERE o.amount > 10000;
-- Look for the filter applied at the Orders scan level, not after the join
```

---

## Projection Pushdown

Only read columns you actually need.

```sql
-- Bad: reads all columns, discards most
SELECT name FROM employees;  -- but SELECT * is in the scan plan

-- In columnar stores (BigQuery, Snowflake, Redshift, Parquet):
-- SELECT only the columns you reference → reads only those column files
-- Huge I/O saving on wide tables (100+ columns)

-- Anti-pattern: SELECT * in a pipeline
-- Reads 100 columns, uses 3 → wastes 97x I/O in columnar stores

-- In EXPLAIN: width= shows bytes per row
-- Narrow width → projection working correctly
```

---

## Partition Pruning

When partitioned tables are filtered on the partition key, irrelevant partitions are skipped.

```sql
-- Partitioned table:
CREATE TABLE orders (order_id INT, order_date DATE, amount DECIMAL)
PARTITION BY RANGE (order_date);

CREATE TABLE orders_2024_q1 PARTITION OF orders
FOR VALUES FROM ('2024-01-01') TO ('2024-04-01');

CREATE TABLE orders_2024_q2 PARTITION OF orders
FOR VALUES FROM ('2024-04-01') TO ('2024-07-01');

-- With partition pruning (good):
EXPLAIN SELECT * FROM orders WHERE order_date >= '2024-04-01' AND order_date < '2024-07-01';
-- Plans shows only orders_2024_q2 is scanned

-- Without partition pruning (bad — don't do this):
EXPLAIN SELECT * FROM orders WHERE YEAR(order_date) = 2024;
-- Function on column prevents static pruning → all partitions scanned!

-- Always filter on the raw partition column, not a function of it
```

---

## CTE Materialization

```sql
-- PostgreSQL pre-v12: CTEs always materialized (optimization fence)
-- The planner cannot push predicates through the CTE boundary

WITH active_emps AS (
    SELECT * FROM employees WHERE status = 'active'
)
SELECT * FROM active_emps WHERE department = 'Engineering';

-- Pre-v12: employees scanned with WHERE status='active',
--          result materialized, THEN filtered by department
-- This prevents the optimizer from choosing an index on (status, department)

-- PostgreSQL 12+: CTEs inlined by default (same as subquery)
-- Force materialization when you WANT the fence:
WITH active_emps AS MATERIALIZED (
    SELECT * FROM employees WHERE status = 'active'
)
SELECT * FROM active_emps WHERE department = 'Engineering';

-- Snowflake / BigQuery: CTEs are inlined, no materialization fence
```

---

## Common Anti-Patterns to Avoid

```sql
-- 1. SELECT * (prevents projection pushdown, reads unnecessary columns)
--    Fix: list only needed columns
SELECT name, salary FROM employees;  -- not SELECT *

-- 2. Function on indexed column in WHERE (disables index use)
--    Bad:
WHERE UPPER(email) = 'ALICE@EXAMPLE.COM'
WHERE YEAR(order_date) = 2024
--    Fix: use functional index OR restructure condition
WHERE email = LOWER('ALICE@EXAMPLE.COM')          -- index on email works
WHERE order_date >= '2024-01-01' AND order_date < '2025-01-01'  -- range scan

-- 3. Implicit type cast disables index
--    Bad (if order_id is INT but you pass a STRING):
WHERE order_id = '12345'  -- implicit cast on column → no index
--    Fix: match types explicitly
WHERE order_id = 12345

-- 4. OR prevents index use (sometimes)
--    Bad:
WHERE status = 'active' OR region = 'East'
--    Fix: use UNION ALL + two separate indexed queries

-- 5. LIKE with leading wildcard:
WHERE name LIKE '%Smith'  -- full table scan (no B-tree usage)
-- Fix: use full-text search, or REVERSE() trick for suffix search

-- 6. Correlated subquery running per row:
WHERE salary > (SELECT AVG(salary) FROM employees WHERE department = e.department)
-- Fix: pre-aggregate in CTE, then join

-- 7. NOT IN with possible NULLs returns no rows:
WHERE id NOT IN (SELECT customer_id FROM orders)  -- if any NULL in subquery → returns 0
-- Fix: NOT EXISTS
```

---

## ANALYZE / VACUUM

```sql
-- ANALYZE: updates statistics used by the query planner
ANALYZE employees;       -- single table
ANALYZE;                 -- all tables in current database

-- VACUUM: removes dead tuples from pages
VACUUM employees;        -- basic vacuum (doesn't reclaim disk to OS)
VACUUM FULL employees;   -- rewrites table (reclaims disk, requires ACCESS EXCLUSIVE lock)
VACUUM ANALYZE employees; -- vacuum + update stats in one pass

-- Autovacuum: PostgreSQL runs this automatically in the background
-- Check if autovacuum is running:
SELECT schemaname, tablename, last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY last_autovacuum;

-- After bulk load, always ANALYZE:
COPY orders FROM '/tmp/orders.csv' CSV;
ANALYZE orders;  -- refresh stats before running queries
```

---

## Distributed Query Execution

In distributed engines (BigQuery, Snowflake, Redshift, Spark):

```sql
-- Query is split across many worker nodes
-- Each node processes a subset of data
-- Results are aggregated by a coordinator

-- Stages:
-- 1. Scan: each worker reads its assigned data partition
-- 2. Shuffle: redistribute data across workers (by GROUP BY key or JOIN key)
-- 3. Aggregate: each worker aggregates its shuffled partition
-- 4. Final merge: coordinator merges worker results

-- Shuffle is the most expensive step (network I/O)
-- Minimize shuffles:
-- 1. Pre-partition tables on common join/group keys
-- 2. Broadcast small tables (avoid shuffle for small side of join)
-- 3. Use partition-aware queries (partition pruning)
```

---

## Shuffle Operations

```sql
-- Shuffle = redistribution of rows across nodes (network transfer)
-- Triggered by:
-- - JOIN on non-distribution key
-- - GROUP BY on non-distribution key
-- - ORDER BY (for final sort)
-- - DISTINCT

-- Spark EXPLAIN shows shuffle as "Exchange":
-- Exchange hashpartitioning(customer_id, 200)   ← 200 is spark.sql.shuffle.partitions

-- BigQuery: shows "Repartition" steps
-- Snowflake: shows "Distribution" in query profile

-- Minimize shuffles:
-- 1. Sort data by common join keys before loading (Redshift sort keys)
-- 2. Use co-located data (Redshift distkey = join key)
-- 3. Broadcast join small tables (no shuffle needed)
```

---

## Memory Spill

When intermediate results (sort buffers, hash tables) exceed available memory, the engine **spills to disk** — dramatically slower.

```sql
-- PostgreSQL: work_mem controls per-operation memory
SHOW work_mem;           -- default 4MB — too small for large sorts
SET work_mem = '256MB';  -- increase for current session

-- Detect spills in EXPLAIN ANALYZE:
-- Batches: 1 → fits in memory
-- Batches: 4 → spilled to disk 4 times!
-- Sort Method: quicksort   → in memory
-- Sort Method: external merge → spilled to disk

-- Spark: spill shows as "Spill (Memory)" and "Spill (Disk)" in Spark UI

-- Solutions:
-- 1. Increase work_mem (PostgreSQL) / spark.executor.memory (Spark)
-- 2. Pre-aggregate before joining (reduce data volume)
-- 3. Use partition pruning to reduce data scanned
-- 4. LIMIT early in subqueries
```

---

## Adaptive Query Execution (AQE)

Modern engines adapt the query plan at runtime based on actual data statistics.

```sql
-- Spark AQE (enabled by default in Spark 3.0+):
-- 1. Dynamic coalescing: merges small shuffle partitions → fewer tasks
-- 2. Dynamic broadcast join: if shuffled data is small, switch to broadcast
-- 3. Skew join optimization: splits large skewed partitions

-- BigQuery: uses dynamic query planning (query plan evolves during execution)

-- Snowflake: query optimizer uses actual statistics at compile time
-- (not AQE, but similar benefit via accurate statistics)

-- Benefit: fewer manual hints needed, better handling of data skew
```

---

## Vectorized Execution

Instead of processing one row at a time, process batches of values in a tight CPU loop using SIMD instructions.

```sql
-- Traditional row-at-a-time: fetch row → evaluate expression → move to next
-- Vectorized: load 1000 values into CPU vector register → evaluate all at once

-- Engines using vectorized execution:
-- DuckDB (built for analytics, very fast single-node queries)
-- Apache Arrow / Velox (Meta's execution engine)
-- BigQuery (uses columnar + vectorized internally)
-- Snowflake (columnar storage + vectorized execution)
-- PostgreSQL: JIT compilation (enabled for complex queries)

-- You can't control vectorization in SQL — it's engine internals
-- But writing set-based SQL (vs row-by-row cursors/loops) enables vectorization
```

---

## Key Interview Questions

**Q: What information does EXPLAIN ANALYZE show that EXPLAIN alone does not?**
A: EXPLAIN ANALYZE actually executes the query and shows actual row counts, actual timing, and actual loops alongside the estimates. This reveals when optimizer estimates are wrong (e.g., estimated 10 rows, actual 1M rows → stale statistics). EXPLAIN alone only shows the plan, not the actual execution.

**Q: Why does putting a function on a column in WHERE disable index use?**
A: The index is built on the raw column values. If you write `WHERE YEAR(created_at) = 2024`, the DB must evaluate YEAR() for every row before it can use the index — which requires a full scan. Fix: use a range condition on the raw column (`created_at >= '2024-01-01' AND created_at < '2025-01-01'`) or create a functional index.

**Q: What is a shuffle in distributed SQL and why is it expensive?**
A: A shuffle redistributes rows across compute nodes based on a key (for GROUP BY or JOIN). It involves serialization, network transfer, and deserialization — all slow operations. Minimizing shuffles (via broadcast joins, co-partitioning, partition pruning) is the primary lever for optimizing distributed queries.

**Q: How do you identify if a query has a wrong estimate in EXPLAIN ANALYZE?**
A: Compare `rows=estimated` vs `(actual time=... rows=actual)`. If estimated = 10 but actual = 1,000,000, the optimizer has poor statistics — run ANALYZE on the table. A large gap causes bad plan choices (e.g., nested loop instead of hash join).

**Q: What is Adaptive Query Execution (AQE) in Spark?**
A: AQE re-optimizes the query plan at runtime using actual statistics from completed shuffle stages. It automatically coalesces small shuffle partitions (reducing overhead), converts sort-merge joins to broadcast joins when the runtime size is small, and handles skewed partitions by splitting them.

**Q: When is a sequential scan better than an index scan?**
A: When many rows match the predicate (low selectivity). Each index hit requires a random heap page access — for large result sets, sequential heap scan is faster because it reads pages sequentially. The optimizer calculates the crossover point based on statistics. Tables with <1000 rows often prefer sequential scans regardless.
