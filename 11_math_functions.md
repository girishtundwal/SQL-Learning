# 11 — Mathematical Functions

---

## ABS()

Returns the absolute (non-negative) value.

```sql
SELECT ABS(-42);       -- 42
SELECT ABS(42);        -- 42
SELECT ABS(-3.14);     -- 3.14

-- Use case: compute distance/deviation regardless of direction
SELECT
    employee_id,
    salary,
    (SELECT AVG(salary) FROM employees) AS avg_sal,
    ABS(salary - (SELECT AVG(salary) FROM employees)) AS deviation_from_avg
FROM employees;
```

---

## CEIL / CEILING / FLOOR

```sql
-- CEIL: round UP to the nearest integer
SELECT CEIL(4.1);    -- 5
SELECT CEIL(4.9);    -- 5
SELECT CEIL(-4.1);   -- -4  (less negative)
SELECT CEIL(4.0);    -- 4

-- CEILING: alias for CEIL (SQL Server, MySQL)
SELECT CEILING(4.1); -- 5

-- FLOOR: round DOWN to the nearest integer
SELECT FLOOR(4.9);   -- 4
SELECT FLOOR(4.1);   -- 4
SELECT FLOOR(-4.1);  -- -5  (more negative)
SELECT FLOOR(4.0);   -- 4

-- Use case: page count calculation
SELECT CEIL(total_records / 10.0) AS total_pages FROM reports;

-- Bucket assignment (e.g., assign rows to 10-row buckets):
SELECT
    order_id,
    CEIL(ROW_NUMBER() OVER(ORDER BY order_id) / 10.0) AS batch_number
FROM orders;
```

---

## ROUND / TRUNCATE

```sql
-- ROUND(value, decimal_places): rounds to n decimal places
SELECT ROUND(3.14159, 2);   -- 3.14
SELECT ROUND(3.145, 2);     -- 3.15 (rounds half up in most DBs)
SELECT ROUND(3.5);          -- 4    (no decimal places = round to integer)
SELECT ROUND(-3.5);         -- -4   (PostgreSQL: rounds away from zero)

-- ROUND to nearest 100:
SELECT ROUND(1234.56, -2);  -- 1200 (negative precision)
SELECT ROUND(1567.89, -2);  -- 1600

-- TRUNCATE: remove decimal digits (no rounding, just cut off)
SELECT TRUNC(3.99);         -- 3   (PostgreSQL / Oracle: TRUNC)
SELECT TRUNCATE(3.99, 0);   -- 3   (MySQL)
SELECT TRUNC(3.99, 1);      -- 3.9 (truncate to 1 decimal)
SELECT TRUNC(-3.99);        -- -3  (toward zero)

-- ROUND vs TRUNC:
-- ROUND(3.5) = 4 (rounds half up)
-- TRUNC(3.5) = 3 (just drops the .5)

-- Banker's rounding (round half to even) — some databases implement this
SELECT ROUND(2.5);  -- 2 or 3 depending on DB and version
```

---

## MOD / %

```sql
-- Modulo: remainder after division
SELECT MOD(10, 3);     -- 1  (10 / 3 = 3 remainder 1)
SELECT MOD(10, 2);     -- 0  (10 is even)
SELECT MOD(7, 7);      -- 0
SELECT 10 % 3;         -- 1  (% operator: PostgreSQL, SQL Server, MySQL)

-- Use case: determine even/odd
SELECT
    order_id,
    CASE WHEN order_id % 2 = 0 THEN 'even' ELSE 'odd' END AS parity
FROM orders;

-- Partition rows into N buckets manually:
SELECT
    order_id,
    MOD(order_id, 4) AS bucket   -- buckets 0, 1, 2, 3
FROM orders;

-- Salt for skew handling: CONCAT(key, '-', MOD(RANDOM()::INT, 10))
```

---

## POWER()

```sql
-- POWER(base, exponent): base ^ exponent
SELECT POWER(2, 10);    -- 1024
SELECT POWER(3, 3);     -- 27
SELECT POWER(4, 0.5);   -- 2.0 (square root of 4)

-- Operator: ^ in PostgreSQL
SELECT 2 ^ 10;          -- 1024 (PostgreSQL only)

-- Use case: compound interest
SELECT
    principal * POWER(1 + interest_rate, years) AS future_value
FROM investments;

-- Use case: standardized score
SELECT (value - mean) / POWER(variance, 0.5) AS z_score FROM statistics;
```

---

## SQRT()

```sql
SELECT SQRT(25);        -- 5.0
SELECT SQRT(2);         -- 1.4142135...
SELECT SQRT(0);         -- 0
SELECT SQRT(-1);        -- ERROR in most DBs (NaN in some)

-- Use case: Euclidean distance
SELECT
    SQRT(POWER(x2 - x1, 2) + POWER(y2 - y1, 2)) AS distance
FROM points;
```

---

## EXP()

```sql
-- e^x (Euler's number e ≈ 2.71828)
SELECT EXP(0);    -- 1.0
SELECT EXP(1);    -- 2.71828...
SELECT EXP(2);    -- 7.38905...

-- Use case: exponential growth model
SELECT EXP(growth_rate * time_periods) AS growth_factor FROM models;

-- Convert log-odds (logistic regression) to probability:
SELECT 1 / (1 + EXP(-log_odds)) AS probability FROM ml_predictions;
```

---

## LN() / LOG()

```sql
-- LN: natural logarithm (base e)
SELECT LN(1);         -- 0
SELECT LN(2.71828);   -- ≈ 1.0
SELECT LN(100);       -- 4.6051...

-- LOG(base, value): logarithm of value in any base
SELECT LOG(10, 1000); -- 3.0 (10^3 = 1000)   -- PostgreSQL
SELECT LOG(2, 64);    -- 6.0 (2^6 = 64)       -- PostgreSQL

-- LOG(value) in MySQL / SQL Server = LOG base 10 (not natural log!)
SELECT LOG(100);      -- 2.0 in MySQL/SQL Server
SELECT LOG(100);      -- 4.60 in PostgreSQL (natural log!)

-- LOG10 / LOG2:
SELECT LOG10(1000);   -- 3.0 (universal)
SELECT LOG2(64);      -- 6.0 (universal)

-- Use case: information theoretic calculations, log transformation for ML
SELECT LN(revenue + 1) AS log_revenue FROM sales;  -- +1 avoids LN(0)
```

---

## RANDOM() / RAND()

```sql
-- PostgreSQL: RANDOM() — returns float in [0.0, 1.0)
SELECT RANDOM();               -- e.g., 0.7342...

-- MySQL, SQL Server: RAND()
SELECT RAND();                 -- e.g., 0.2341...

-- Snowflake / BigQuery: RAND() or RANDOM()

-- Scale to range [a, b]:
SELECT a + RANDOM() * (b - a) AS random_in_range;

-- Random integer between 1 and 100:
SELECT FLOOR(RANDOM() * 100 + 1)::INT AS random_int;

-- Sample rows randomly:
SELECT * FROM orders ORDER BY RANDOM() LIMIT 100;  -- PostgreSQL
SELECT * FROM orders ORDER BY RAND()   LIMIT 100;  -- MySQL

-- TABLESAMPLE (more efficient for large tables):
SELECT * FROM orders TABLESAMPLE SYSTEM(10);    -- ~10% of blocks (PostgreSQL)
SELECT * FROM orders TABLESAMPLE (10 PERCENT);  -- BigQuery

-- Reproducible randomness (seed):
SELECT SETSEED(0.42);  -- PostgreSQL: set seed for reproducible RANDOM()
```

---

## SIGN()

```sql
-- Returns -1, 0, or 1 based on the sign of the value
SELECT SIGN(42);     -- 1   (positive)
SELECT SIGN(-42);    -- -1  (negative)
SELECT SIGN(0);      -- 0   (zero)
SELECT SIGN(NULL);   -- NULL

-- Use case: classify changes as increase/decrease/no change
SELECT
    metric,
    prev_value,
    curr_value,
    CASE SIGN(curr_value - prev_value)
        WHEN  1 THEN '↑ Increase'
        WHEN -1 THEN '↓ Decrease'
        WHEN  0 THEN '→ No Change'
    END AS trend
FROM kpi_metrics;
```

---

## Mathematical Functions Cheat Sheet

| Function | PostgreSQL | BigQuery | Snowflake | SQL Server | MySQL |
|---|---|---|---|---|---|
| Absolute value | ABS(x) | ABS(x) | ABS(x) | ABS(x) | ABS(x) |
| Round up | CEIL(x) | CEIL(x) | CEIL(x) | CEILING(x) | CEIL(x) |
| Round down | FLOOR(x) | FLOOR(x) | FLOOR(x) | FLOOR(x) | FLOOR(x) |
| Round to n | ROUND(x,n) | ROUND(x,n) | ROUND(x,n) | ROUND(x,n) | ROUND(x,n) |
| Truncate | TRUNC(x,n) | TRUNC(x,n) | TRUNCATE(x,n) | ROUND(x,n,1) | TRUNCATE(x,n) |
| Modulo | x % y | MOD(x,y) | x % y | x % y | x % y |
| Power | POWER(x,y) or x^y | POWER(x,y) | POWER(x,y) | POWER(x,y) | POWER(x,y) |
| Square root | SQRT(x) | SQRT(x) | SQRT(x) | SQRT(x) | SQRT(x) |
| Euler exp | EXP(x) | EXP(x) | EXP(x) | EXP(x) | EXP(x) |
| Natural log | LN(x) or LOG(x) | LN(x) | LN(x) | LOG(x) | LN(x) |
| Log base 10 | LOG10(x) | LOG10(x) | LOG10(x) | LOG10(x) | LOG10(x) |
| Random | RANDOM() | RAND() | RANDOM() | RAND() | RAND() |
| Sign | SIGN(x) | SIGN(x) | SIGN(x) | SIGN(x) | SIGN(x) |

---

## Key Interview Questions

**Q: How do you safely compute a logarithm on a column that might have zeros?**
A: Add 1 before taking the log: `LN(value + 1)`. This ensures 0 maps to LN(1)=0 rather than an error. Common in data science for log-transforming revenue or count data.

**Q: What is the difference between ROUND and TRUNCATE?**
A: ROUND rounds to the nearest value (3.5 → 4, 3.4 → 3). TRUNCATE/TRUNC just drops digits beyond the precision (3.9 → 3, -3.9 → -3). Use TRUNCATE for floor-like behavior without the direction dependency.

**Q: How do you prevent division by zero in SQL?**
A: Use NULLIF on the denominator: `numerator / NULLIF(denominator, 0)`. When denominator is 0, NULLIF returns NULL, and any number / NULL = NULL (no error). Then use COALESCE to substitute a default if needed.

**Q: How do you sample random rows efficiently from a large table?**
A: `ORDER BY RANDOM() LIMIT n` works but requires a full scan and sort of the entire table — slow for large tables. Use TABLESAMPLE SYSTEM(n PERCENT) instead — it samples random data blocks without scanning every row, much faster for approximate sampling.

**Q: How does LOG behave differently across databases?**
A: In MySQL and SQL Server, `LOG(x)` = natural log (base e). In PostgreSQL, `LOG(x)` = natural log, but `LOG(base, value)` = arbitrary base. Always use LN(x) for natural log and LOG10(x) for base-10 log to avoid ambiguity.
