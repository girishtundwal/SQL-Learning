# 10 — NULL Handling & Conditional Functions

NULL represents **unknown** or **missing** data — not zero, not empty string, not false. Understanding NULL behavior is critical because it silently affects filtering, aggregation, joins, and comparisons.

---

## Sample Data Setup

```sql
CREATE TABLE employees (
    employee_id INT,
    name        VARCHAR(50),
    department  VARCHAR(50),
    salary      DECIMAL(10,2),
    bonus       DECIMAL(10,2),
    manager_id  INT
);

INSERT INTO employees VALUES
(1, 'Alice',  'Engineering', 95000, 5000,  NULL),
(2, 'Bob',    'Marketing',   72000, NULL,  1),
(3, 'Carol',  'Engineering', 88000, 3000,  1),
(4, 'David',  NULL,          65000, NULL,  NULL),
(5, 'Eve',    'Marketing',   NULL,  NULL,  2),
(6, 'Frank',  'Engineering', 105000,8000,  1);
```

---

## IS NULL / IS NOT NULL

```sql
-- NEVER use = NULL or != NULL — they always evaluate to NULL (unknown)
SELECT * FROM employees WHERE salary = NULL;    -- returns 0 rows (wrong!)
SELECT * FROM employees WHERE salary != NULL;   -- returns 0 rows (wrong!)

-- CORRECT:
SELECT * FROM employees WHERE salary IS NULL;          -- Eve (salary unknown)
SELECT * FROM employees WHERE salary IS NOT NULL;      -- everyone except Eve
SELECT * FROM employees WHERE department IS NULL;      -- David

-- Combine conditions:
SELECT * FROM employees WHERE salary IS NULL OR bonus IS NULL;
```

---

## COALESCE()

Returns the **first non-NULL** value from its arguments. Most versatile NULL-handling function.

```sql
-- Replace NULL salary with 0
SELECT name, COALESCE(salary, 0) AS salary FROM employees;

-- Fallback chain: use bonus if salary is NULL, then 0
SELECT name, COALESCE(salary, bonus, 0) AS compensation FROM employees;

-- Provide a default label:
SELECT name, COALESCE(department, 'Unknown Department') AS dept FROM employees;

-- String concatenation with possible NULLs:
SELECT COALESCE(first_name || ' ' || last_name, first_name, 'Unknown') AS full_name
FROM users;

-- Works with any number of arguments, stops at first non-NULL
SELECT COALESCE(NULL, NULL, NULL, 'found it');  -- 'found it'
SELECT COALESCE(NULL, NULL, NULL, NULL);        -- NULL
```

---

## NULLIF()

Returns NULL if two values are **equal**, otherwise returns the first value. Inverse of COALESCE.

```sql
-- Return NULL when department is empty string (treats '' same as NULL)
SELECT name, NULLIF(department, '') AS dept FROM employees;

-- Prevent division by zero:
SELECT total_sales / NULLIF(num_orders, 0) AS avg_order_value FROM metrics;
-- When num_orders = 0, returns NULL instead of division by zero error

-- Mark sentinel values as NULL:
SELECT NULLIF(status_code, -1) AS status FROM logs;
-- -1 was used as "no status" → now becomes NULL
```

---

## IFNULL / ISNULL / NVL

Two-argument shorthand for COALESCE:

```sql
-- MySQL / BigQuery: IFNULL(value, default_if_null)
SELECT IFNULL(salary, 0) FROM employees;

-- SQL Server: ISNULL(value, default_if_null)
SELECT ISNULL(salary, 0) FROM employees;

-- Oracle / Snowflake: NVL(value, default_if_null)
SELECT NVL(salary, 0) FROM employees;

-- PostgreSQL: use COALESCE (no ISNULL/IFNULL/NVL by default)
-- All are equivalent to COALESCE(value, default_if_null)
-- COALESCE is the SQL standard — prefer it for portability
```

---

## NVL2

Three-way conditional on NULL status (Oracle/Snowflake):

```sql
-- NVL2(value, result_if_not_null, result_if_null)
-- Snowflake / Oracle:
SELECT NVL2(bonus, 'Has bonus', 'No bonus') FROM employees;

-- PostgreSQL equivalent using CASE:
SELECT CASE WHEN bonus IS NOT NULL THEN 'Has bonus' ELSE 'No bonus' END FROM employees;

-- Or using COALESCE + NULLIF workaround:
-- NVL2(v, a, b) = CASE WHEN v IS NOT NULL THEN a ELSE b END
```

---

## IS DISTINCT FROM / IS NOT DISTINCT FROM

NULL-safe comparison operators:

```sql
-- Regular =: NULL = NULL → NULL (not TRUE)
SELECT NULL = NULL;          -- NULL

-- IS DISTINCT FROM: NULL-safe !=
-- Returns FALSE when both sides are NULL (they are NOT distinct)
SELECT NULL IS DISTINCT FROM NULL;     -- FALSE  (both null = same)
SELECT 'a'  IS DISTINCT FROM NULL;     -- TRUE   (they differ)
SELECT 'a'  IS DISTINCT FROM 'b';      -- TRUE
SELECT 'a'  IS DISTINCT FROM 'a';      -- FALSE

-- IS NOT DISTINCT FROM: NULL-safe =
SELECT NULL IS NOT DISTINCT FROM NULL;  -- TRUE  (both null = equal)
SELECT 'a'  IS NOT DISTINCT FROM 'a';   -- TRUE

-- Practical use: compare rows for changes in ETL
SELECT
    old.employee_id,
    old.salary,
    new.salary
FROM old_snapshot old
JOIN new_snapshot new ON old.employee_id = new.employee_id
WHERE old.salary IS DISTINCT FROM new.salary;
-- Detects changes even when both values are NULL (no false "changed")

-- MySQL: <=> (NULL-safe equality)
SELECT NULL <=> NULL;   -- 1 (TRUE)
SELECT 'a'  <=> NULL;   -- 0 (FALSE)
```

---

## NULL in Aggregations

```sql
-- COUNT(*): counts ALL rows (including NULL rows)
SELECT COUNT(*) FROM employees;            -- 6

-- COUNT(col): counts non-NULL values only
SELECT COUNT(salary) FROM employees;       -- 5 (Eve excluded)
SELECT COUNT(bonus) FROM employees;        -- 3 (Bob, David, Eve excluded)

-- SUM, AVG, MIN, MAX: ALL ignore NULLs
SELECT SUM(salary) FROM employees;         -- sum of 5 non-null values
SELECT AVG(salary) FROM employees;         -- avg of 5 values (not 6!)
-- AVG = SUM / COUNT(salary), not SUM / COUNT(*)

-- Null-inclusive AVG:
SELECT SUM(salary) / COUNT(*) AS avg_including_nulls FROM employees;
-- This treats NULL as 0 effectively
```

---

## NULL in Joins

NULL does NOT equal NULL in join conditions:

```sql
-- If employee has NULL manager_id, they won't match ANY row in managers table
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
-- Alice (manager_id=NULL): manager column shows NULL — no join match

-- NULL = NULL evaluates to NULL (unknown), not TRUE
-- So rows with NULL keys never join, even if both sides are NULL

-- Workaround (rare): join on IS NOT DISTINCT FROM
SELECT e.name, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id IS NOT DISTINCT FROM m.employee_id;
-- Still wrong for this use case — joins Alice to herself if employee_id=NULL
```

---

## NULL in ORDER BY

```sql
-- PostgreSQL: NULLs last in ASC, first in DESC (by default)
SELECT name, salary FROM employees ORDER BY salary ASC;
-- Non-null salaries first (ascending), then NULL at end

SELECT name, salary FROM employees ORDER BY salary DESC;
-- NULLs first, then non-null salaries descending

-- Control NULL placement explicitly:
SELECT name, salary FROM employees ORDER BY salary ASC NULLS LAST;   -- nulls at end
SELECT name, salary FROM employees ORDER BY salary ASC NULLS FIRST;  -- nulls at start
SELECT name, salary FROM employees ORDER BY salary DESC NULLS LAST;  -- non-standard

-- SQL Server, MySQL: NULLs sort as smaller than any value (first in ASC)
-- Workaround in SQL Server:
SELECT name, salary FROM employees
ORDER BY CASE WHEN salary IS NULL THEN 1 ELSE 0 END, salary;
-- Non-null rows first, then nulls
```

---

## NULL in Window Functions

```sql
-- ROW_NUMBER: NULLs in ORDER BY sorted per database rules
SELECT name, salary, ROW_NUMBER() OVER(ORDER BY salary DESC NULLS LAST) AS rn
FROM employees;

-- LAG/LEAD: if the referenced row doesn't exist, returns NULL
-- If the referenced row exists but value is NULL, returns NULL
-- Use default parameter to override:
SELECT name, salary,
    LAG(salary, 1, -1) OVER(ORDER BY employee_id) AS prev_salary
FROM employees;
-- -1 when no previous row; NULL when previous salary is NULL

-- IGNORE NULLS (Snowflake, BigQuery, SQL Server 2022+):
SELECT name, salary,
    LAST_VALUE(salary IGNORE NULLS) OVER(ORDER BY employee_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS last_known_salary
FROM employees;
-- Carries last non-null salary forward (forward fill)

-- PostgreSQL: no IGNORE NULLS — use workaround:
SELECT name, salary,
    MAX(salary) FILTER (WHERE salary IS NOT NULL)
        OVER(ORDER BY employee_id ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)
    AS last_known_salary
FROM employees;
```

---

## CASE WHEN (Full Syntax Review)

```sql
-- Searched CASE (most common):
SELECT
    name,
    salary,
    CASE
        WHEN salary IS NULL         THEN 'Unknown'
        WHEN salary >= 100000       THEN 'Senior'
        WHEN salary >= 75000        THEN 'Mid'
        ELSE                             'Junior'
    END AS salary_band
FROM employees;

-- Simple CASE (compare one expression to values):
SELECT
    name,
    CASE department
        WHEN 'Engineering' THEN 'Tech'
        WHEN 'Marketing'   THEN 'Business'
        WHEN NULL          THEN 'Unassigned'  -- NOTE: this won't work!
        ELSE                    'Other'
    END AS dept_group
FROM employees;
-- The WHEN NULL branch is unreachable — use searched CASE with IS NULL instead

-- CASE in WHERE:
SELECT * FROM employees
WHERE (CASE WHEN bonus IS NOT NULL THEN salary + bonus ELSE salary END) > 100000;

-- CASE in ORDER BY (custom sort):
SELECT * FROM employees
ORDER BY CASE WHEN department IS NULL THEN 1 ELSE 0 END, department;
```

---

## IIF / IF()

```sql
-- SQL Server: IIF(condition, true_result, false_result)
SELECT IIF(salary > 80000, 'High', 'Low') AS salary_band FROM employees;

-- MySQL: IF(condition, true_result, false_result)
SELECT IF(salary > 80000, 'High', 'Low') AS salary_band FROM employees;

-- BigQuery / Snowflake: IFF (Snowflake) or IF (BigQuery)
SELECT IFF(salary > 80000, 'High', 'Low') AS salary_band FROM employees;   -- Snowflake

-- PostgreSQL: no IIF — use CASE WHEN or NULLIF
-- Standard: CASE WHEN salary > 80000 THEN 'High' ELSE 'Low' END
```

---

## DECODE()

Oracle/Snowflake conditional expression:

```sql
-- Snowflake / Oracle:
-- DECODE(expression, val1, result1, val2, result2, ..., default)
SELECT
    name,
    DECODE(department,
        'Engineering', 'Tech',
        'Marketing',   'Business',
        'Sales',       'Revenue',
        'Other'
    ) AS dept_group
FROM employees;

-- PostgreSQL equivalent: CASE
-- Standard SQL equivalent: CASE WHEN
```

---

## GREATEST / LEAST

Return the greatest or least of a list of values:

```sql
-- GREATEST: returns largest non-null value
SELECT GREATEST(salary, bonus, 50000) FROM employees;
-- Returns salary if salary > bonus > 50000

-- LEAST: returns smallest non-null value
SELECT LEAST(salary, bonus) FROM employees;

-- CRITICAL: NULL propagation behavior
-- If ANY argument is NULL, GREATEST/LEAST returns NULL (standard)
SELECT GREATEST(100, NULL, 200);  -- NULL (in PostgreSQL, MySQL)

-- To ignore NULLs:
SELECT GREATEST(COALESCE(salary, 0), COALESCE(bonus, 0)) FROM employees;

-- Practical: cap a value between min and max
SELECT LEAST(GREATEST(user_input, 0), 100) AS clamped_value;  -- clamp to [0, 100]
```

---

## NULL Truth Table Quick Reference

| Expression | Result |
|---|---|
| NULL = NULL | NULL |
| NULL != NULL | NULL |
| NULL = 'a' | NULL |
| NULL AND TRUE | NULL |
| NULL AND FALSE | FALSE |
| NULL OR TRUE | TRUE |
| NULL OR FALSE | NULL |
| NOT NULL | NULL |
| NULL IS NULL | TRUE |
| NULL IS NOT NULL | FALSE |
| COALESCE(NULL, 5) | 5 |
| NULLIF(5, 5) | NULL |

---

## Key Interview Questions

**Q: Why does `WHERE salary != 0` not return rows where salary is NULL?**
A: `NULL != 0` evaluates to NULL (unknown), not TRUE. WHERE only returns rows where the condition is TRUE. To include NULL rows, add `OR salary IS NULL` explicitly.

**Q: What is the difference between COALESCE and NULLIF?**
A: COALESCE returns the first non-NULL argument — use it to provide defaults. NULLIF returns NULL when two values are equal — use it to convert sentinel values (like -1 or '') to NULL, or to prevent division-by-zero with `NULLIF(denominator, 0)`.

**Q: How does NULL behave in COUNT(*) vs COUNT(col)?**
A: COUNT(*) counts every row regardless of NULLs. COUNT(col) counts only rows where col is NOT NULL. The difference reveals how many NULLs are in that column. SUM/AVG/MIN/MAX all ignore NULLs.

**Q: How does NULL behave in GREATEST() and LEAST()?**
A: In standard SQL (PostgreSQL, MySQL), if ANY argument is NULL, GREATEST/LEAST returns NULL. To handle this, wrap each argument with COALESCE: `GREATEST(COALESCE(a, 0), COALESCE(b, 0))`.

**Q: What is IS DISTINCT FROM and when do you use it?**
A: NULL-safe comparison. `NULL IS DISTINCT FROM NULL` is FALSE (they are not distinct — both unknown). Used in SCD/ETL when comparing old vs new values where either or both could be NULL — regular `!=` would miss NULL-to-NULL "changes."

**Q: Why doesn't `CASE WHEN department = NULL THEN ...` work in a simple CASE?**
A: In a simple CASE (`CASE expr WHEN val THEN...`), the comparison uses `=` which returns NULL (not TRUE) when compared to NULL. Use a searched CASE instead: `CASE WHEN department IS NULL THEN ...`.
