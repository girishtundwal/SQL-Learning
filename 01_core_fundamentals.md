# 01 — SQL Core Fundamentals

---

## Sample Data Setup

```sql
CREATE TABLE employees (
    employee_id  INT,
    first_name   VARCHAR(50),
    last_name    VARCHAR(50),
    department   VARCHAR(50),
    salary       DECIMAL(10,2),
    hire_date    DATE,
    manager_id   INT
);

INSERT INTO employees VALUES
(1,  'Alice',   'Smith',   'Engineering',  95000, '2019-03-15', NULL),
(2,  'Bob',     'Jones',   'Marketing',    72000, '2020-07-01', 1),
(3,  'Carol',   'White',   'Engineering',  88000, '2021-01-10', 1),
(4,  'David',   'Brown',   'Sales',        65000, '2022-05-20', NULL),
(5,  'Eve',     'Davis',   'Marketing',    NULL,  '2023-02-14', 2),
(6,  'Frank',   'Miller',  'Engineering',  105000,'2018-11-30', 1),
(7,  'Grace',   'Wilson',  'Sales',        58000, '2023-08-01', 4);
```

---

## SELECT Statement Basics

`SELECT` retrieves data from one or more tables.

```sql
-- Retrieve all rows and columns
SELECT * FROM employees;

-- Retrieve specific columns
SELECT first_name, department, salary FROM employees;

-- Expressions in SELECT
SELECT first_name, salary * 12 AS annual_salary FROM employees;
```

---

## Wildcard SELECT * vs Explicit Columns

```sql
-- Wildcard: convenient but dangerous in production
SELECT * FROM employees;

-- Explicit columns: preferred
-- 1. Self-documenting: reader knows what's expected
-- 2. Resilient to schema changes (new column won't break downstream)
-- 3. Faster: columnar stores only read needed columns
SELECT employee_id, first_name, department, salary FROM employees;
```

**Rule**: Never use `SELECT *` in production pipelines or views.

---

## Column Aliases (AS)

```sql
-- Rename output column
SELECT
    first_name AS name,
    salary * 12 AS annual_salary,
    UPPER(department) AS dept_upper
FROM employees;

-- AS keyword is optional (but use it for clarity)
SELECT first_name name, salary * 12 annual_salary FROM employees;
```

---

## Table Aliases

```sql
-- Short alias makes long queries readable
SELECT e.first_name, e.salary
FROM employees e   -- 'e' is now the alias for employees
WHERE e.salary > 80000;

-- Essential when joining the same table to itself
SELECT
    e.first_name AS employee,
    m.first_name AS manager
FROM employees e
JOIN employees m ON e.manager_id = m.employee_id;
```

---

## WHERE Clause Filtering

```sql
-- Basic comparison
SELECT * FROM employees WHERE salary > 80000;
SELECT * FROM employees WHERE department = 'Engineering';
SELECT * FROM employees WHERE hire_date >= '2022-01-01';

-- Comparison operators: =  <>  !=  <  >  <=  >=
SELECT * FROM employees WHERE salary <> 95000;
```

---

## AND, OR, NOT Operators

```sql
-- AND: both conditions must be true
SELECT * FROM employees
WHERE department = 'Engineering' AND salary > 90000;

-- OR: at least one condition must be true
SELECT * FROM employees
WHERE department = 'Engineering' OR department = 'Marketing';

-- NOT: negates the condition
SELECT * FROM employees
WHERE NOT department = 'Sales';

-- Combining AND + OR
SELECT * FROM employees
WHERE (department = 'Engineering' OR department = 'Marketing')
  AND salary > 75000;
```

---

## Operator Precedence

`NOT` > `AND` > `OR`

```sql
-- Without parentheses — evaluated as: dept=Sales OR (dept=Marketing AND salary>80000)
SELECT * FROM employees
WHERE department = 'Sales' OR department = 'Marketing' AND salary > 80000;

-- With parentheses — explicit intent
SELECT * FROM employees
WHERE (department = 'Sales' OR department = 'Marketing') AND salary > 80000;
```

**Always use parentheses** when mixing AND and OR to avoid bugs.

---

## IN, NOT IN

```sql
-- IN: matches any value in the list
SELECT * FROM employees
WHERE department IN ('Engineering', 'Marketing');

-- Equivalent but more readable than multiple ORs
-- WHERE department = 'Engineering' OR department = 'Marketing'

-- NOT IN: excludes listed values
SELECT * FROM employees
WHERE department NOT IN ('Sales', 'Marketing');

-- WARNING: NOT IN with NULLs in the list returns NO rows
-- If subquery can return NULL, use NOT EXISTS instead
SELECT * FROM employees
WHERE employee_id NOT IN (1, 2, NULL);  -- returns 0 rows!
```

---

## BETWEEN … AND

```sql
-- Inclusive on both ends: >= 70000 AND <= 100000
SELECT * FROM employees
WHERE salary BETWEEN 70000 AND 100000;

-- Date range
SELECT * FROM employees
WHERE hire_date BETWEEN '2020-01-01' AND '2022-12-31';

-- NOT BETWEEN
SELECT * FROM employees
WHERE salary NOT BETWEEN 70000 AND 100000;
```

---

## LIKE, ILIKE

```sql
-- LIKE: pattern matching (case-sensitive in most databases)
-- % = any sequence of characters
-- _ = exactly one character

SELECT * FROM employees WHERE first_name LIKE 'A%';    -- starts with A
SELECT * FROM employees WHERE first_name LIKE '%e';    -- ends with e
SELECT * FROM employees WHERE first_name LIKE '%li%';  -- contains 'li'
SELECT * FROM employees WHERE first_name LIKE 'B_b';   -- B, one char, b

-- ILIKE: case-insensitive LIKE (PostgreSQL)
SELECT * FROM employees WHERE first_name ILIKE 'alice';

-- SIMILAR TO: regex-like (PostgreSQL)
SELECT * FROM employees WHERE first_name SIMILAR TO 'A(lice|nn)';

-- Standard SQL regex (PostgreSQL, MySQL)
SELECT * FROM employees WHERE first_name ~ '^A';  -- starts with A (case-sensitive)
SELECT * FROM employees WHERE first_name ~* '^a'; -- starts with a (case-insensitive)
```

---

## IS NULL, IS NOT NULL

```sql
-- NULL cannot be compared with = or !=
-- This will never return rows:
SELECT * FROM employees WHERE salary = NULL;    -- WRONG
SELECT * FROM employees WHERE salary != NULL;   -- WRONG

-- Correct way:
SELECT * FROM employees WHERE salary IS NULL;
SELECT * FROM employees WHERE salary IS NOT NULL;

-- Example: find employees without a salary set
SELECT first_name FROM employees WHERE salary IS NULL;
-- Returns: Eve
```

---

## DISTINCT

```sql
-- Remove duplicate values from result set
SELECT DISTINCT department FROM employees;
-- Returns: Engineering, Marketing, Sales

-- DISTINCT on multiple columns: unique combination of all columns
SELECT DISTINCT department, manager_id FROM employees;

-- COUNT DISTINCT: count unique values
SELECT COUNT(DISTINCT department) AS dept_count FROM employees;
-- Returns: 3
```

---

## ORDER BY (ASC, DESC)

```sql
-- ASC is default
SELECT * FROM employees ORDER BY salary;
SELECT * FROM employees ORDER BY salary ASC;

-- Descending
SELECT * FROM employees ORDER BY salary DESC;

-- Multiple columns: sort by first, then by second for ties
SELECT * FROM employees ORDER BY department ASC, salary DESC;

-- By column position (not recommended in production — fragile)
SELECT first_name, salary FROM employees ORDER BY 2 DESC;

-- NULLs in ORDER BY
-- PostgreSQL: NULLs last in ASC, first in DESC (configurable)
SELECT * FROM employees ORDER BY salary ASC NULLS LAST;
SELECT * FROM employees ORDER BY salary DESC NULLS FIRST;
```

---

## LIMIT / TOP / FETCH FIRST n ROWS

```sql
-- PostgreSQL, MySQL, SQLite, BigQuery, Snowflake
SELECT * FROM employees ORDER BY salary DESC LIMIT 3;

-- SQL Server
SELECT TOP 3 * FROM employees ORDER BY salary DESC;

-- Standard SQL (PostgreSQL, Snowflake, Oracle 12c+)
SELECT * FROM employees ORDER BY salary DESC FETCH FIRST 3 ROWS ONLY;

-- OFFSET: skip first n rows (for pagination)
SELECT * FROM employees ORDER BY employee_id LIMIT 10 OFFSET 20;
-- Returns rows 21-30
```

---

## CASE WHEN … THEN … ELSE … END

```sql
-- Simple CASE expression (inline if-else)
SELECT
    first_name,
    salary,
    CASE
        WHEN salary >= 90000 THEN 'Senior'
        WHEN salary >= 70000 THEN 'Mid'
        WHEN salary IS NOT NULL THEN 'Junior'
        ELSE 'Unknown'
    END AS salary_band
FROM employees;

-- CASE in ORDER BY: custom sort order
SELECT * FROM employees
ORDER BY
    CASE department
        WHEN 'Engineering' THEN 1
        WHEN 'Marketing'   THEN 2
        ELSE 3
    END;
```

---

## Nested CASE WHEN

```sql
SELECT
    first_name,
    department,
    salary,
    CASE
        WHEN department = 'Engineering' THEN
            CASE
                WHEN salary >= 100000 THEN 'Senior Engineer'
                WHEN salary >= 85000  THEN 'Mid Engineer'
                ELSE 'Junior Engineer'
            END
        WHEN department = 'Marketing' THEN
            CASE
                WHEN salary >= 75000 THEN 'Senior Marketer'
                ELSE 'Marketer'
            END
        ELSE 'Other'
    END AS role_level
FROM employees;
```

---

## SQL Comments

```sql
-- Single-line comment: use double dash

/*
   Multi-line comment:
   use slash-asterisk
   Can span multiple lines
*/

SELECT
    employee_id,
    first_name,  -- this is the preferred name column
    salary       -- stored in USD
FROM employees
/* WHERE department = 'Engineering' */  -- temporarily disabled
;
```

---

## SQL Logical Execution Order

Understanding this order prevents many common errors:

```
1. FROM       → source tables
2. JOIN       → combine tables
3. WHERE      → row-level filter (before aggregation)
4. GROUP BY   → group rows
5. HAVING     → group-level filter (after aggregation)
6. SELECT     → compute expressions, aliases
7. DISTINCT   → remove duplicates
8. ORDER BY   → sort (can use SELECT aliases here)
9. LIMIT      → truncate output
```

```sql
-- This fails because 'dept_upper' alias doesn't exist at WHERE time:
SELECT UPPER(department) AS dept_upper FROM employees WHERE dept_upper = 'ENGINEERING'; -- ERROR

-- This works because ORDER BY executes after SELECT:
SELECT UPPER(department) AS dept_upper FROM employees ORDER BY dept_upper;
```

---

## Boolean Logic and NULL Behavior

NULL represents "unknown" — not zero, not empty string.

**Truth table with NULL:**

| A | B | A AND B | A OR B |
|---|---|---|---|
| TRUE | TRUE | TRUE | TRUE |
| TRUE | FALSE | FALSE | TRUE |
| TRUE | NULL | NULL | TRUE |
| FALSE | NULL | FALSE | NULL |
| NULL | NULL | NULL | NULL |

```sql
-- NULL propagates in arithmetic
SELECT NULL + 100;    -- NULL
SELECT NULL * 0;      -- NULL (not 0!)
SELECT NULL || 'text'; -- NULL (PostgreSQL string concat)

-- NULL in comparisons
SELECT NULL = NULL;   -- NULL (not TRUE!)
SELECT NULL != NULL;  -- NULL

-- Three-valued logic: TRUE, FALSE, NULL (unknown)
-- WHERE clause only returns rows where condition is TRUE
-- NULL conditions are filtered OUT

SELECT * FROM employees WHERE salary > 80000;
-- Eve (salary=NULL) is excluded because NULL > 80000 = NULL = unknown
```

---

## Key Interview Questions

**Q: Why shouldn't you use SELECT * in production?**
A: It's fragile (breaks if columns are added/reordered), unnecessary (reads columns you don't need — especially bad in columnar stores), and unclear (readers don't know what data is expected). Always be explicit about columns.

**Q: What is the difference between WHERE and HAVING?**
A: WHERE filters rows before aggregation (individual rows), HAVING filters after aggregation (groups). You can't use aggregate functions in WHERE. `WHERE salary > 70000` is valid; `HAVING salary > 70000` without GROUP BY is not standard.

**Q: Why does `NOT IN (subquery)` return no results when subquery has NULLs?**
A: `NOT IN` is equivalent to `!= ALL(...)`. If any value in the list is NULL, `x != NULL` evaluates to NULL (unknown), so the entire condition becomes NULL and the row is excluded. Use `NOT EXISTS` instead when the subquery might return NULLs.

**Q: What is the SQL logical execution order?**
A: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT. This is why you can use a SELECT alias in ORDER BY but not in WHERE.

**Q: How does NULL behave in boolean expressions?**
A: NULL represents "unknown." NULL AND TRUE = NULL, NULL OR TRUE = TRUE, NULL AND FALSE = FALSE. Any arithmetic or comparison with NULL produces NULL. WHERE clauses filter out NULL results (only return TRUE rows).

**Q: What is ILIKE and when do you use it?**
A: ILIKE is a PostgreSQL extension that performs case-insensitive LIKE matching. In BigQuery use `LIKE` with `LOWER()`, in SQL Server use `LIKE` (it's collation-dependent), in Snowflake use `ILIKE`. Standard SQL doesn't have ILIKE.

**Q: What's the difference between BETWEEN and >= / <=?**
A: They are equivalent — BETWEEN is inclusive on both ends. `BETWEEN 70000 AND 100000` = `>= 70000 AND <= 100000`. BETWEEN is slightly more readable but be careful with dates: `BETWEEN '2024-01-01' AND '2024-01-31'` misses rows at time `2024-01-31 23:59:59`. Use `< '2024-02-01'` for end-of-day safety.
