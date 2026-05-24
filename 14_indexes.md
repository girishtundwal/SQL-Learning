# 14 — Indexes

An index is a separate data structure that allows the database to find rows quickly without scanning the entire table.

---

## What is an Index?

Without an index, the database does a **sequential scan** — reads every row to find matches. With an index, it navigates a sorted structure to jump directly to the relevant rows.

```
Table: employees (1 million rows)
Query: SELECT * FROM employees WHERE email = 'alice@example.com';

Without index: scan all 1M rows → O(n)
With index on email: navigate B-tree → O(log n) → ~20 comparisons
```

Tradeoffs:
- Indexes **speed up reads** (SELECT, WHERE, JOIN)
- Indexes **slow down writes** (INSERT, UPDATE, DELETE must also update the index)
- Indexes **use disk space**

---

## B-tree Index

The **default and most common** index type in all databases. Balanced tree structure where all leaf nodes are at the same depth.

```sql
-- Create a B-tree index (default):
CREATE INDEX idx_employees_email ON employees (email);

-- Explicit B-tree:
CREATE INDEX idx_employees_email ON employees USING BTREE (email);

-- How it works:
--
--          [M]
--         /   \
--       [F]   [T]
--      /  \   /  \
--    [A-E][G-L][N-S][U-Z]
--     |    |    |    |
--   leaf  leaf leaf leaf → heap page pointers

-- Supports: =, <, >, <=, >=, BETWEEN, LIKE 'prefix%'
-- Does NOT support: LIKE '%suffix', functions on column (without functional index)
```

---

## Bitmap Index

Used in **OLAP/data warehouse** systems for low-cardinality columns (columns with few distinct values).

```sql
-- Oracle / Redshift use bitmap indexes natively
-- PostgreSQL: uses Bitmap Heap Scan internally (different mechanism)

-- Concept: for each distinct value, store a bit array (one bit per row)
-- Column: status (active, inactive, on_leave) = 3 distinct values
--
-- active:   [1,0,1,0,0,1] ← bit per row
-- inactive: [0,1,0,1,0,0]
-- on_leave: [0,0,0,0,1,0]
--
-- Query: WHERE status = 'active' AND region = 'East'
-- → AND the two bit arrays → fast boolean operation

-- Good for: low-cardinality columns (gender, status, boolean flags)
-- Bad for: high-cardinality columns (ID, email) — too many bitmaps
-- Bad for: high-write workloads — bitmap locking is expensive in OLTP
```

---

## Composite Index

Index on **multiple columns**. Column order matters greatly.

```sql
-- Composite index on (department, salary):
CREATE INDEX idx_dept_salary ON employees (department, salary);

-- This index helps queries that filter on:
-- 1. department alone:         WHERE department = 'Engineering'  ✓
-- 2. department + salary:      WHERE department = 'Engineering' AND salary > 80000  ✓
-- 3. BUT NOT salary alone:     WHERE salary > 80000  ✗ (index not used efficiently)

-- Leading column rule: the index is only useful if the leftmost column(s) are in the WHERE clause
-- Think of it like a phone book: sorted by Last Name, then First Name
-- You can look up all Smiths, or Smith/Alice, but not all Alices
```

```sql
-- Design principle: most selective → least selective (if equality + range):
CREATE INDEX idx_search ON orders (status, customer_id, order_date);
-- For query: WHERE status = 'completed' AND customer_id = 5 AND order_date > '2024-01-01'
-- All three columns used; status and customer_id are equality, order_date is range (goes last)
```

---

## Covering Index

An index that contains **all columns** referenced in a query — the query can be answered from the index alone without touching the table (heap).

```sql
-- Query:
SELECT customer_id, order_date, amount FROM orders WHERE status = 'completed';

-- Covering index (includes all needed columns):
CREATE INDEX idx_orders_covering ON orders (status, customer_id, order_date, amount);
-- Now the DB can satisfy the entire query from the index — no heap access needed
-- Called an "index-only scan" in PostgreSQL's EXPLAIN output

-- INCLUDE clause (PostgreSQL 11+, SQL Server): add non-key columns for covering without affecting sort
CREATE INDEX idx_orders_status ON orders (status) INCLUDE (customer_id, order_date, amount);
-- status is searchable key; other columns are just stored payload (not sorted)
```

---

## Partial Index

An index with a `WHERE` clause — only indexes rows that match the condition.

```sql
-- Index only active employees (smaller index, faster queries):
CREATE INDEX idx_active_employees ON employees (department, salary)
WHERE status = 'active';

-- This index is used only when the query includes: WHERE status = 'active'
-- Much smaller than a full index if most employees are inactive

-- Practical: index only non-null values
CREATE INDEX idx_bonus ON employees (bonus) WHERE bonus IS NOT NULL;

-- Index only recent orders:
CREATE INDEX idx_recent_orders ON orders (customer_id, order_date)
WHERE order_date >= '2024-01-01';
```

---

## Unique Index

Enforces uniqueness and speeds up equality lookups.

```sql
-- Automatically created by PRIMARY KEY and UNIQUE constraints:
CREATE UNIQUE INDEX idx_email ON employees (email);

-- Equivalent to:
ALTER TABLE employees ADD CONSTRAINT uq_email UNIQUE (email);

-- Partial unique index (conditional uniqueness):
-- A user can only have one active subscription, but many inactive ones:
CREATE UNIQUE INDEX idx_one_active_per_user ON subscriptions (user_id)
WHERE status = 'active';
```

---

## Clustered vs Non-Clustered Index

```sql
-- CLUSTERED index: determines the PHYSICAL order of rows in the table
-- Only ONE clustered index per table (because you can only physically sort one way)

-- SQL Server:
-- PRIMARY KEY → clustered by default
-- Rows are stored in the B-tree leaf pages in PK order
-- Very fast for range scans on the PK

-- PostgreSQL: "heap" tables are ALWAYS unordered (no clustered index in the traditional sense)
-- CLUSTER command physically reorders table by index (one-time operation):
CLUSTER employees USING idx_employees_department;
-- After CLUSTER: rows physically in department order (but drifts as new rows are added)

-- NON-CLUSTERED index: separate structure with pointers to heap rows
-- All indexes in PostgreSQL are non-clustered (they point to heap)

-- Columnar stores (Snowflake, BigQuery, Redshift):
-- Data stored by column, not by row — traditional clustered index concept doesn't apply
-- Snowflake uses CLUSTER KEYS to encourage micro-partition layout
```

---

## Function-Based Index

Index on the result of a function applied to a column.

```sql
-- Problem: query uses LOWER(email), but index is on email (case-sensitive)
SELECT * FROM employees WHERE LOWER(email) = 'alice@example.com';
-- This does NOT use the index on email — function prevents index use

-- Solution: create functional index
CREATE INDEX idx_lower_email ON employees (LOWER(email));
-- Now the query CAN use this index

-- Other examples:
CREATE INDEX idx_year_hire ON employees (EXTRACT(YEAR FROM hire_date));
CREATE INDEX idx_upper_name ON employees (UPPER(last_name));

-- PostgreSQL, MySQL 8.0+, SQL Server (as computed column): supported
-- Oracle: expression indexes
```

---

## BRIN Index (PostgreSQL)

**Block Range Index** — stores min/max values for each block range. Tiny index, but only useful for naturally ordered data.

```sql
-- BRIN is effective when physical data order correlates with the indexed column
-- (e.g., a log table where rows are inserted in timestamp order)

CREATE INDEX idx_brin_created ON events USING BRIN (created_at);
-- Each "block range" (e.g., 128 blocks) stores min and max created_at
-- A query for created_at > '2024-06-01' skips all blocks with max < '2024-06-01'

-- Size comparison:
-- B-tree on 1M rows: ~22 MB
-- BRIN on 1M rows:    ~50 KB   ← 400x smaller!

-- Good for: time-series data, append-only logs, IoT data
-- Bad for: randomly inserted data (no correlation between insert order and column value)
```

---

## Bloom Filters

Probabilistic data structure — answers "is this element in the set?" with possible false positives, never false negatives.

```sql
-- PostgreSQL bloom index (requires extension):
CREATE EXTENSION bloom;
CREATE INDEX idx_bloom ON employees USING BLOOM (status, region, department);
-- Good for: multi-column equality searches where individual columns have low cardinality
-- Space-efficient but approximate (may return false positives → re-checked against table)

-- Bloom filters in data warehouses:
-- Parquet/ORC files store bloom filters per column per row group
-- BigQuery / Snowflake use bloom filters for partition/column pruning during scans
-- Reduces I/O by skipping row groups that definitely don't contain the searched value
```

---

## Index Selectivity

**Selectivity** = fraction of rows returned by a predicate. High selectivity = few rows returned = good candidate for index.

```sql
-- Selectivity = COUNT(DISTINCT col) / COUNT(*) — closer to 1.0 is more selective

SELECT
    'email' AS column_name,
    COUNT(DISTINCT email) AS distinct_values,
    COUNT(*) AS total_rows,
    COUNT(DISTINCT email)::DECIMAL / COUNT(*) AS selectivity
FROM employees;
-- email selectivity ≈ 1.0 → excellent index candidate

SELECT
    'status' AS column_name,
    COUNT(DISTINCT status) AS distinct_values,
    COUNT(*) AS total_rows,
    COUNT(DISTINCT status)::DECIMAL / COUNT(*) AS selectivity
FROM employees;
-- status selectivity ≈ 0.0001 (3 values / 1M rows) → poor standalone index
-- But may be useful in composite index or bitmap index
```

---

## Index Bloat

Over time, indexes accumulate **dead tuples** (from deleted/updated rows). This wastes space and slows down scans.

```sql
-- PostgreSQL: check index bloat
SELECT
    schemaname,
    tablename,
    indexname,
    pg_size_pretty(pg_relation_size(indexrelid)) AS index_size
FROM pg_stat_user_indexes
ORDER BY pg_relation_size(indexrelid) DESC;

-- Fix: VACUUM removes dead tuples
VACUUM employees;

-- REINDEX: rebuild the index from scratch (removes bloat, locks table)
REINDEX INDEX idx_employees_email;

-- REINDEX CONCURRENTLY (PostgreSQL 12+): rebuild without locking
REINDEX INDEX CONCURRENTLY idx_employees_email;
```

---

## When NOT to Use Indexes

```sql
-- 1. Small tables (< ~1000 rows): seq scan is faster than index lookup overhead
-- 2. Columns with very low selectivity (booleans, flags): most rows qualify → seq scan preferred
-- 3. Frequently updated columns: every UPDATE must also update all indexes on that column
-- 4. Columns not used in WHERE/JOIN/ORDER BY
-- 5. Temporary staging tables used for ETL (index overhead slows bulk loads)

-- Rule of thumb: add indexes for:
-- - Primary key (automatic)
-- - Foreign key columns (helps JOIN performance + FK validation)
-- - Columns frequently in WHERE conditions with high selectivity
-- - Columns frequently in ORDER BY or GROUP BY
-- - Composite indexes matching your most common query patterns
```

---

## Key Interview Questions

**Q: What is a covering index and why is it valuable?**
A: A covering index contains all columns needed to answer a query — the database can read entirely from the index without accessing the table heap. This eliminates expensive random I/O to the heap and results in "index-only scans" (visible in EXPLAIN). Use `INCLUDE` clause (PostgreSQL 11+) to add payload columns without affecting the sort key.

**Q: Why does column order matter in a composite index?**
A: The index is sorted by columns left to right. A composite index (a, b, c) can be used for queries filtering on (a), (a, b), or (a, b, c), but NOT just (b) or (c). Place the most commonly filtered column first, then range-query columns last.

**Q: What is the difference between clustered and non-clustered indexes in SQL Server?**
A: A clustered index defines the physical storage order of the table — rows are stored in the leaf pages of the clustered B-tree. Only one per table. Non-clustered indexes are separate structures with pointers to the clustered key or heap row. PostgreSQL doesn't have persistent clustered indexes — all its indexes point to heap rows.

**Q: What is a partial index and when should you use one?**
A: A partial index has a WHERE clause — it only indexes rows matching the condition. Use when most queries filter on a common condition (e.g., `WHERE status = 'active'`). The index is smaller, faster to update, and more effective than a full index when only a subset of rows are queried.

**Q: How does index selectivity affect index usefulness?**
A: High selectivity (many distinct values, few matching rows) = index is valuable. Low selectivity (few distinct values, many matching rows) = index may be skipped in favor of a sequential scan. The optimizer calculates expected row counts and picks the cheapest plan.

**Q: What is index bloat and how do you fix it?**
A: Dead tuples from deleted/updated rows remain in the index pages until vacuumed. Bloat wastes space and degrades performance. Fix with VACUUM (removes dead tuples) or REINDEX (rebuilds completely). Use REINDEX CONCURRENTLY in PostgreSQL to avoid table locks.
