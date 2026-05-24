# 02 — Aggregations & Grouping

---

## Sample Data Setup

```sql
CREATE TABLE orders (
    order_id    INT,
    customer_id INT,
    product     VARCHAR(50),
    category    VARCHAR(50),
    region      VARCHAR(50),
    amount      DECIMAL(10,2),
    status      VARCHAR(20),
    order_date  DATE
);

INSERT INTO orders VALUES
(1,  101, 'Laptop',   'Electronics', 'North', 1200.00, 'completed', '2024-01-05'),
(2,  102, 'Phone',    'Electronics', 'South', 800.00,  'completed', '2024-01-12'),
(3,  101, 'Desk',     'Furniture',   'North', 450.00,  'returned',  '2024-02-01'),
(4,  103, 'Chair',    'Furniture',   'East',  250.00,  'completed', '2024-02-14'),
(5,  104, 'Tablet',   'Electronics', 'West',  600.00,  'pending',   '2024-03-01'),
(6,  102, 'Monitor',  'Electronics', 'South', 350.00,  'completed', '2024-03-08'),
(7,  103, 'Keyboard', 'Electronics', 'East',  NULL,    'completed', '2024-03-15'),
(8,  105, 'Lamp',     'Furniture',   'North', 120.00,  'completed', '2024-04-01'),
(9,  101, 'Headphones','Electronics','North', 200.00,  'completed', '2024-04-10'),
(10, 105, 'Webcam',   'Electronics', 'North', 180.00,  'returned',  '2024-04-20');
```

---

## COUNT(*) vs COUNT(column)

```sql
-- COUNT(*): counts ALL rows including those with NULLs
SELECT COUNT(*) FROM orders;  -- 10

-- COUNT(column): counts rows where column is NOT NULL
SELECT COUNT(amount) FROM orders;  -- 9 (order 7 has NULL amount)

-- Difference reveals how many NULLs exist:
SELECT
    COUNT(*)      AS total_rows,
    COUNT(amount) AS non_null_amounts,
    COUNT(*) - COUNT(amount) AS null_count
FROM orders;
```

---

## COUNT(DISTINCT column)

```sql
-- Count unique values (NULLs excluded)
SELECT COUNT(DISTINCT customer_id) AS unique_customers FROM orders;  -- 5
SELECT COUNT(DISTINCT category)    AS unique_categories FROM orders; -- 2

-- COUNT DISTINCT is expensive — it must deduplicate
-- For approximate counts at scale, use HLL functions
```

---

## SUM, AVG, MIN, MAX

```sql
SELECT
    SUM(amount)  AS total_revenue,   -- 4150.00 (NULL skipped)
    AVG(amount)  AS avg_order_value, -- 461.11  (9 non-null values)
    MIN(amount)  AS min_order,       -- 120.00
    MAX(amount)  AS max_order        -- 1200.00
FROM orders;

-- Note: NULL values are IGNORED by all aggregate functions
-- AVG(amount) = SUM(amount) / COUNT(amount), NOT COUNT(*)
```

---

## GROUP BY Single Column

```sql
-- Aggregate per category
SELECT
    category,
    COUNT(*)       AS order_count,
    SUM(amount)    AS total_revenue,
    AVG(amount)    AS avg_order_value
FROM orders
GROUP BY category;

-- Result:
-- Electronics | 7 | 3330.00 | 555.00
-- Furniture   | 3 | 820.00  | 273.33
```

---

## GROUP BY Multiple Columns

```sql
-- Every unique combination gets its own group
SELECT
    category,
    region,
    COUNT(*)    AS order_count,
    SUM(amount) AS revenue
FROM orders
GROUP BY category, region
ORDER BY category, region;

-- Result:
-- Electronics | East  | 1 | NULL (null amount aggregates to null)
-- Electronics | North | 3 | 1580.00
-- Electronics | South | 2 | 1150.00
-- ...
```

---

## HAVING Clause

```sql
-- Filter GROUPS (after aggregation)
-- Cannot use aggregate functions in WHERE

SELECT
    category,
    SUM(amount) AS total_revenue
FROM orders
GROUP BY category
HAVING SUM(amount) > 1000;  -- filter groups where revenue > 1000

-- Using alias in HAVING (some DBs support this, some don't)
-- Safer to repeat the expression:
HAVING SUM(amount) > 1000
```

---

## WHERE vs HAVING

```sql
-- WHERE filters individual ROWS before grouping
-- HAVING filters GROUPS after grouping

-- Find revenue per category, but only for 'completed' orders,
-- and only show categories with > 3 completed orders:

SELECT
    category,
    COUNT(*) AS completed_count,
    SUM(amount) AS revenue
FROM orders
WHERE status = 'completed'      -- row filter: only completed orders go in
GROUP BY category
HAVING COUNT(*) > 3;            -- group filter: only groups with > 3 orders shown

-- Rule: Filter rows with WHERE (faster — reduces data before aggregation)
--       Filter groups with HAVING
```

---

## Conditional Aggregation

Aggregate only rows that meet a condition, all in a single query.

```sql
SELECT
    category,
    COUNT(*) AS total_orders,
    COUNT(CASE WHEN status = 'completed' THEN 1 END) AS completed,
    COUNT(CASE WHEN status = 'returned'  THEN 1 END) AS returned,
    COUNT(CASE WHEN status = 'pending'   THEN 1 END) AS pending,
    SUM(CASE WHEN status = 'completed' THEN amount ELSE 0 END) AS completed_revenue
FROM orders
GROUP BY category;
```

---

## COUNT(CASE WHEN … END)

```sql
-- Count rows meeting a condition
SELECT
    region,
    COUNT(CASE WHEN amount > 500  THEN 1 END) AS high_value_orders,
    COUNT(CASE WHEN amount <= 500 THEN 1 END) AS low_value_orders
FROM orders
GROUP BY region;

-- Equivalent using SUM + boolean cast (PostgreSQL):
SELECT
    region,
    SUM((amount > 500)::INT) AS high_value_orders
FROM orders
GROUP BY region;
```

---

## FILTER Clause (PostgreSQL, BigQuery, DuckDB)

More readable alternative to conditional aggregation:

```sql
-- PostgreSQL / BigQuery / DuckDB
SELECT
    category,
    COUNT(*) AS total,
    COUNT(*) FILTER (WHERE status = 'completed') AS completed_count,
    SUM(amount) FILTER (WHERE status = 'completed') AS completed_revenue,
    AVG(amount) FILTER (WHERE region = 'North') AS north_avg
FROM orders
GROUP BY category;

-- Equivalent to CASE WHEN but cleaner syntax
-- NOT available in MySQL, SQL Server, Snowflake — use CASE WHEN there
```

---

## GROUPING SETS

Run multiple GROUP BY combinations in a single query:

```sql
-- Without GROUPING SETS, you'd need 3 queries + UNION ALL
SELECT category, region, SUM(amount) AS revenue
FROM orders
GROUP BY GROUPING SETS (
    (category, region),  -- subtotal by category + region
    (category),          -- subtotal by category only
    (region),            -- subtotal by region only
    ()                   -- grand total (no grouping)
);

-- GROUPING() function: returns 1 if column was grouped-away (null = subtotal)
SELECT
    COALESCE(category, 'ALL') AS category,
    COALESCE(region,   'ALL') AS region,
    SUM(amount) AS revenue,
    GROUPING(category) AS is_category_subtotal,
    GROUPING(region)   AS is_region_subtotal
FROM orders
GROUP BY GROUPING SETS ((category, region), (category), (region), ());
```

---

## ROLLUP

Generates hierarchical subtotals (most common for date hierarchies):

```sql
-- ROLLUP(category, region) produces:
-- (category, region) → category subtotals → grand total
SELECT
    COALESCE(category, 'TOTAL') AS category,
    COALESCE(region, 'SUBTOTAL') AS region,
    SUM(amount) AS revenue
FROM orders
GROUP BY ROLLUP(category, region)
ORDER BY category, region;

-- Equivalent GROUPING SETS:
-- GROUP BY GROUPING SETS ((category, region), (category), ())
```

---

## CUBE

Generates ALL possible grouping combinations:

```sql
-- CUBE(category, region) produces ALL combinations:
-- (category, region), (category), (region), ()
SELECT
    category,
    region,
    SUM(amount) AS revenue
FROM orders
GROUP BY CUBE(category, region);

-- For n columns, CUBE produces 2^n grouping sets
-- ROLLUP produces n+1 grouping sets (hierarchical)
```

---

## Approximate Aggregations

For very large datasets where exact counts are too slow:

```sql
-- BigQuery: HyperLogLog++ approximation (very fast, ~1% error)
SELECT APPROX_COUNT_DISTINCT(customer_id) FROM orders;

-- Snowflake: HyperLogLog
SELECT HLL(customer_id) FROM orders;
SELECT APPROX_COUNT_DISTINCT(customer_id) FROM orders;

-- PostgreSQL: requires extension
-- SELECT COUNT(DISTINCT customer_id) FROM orders;  -- exact but slow
-- Use pg_proctoring or timescaledb for HLL

-- Approximate percentiles:
-- BigQuery
SELECT APPROX_QUANTILES(amount, 100)[OFFSET(50)] AS median FROM orders;

-- Snowflake
SELECT APPROX_PERCENTILE(amount, 0.5) AS median FROM orders;
```

---

## Aggregation Skew Concepts

**Aggregation skew** = most data falls into one GROUP BY key, causing one executor to process much more data than others in distributed engines (Spark, BigQuery, etc.).

Example: if 80% of orders are in 'North' region, the 'North' reducer handles most of the data.

```sql
-- Detect skew: look at row counts per key
SELECT region, COUNT(*) AS cnt
FROM orders
GROUP BY region
ORDER BY cnt DESC;
-- If one key has 10x more rows than others, you have skew

-- Mitigation strategies:
-- 1. Use APPROX_COUNT_DISTINCT instead of COUNT(DISTINCT)
-- 2. Pre-aggregate in subquery / CTE
-- 3. In Spark: add a salt column, aggregate in two passes
--    First pass: GROUP BY region, CONCAT(region, FLOOR(RAND()*10))
--    Second pass: GROUP BY region (remove salt)
```

---

## Key Interview Questions

**Q: What is the difference between COUNT(*) and COUNT(column)?**
A: `COUNT(*)` counts all rows including those with NULLs. `COUNT(column)` counts only rows where the column is NOT NULL. The difference tells you how many NULLs exist in that column.

**Q: Why can't you use aggregate functions in WHERE?**
A: WHERE executes before GROUP BY in logical execution order. Aggregates need grouped rows to compute — they don't exist yet when WHERE runs. Use HAVING to filter on aggregate results.

**Q: What is conditional aggregation and when do you use it?**
A: Wrapping aggregate functions around CASE WHEN to aggregate only rows meeting a condition. Use it to pivot data or compute multiple metrics in a single pass: `COUNT(CASE WHEN status='completed' THEN 1 END)`.

**Q: What is GROUPING SETS / ROLLUP / CUBE?**
A: All three generate multiple GROUP BY aggregations in a single query. GROUPING SETS lets you specify exact combinations. ROLLUP generates hierarchical subtotals (n columns → n+1 groupings). CUBE generates all 2^n combinations. Much faster than separate queries + UNION ALL.

**Q: What is aggregation skew and how do you fix it?**
A: When most rows share the same GROUP BY key, one reducer in a distributed engine (Spark/BigQuery) handles most of the work. Fix it by pre-aggregating, using approximate functions (HLL), or salting the key for two-phase aggregation.

**Q: How does AVG handle NULLs?**
A: AVG ignores NULLs — it divides SUM by COUNT(non-null rows), not COUNT(*). `AVG(amount)` where some amounts are NULL gives the average of non-null values only.
