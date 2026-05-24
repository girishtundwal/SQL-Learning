# 06 — Window Functions

Window functions perform calculations across a set of rows **related to the current row**, without collapsing them into a single output row (unlike GROUP BY).

---

## Sample Data Setup

```sql
CREATE TABLE sales (
    sale_id    INT,
    rep_name   VARCHAR(50),
    region     VARCHAR(50),
    sale_date  DATE,
    amount     DECIMAL(10,2)
);

INSERT INTO sales VALUES
(1,  'Alice', 'East',  '2024-01-05', 5000),
(2,  'Bob',   'East',  '2024-01-10', 8000),
(3,  'Alice', 'East',  '2024-01-15', 3000),
(4,  'Carol', 'West',  '2024-01-20', 9000),
(5,  'Bob',   'East',  '2024-02-01', 6000),
(6,  'Carol', 'West',  '2024-02-05', 4000),
(7,  'Alice', 'East',  '2024-02-10', 7000),
(8,  'David', 'West',  '2024-02-15', 5500),
(9,  'Bob',   'East',  '2024-03-01', 9000),
(10, 'Carol', 'West',  '2024-03-10', 6500);
```

---

## OVER() Clause

The `OVER()` clause is what makes an aggregate or ranking function a **window function**. It defines the window of rows the function operates over.

```sql
-- Regular aggregate: collapses to 1 row
SELECT AVG(amount) FROM sales;  -- returns: 6300

-- Window function: computes avg per row, no collapsing
SELECT
    rep_name,
    amount,
    AVG(amount) OVER() AS overall_avg   -- OVER() = all rows
FROM sales;
-- Each row keeps its identity, plus the overall average alongside
```

---

## PARTITION BY

Divides rows into groups (partitions). The window function resets for each partition.

```sql
SELECT
    rep_name,
    region,
    amount,
    AVG(amount) OVER(PARTITION BY region) AS region_avg
FROM sales;

-- East rows get East's average; West rows get West's average
-- Like GROUP BY but without collapsing rows
```

---

## ORDER BY inside OVER()

Defines row order within the window. Enables running calculations (cumulative).

```sql
SELECT
    rep_name,
    sale_date,
    amount,
    SUM(amount) OVER(ORDER BY sale_date) AS running_total
FROM sales
ORDER BY sale_date;
-- Each row sees the sum of all rows up to and including itself
```

---

## ROW_NUMBER()

Assigns a **unique sequential integer** to each row within the partition. Ties get different numbers (arbitrary order for ties).

```sql
SELECT
    rep_name,
    region,
    amount,
    ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) AS rn
FROM sales;

-- Within East: Bob(9000)=1, Bob(8000)=2, Alice(7000)=3, Bob(6000)=4, Alice(5000)=5, Alice(3000)=6
-- Within West: Carol(9000)=1, Carol(6500)=2, David(5500)=3, Carol(4000)=4
```

**Classic use**: deduplicate — keep only the top record per group:

```sql
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER(PARTITION BY rep_name ORDER BY sale_date DESC) AS rn
    FROM sales
)
SELECT * FROM ranked WHERE rn = 1;  -- latest sale per rep
```

---

## RANK()

Assigns a rank with **gaps** for ties. Tied rows get the same rank; the next rank skips.

```sql
SELECT
    rep_name,
    amount,
    RANK() OVER(ORDER BY amount DESC) AS rnk
FROM sales;
-- 9000 → 1, 9000 → 1, 8000 → 3 (skips 2), 7000 → 4, ...
```

---

## DENSE_RANK()

Like RANK() but **no gaps**. Tied rows get the same rank; next rank is consecutive.

```sql
SELECT
    rep_name,
    amount,
    DENSE_RANK() OVER(ORDER BY amount DESC) AS dense_rnk
FROM sales;
-- 9000 → 1, 9000 → 1, 8000 → 2 (no gap!), 7000 → 3, ...
```

**Side-by-side comparison**:

```sql
SELECT
    rep_name,
    amount,
    ROW_NUMBER() OVER(ORDER BY amount DESC) AS row_num,  -- always unique
    RANK()       OVER(ORDER BY amount DESC) AS rnk,       -- gaps on ties
    DENSE_RANK() OVER(ORDER BY amount DESC) AS dense_rnk  -- no gaps
FROM sales ORDER BY amount DESC;

-- amount | row_num | rnk | dense_rnk
-- 9000   |  1      |  1  |  1
-- 9000   |  2      |  1  |  1
-- 8000   |  3      |  3  |  2   ← RANK skips 2, DENSE_RANK doesn't
-- 7000   |  4      |  4  |  3
-- 6500   |  5      |  5  |  4
```

---

## PERCENT_RANK()

Relative rank: `(rank - 1) / (total rows - 1)`. Returns 0 for the first row, 1 for the last.

```sql
SELECT
    rep_name,
    amount,
    PERCENT_RANK() OVER(ORDER BY amount) AS pct_rank
FROM sales ORDER BY amount;
-- Ranges from 0.0 to 1.0
```

---

## CUME_DIST()

Cumulative distribution: fraction of rows ≤ current row's value. Always between 0 and 1.

```sql
SELECT
    rep_name,
    amount,
    CUME_DIST() OVER(ORDER BY amount) AS cume_dist
FROM sales ORDER BY amount;
-- If this row's value is the 7th lowest out of 10, cume_dist = 0.7
```

---

## NTILE(n)

Divides rows into **n equal buckets**. Returns bucket number 1 to n.

```sql
SELECT
    rep_name,
    amount,
    NTILE(4) OVER(ORDER BY amount DESC) AS quartile   -- 1=top 25%
FROM sales;
-- Divides 10 rows into 4 groups: first 3 get bucket 1, next 3 bucket 2, etc.
-- Use for quartile/decile analysis
```

---

## LAG(col, offset, default)

Returns the value of `col` from the **previous** `offset` rows. Returns `default` if no prior row.

```sql
SELECT
    rep_name,
    sale_date,
    amount,
    LAG(amount, 1, 0) OVER(PARTITION BY rep_name ORDER BY sale_date) AS prev_sale,
    amount - LAG(amount, 1, 0) OVER(PARTITION BY rep_name ORDER BY sale_date) AS change
FROM sales
ORDER BY rep_name, sale_date;
-- For each rep, shows previous sale amount and the delta
```

---

## LEAD(col, offset, default)

Returns the value from the **next** `offset` rows. Opposite of LAG.

```sql
SELECT
    rep_name,
    sale_date,
    amount,
    LEAD(amount, 1) OVER(PARTITION BY rep_name ORDER BY sale_date) AS next_sale
FROM sales
ORDER BY rep_name, sale_date;
-- last row per rep has NULL for next_sale
```

---

## FIRST_VALUE() and LAST_VALUE()

Returns the first or last value in the window frame.

```sql
SELECT
    rep_name,
    sale_date,
    amount,
    FIRST_VALUE(amount) OVER(PARTITION BY rep_name ORDER BY sale_date) AS first_sale,
    -- LAST_VALUE needs explicit frame to work correctly:
    LAST_VALUE(amount)  OVER(
        PARTITION BY rep_name
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS last_sale
FROM sales;

-- WARNING: LAST_VALUE without the ROWS frame only sees up to the current row
-- (default frame is RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
-- Always specify frame explicitly for LAST_VALUE
```

---

## NTH_VALUE(col, n)

Returns the value of `col` from the nth row of the window frame.

```sql
SELECT
    region,
    rep_name,
    amount,
    NTH_VALUE(amount, 2) OVER(
        PARTITION BY region
        ORDER BY amount DESC
        ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING
    ) AS second_highest
FROM sales;
```

---

## SUM(), AVG(), COUNT(), MIN(), MAX() OVER()

All standard aggregates work as window functions:

```sql
SELECT
    rep_name,
    region,
    sale_date,
    amount,
    SUM(amount)   OVER(PARTITION BY region) AS region_total,
    AVG(amount)   OVER(PARTITION BY region) AS region_avg,
    COUNT(*)      OVER(PARTITION BY region) AS region_count,
    MIN(amount)   OVER(PARTITION BY region) AS region_min,
    MAX(amount)   OVER(PARTITION BY region) AS region_max
FROM sales;
```

---

## Running Totals

```sql
SELECT
    sale_date,
    rep_name,
    amount,
    SUM(amount) OVER(ORDER BY sale_date ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total
FROM sales
ORDER BY sale_date;

-- Partitioned running total (reset per region):
SELECT
    region,
    sale_date,
    amount,
    SUM(amount) OVER(
        PARTITION BY region
        ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW
    ) AS regional_running_total
FROM sales;
```

---

## Moving Averages

```sql
-- 3-row moving average (current + 2 preceding)
SELECT
    sale_date,
    amount,
    AVG(amount) OVER(
        ORDER BY sale_date
        ROWS BETWEEN 2 PRECEDING AND CURRENT ROW
    ) AS moving_avg_3
FROM sales
ORDER BY sale_date;

-- 7-day rolling average (by date range, not row count)
SELECT
    sale_date,
    amount,
    AVG(amount) OVER(
        ORDER BY sale_date
        RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW
    ) AS rolling_7day_avg
FROM sales;
```

---

## Frame Clauses — ROWS vs RANGE

The **frame clause** defines which rows the window function includes relative to the current row.

```sql
-- Full syntax:
function() OVER (
    PARTITION BY ...
    ORDER BY ...
    {ROWS | RANGE | GROUPS} BETWEEN frame_start AND frame_end
)
```

**ROWS**: physical row count (absolute offset from current row)
**RANGE**: logical value range (rows with values in a range relative to current row's value)

```sql
-- ROWS: previous 2 rows by position
SUM(amount) OVER(ORDER BY sale_date ROWS BETWEEN 2 PRECEDING AND CURRENT ROW)

-- RANGE: rows with same date or up to 6 days before (by value range)
SUM(amount) OVER(ORDER BY sale_date RANGE BETWEEN INTERVAL '6 days' PRECEDING AND CURRENT ROW)
```

---

## Frame Boundary Keywords

| Boundary | Meaning |
|---|---|
| `UNBOUNDED PRECEDING` | Start of partition |
| `n PRECEDING` | n rows/range units before current row |
| `CURRENT ROW` | Current row (or rows with same ORDER BY value for RANGE) |
| `n FOLLOWING` | n rows/range units after current row |
| `UNBOUNDED FOLLOWING` | End of partition |

```sql
-- Default frame when ORDER BY is specified:
-- RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW

-- Full partition (all rows):
SUM(amount) OVER(PARTITION BY region ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING)

-- Centered 5-row window:
AVG(amount) OVER(ORDER BY sale_date ROWS BETWEEN 2 PRECEDING AND 2 FOLLOWING)
```

---

## Window Functions vs GROUP BY

| Aspect | GROUP BY | Window Function |
|---|---|---|
| Collapses rows? | YES — one output per group | NO — all rows preserved |
| Access other rows? | No | Yes (LAG, LEAD, FIRST_VALUE) |
| Can rank within group? | No | Yes (RANK, ROW_NUMBER) |
| Running totals? | No | Yes (SUM OVER ORDER BY) |

```sql
-- GROUP BY: one row per department
SELECT department, AVG(salary) FROM employees GROUP BY department;

-- Window function: all rows + department average alongside
SELECT department, salary, AVG(salary) OVER(PARTITION BY department) FROM employees;
```

---

## Nested Window Function Workaround

You cannot nest window functions directly. Use a CTE or subquery.

```sql
-- WRONG: cannot nest window functions
SELECT MAX(RANK() OVER(ORDER BY amount)) FROM sales;  -- ERROR

-- CORRECT: wrap in subquery
SELECT MAX(rnk) FROM (
    SELECT RANK() OVER(ORDER BY amount DESC) AS rnk FROM sales
) sub;
```

---

## QUALIFY Clause (Snowflake, BigQuery, DuckDB)

Filters rows based on window function results without a subquery.

```sql
-- Snowflake / BigQuery / DuckDB
-- Get top sale per region (equivalent to wrapping in CTE + WHERE rn=1)
SELECT rep_name, region, amount
FROM sales
QUALIFY ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) = 1;

-- Standard SQL equivalent (PostgreSQL, SQL Server):
WITH ranked AS (
    SELECT *, ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) AS rn
    FROM sales
)
SELECT * FROM ranked WHERE rn = 1;
```

---

## Window Function Performance Concepts

```sql
-- Each OVER() clause may trigger a separate sort/partition
-- Reuse the same window by naming it:

SELECT
    rep_name,
    amount,
    RANK()       OVER w AS rnk,
    LAG(amount)  OVER w AS prev_amount,
    LEAD(amount) OVER w AS next_amount
FROM sales
WINDOW w AS (PARTITION BY region ORDER BY sale_date);
-- Named window: only one sort operation, reused by all three functions

-- Tip: minimize DISTINCT window definitions in one query
-- Each unique PARTITION BY + ORDER BY + FRAME = one sort pass
```

---

## Key Interview Questions

**Q: What is the difference between ROW_NUMBER, RANK, and DENSE_RANK?**
A: ROW_NUMBER assigns unique sequential integers (no ties possible). RANK assigns the same rank to ties but skips subsequent ranks. DENSE_RANK assigns the same rank to ties without skipping. Example with values [9000, 9000, 8000]: ROW_NUMBER=(1,2,3), RANK=(1,1,3), DENSE_RANK=(1,1,2).

**Q: What is the default frame clause in a window function?**
A: When ORDER BY is specified, the default is `RANGE BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW`. When no ORDER BY, the default is `ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING` (entire partition). Always specify the frame explicitly for LAST_VALUE to avoid surprises.

**Q: How do you get the top N rows per group using window functions?**
A: Use ROW_NUMBER() OVER(PARTITION BY group_col ORDER BY rank_col) and filter WHERE rn <= N. In Snowflake/BigQuery, use QUALIFY ROW_NUMBER() OVER(...) <= N directly.

**Q: What is the difference between ROWS and RANGE frame modes?**
A: ROWS is a physical offset (count of rows). RANGE is a logical value range (rows within a value distance from current row's ORDER BY value). RANGE handles duplicates differently — RANGE CURRENT ROW includes all rows with the same ORDER BY value.

**Q: When would you use LAG vs LEAD?**
A: LAG for looking backward (previous row, period-over-period comparison, time-between-events). LEAD for looking forward (next event, future value). Both take an optional offset (default 1) and default value when no row exists.

**Q: What is QUALIFY and what problem does it solve?**
A: QUALIFY (Snowflake, BigQuery, DuckDB) filters rows based on window function results without requiring a subquery or CTE. Instead of `WITH r AS (...ROW_NUMBER()...) SELECT * FROM r WHERE rn=1`, you can write `SELECT * FROM t QUALIFY ROW_NUMBER() OVER(...) = 1`.
