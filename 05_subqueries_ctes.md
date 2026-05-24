# 05 — Subqueries & CTEs

---

## Sample Data Setup

```sql
CREATE TABLE employees (
    employee_id INT, name VARCHAR(50), department VARCHAR(50),
    salary DECIMAL(10,2), manager_id INT, hire_date DATE
);
CREATE TABLE departments (dept_id INT, dept_name VARCHAR(50), budget DECIMAL(12,2));

INSERT INTO employees VALUES
(1,'Alice','Engineering',95000,NULL,'2019-03-15'),
(2,'Bob','Marketing',72000,1,'2020-07-01'),
(3,'Carol','Engineering',88000,1,'2021-01-10'),
(4,'David','Sales',65000,NULL,'2022-05-20'),
(5,'Eve','Marketing',78000,2,'2021-09-05'),
(6,'Frank','Engineering',105000,1,'2018-11-30'),
(7,'Grace','Sales',58000,4,'2023-08-01');
```

---

## Scalar Subquery

A subquery that returns **exactly one value** (one row, one column). Can be used anywhere a value is expected.

```sql
-- Use the overall average salary in each row
SELECT
    name,
    salary,
    (SELECT AVG(salary) FROM employees) AS company_avg,
    salary - (SELECT AVG(salary) FROM employees) AS diff_from_avg
FROM employees;

-- If the subquery returns more than one row → ERROR
-- If it returns no rows → NULL
```

---

## Single-Row Subquery

Returns one row with potentially multiple columns. Used in comparison with a row constructor.

```sql
-- Find employees with same salary AND department as Frank
SELECT name FROM employees
WHERE (salary, department) = (
    SELECT salary, department FROM employees WHERE name = 'Frank'
);
```

---

## Multi-Row Subquery

Returns multiple rows. Used with `IN`, `NOT IN`, `ANY`, `ALL`, `EXISTS`.

```sql
-- Employees in departments that have average salary > 80000
SELECT name, department, salary
FROM employees
WHERE department IN (
    SELECT department
    FROM employees
    GROUP BY department
    HAVING AVG(salary) > 80000
);
-- Returns: Alice, Carol, Frank (Engineering avg > 80000)
```

---

## Non-Correlated Subquery

Runs **independently** of the outer query — executed once, result reused.

```sql
-- Find employees earning above the overall average (runs once)
SELECT name, salary
FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees);

-- The subquery (SELECT AVG...) is NOT referenced to the outer query
-- It executes once and returns e.g. 80143
-- Then WHERE salary > 80143 is applied
```

---

## Correlated Subquery

References columns from the **outer query**. Executed once per outer row (can be slow).

```sql
-- Find employees earning more than the average in THEIR OWN department
SELECT e.name, e.department, e.salary
FROM employees e
WHERE e.salary > (
    SELECT AVG(e2.salary)
    FROM employees e2
    WHERE e2.department = e.department   -- references outer e.department
);
-- Subquery re-runs for each row in the outer query
-- For large tables, rewrite as a JOIN for better performance
```

---

## Subquery in SELECT Clause

```sql
-- Include a computed value from another table
SELECT
    e.name,
    e.department,
    e.salary,
    (SELECT COUNT(*) FROM employees e2 WHERE e2.manager_id = e.employee_id) AS direct_reports
FROM employees e;

-- Returns number of people each employee manages
-- This is a correlated scalar subquery — runs per row
-- Rewrite as LEFT JOIN + COUNT for better performance at scale
```

---

## Subquery in FROM Clause (Derived Table)

Treats the subquery result as a temporary table.

```sql
-- Average salary per department, then rank departments
SELECT dept_stats.department, dept_stats.avg_sal
FROM (
    SELECT department, AVG(salary) AS avg_sal, COUNT(*) AS headcount
    FROM employees
    GROUP BY department
) AS dept_stats
WHERE dept_stats.avg_sal > 70000
ORDER BY dept_stats.avg_sal DESC;

-- The inner query creates a virtual table 'dept_stats'
-- Must be aliased in most databases
```

---

## Subquery in WHERE Clause

```sql
-- Find employees in the highest-paying department
SELECT name, salary
FROM employees
WHERE department = (
    SELECT department
    FROM employees
    GROUP BY department
    ORDER BY AVG(salary) DESC
    LIMIT 1
);
```

---

## Subquery in HAVING Clause

```sql
-- Find departments where average salary > company average
SELECT department, AVG(salary) AS dept_avg
FROM employees
GROUP BY department
HAVING AVG(salary) > (
    SELECT AVG(salary) FROM employees
);
```

---

## EXISTS

Returns TRUE if the subquery produces **at least one row**. Short-circuits at first match.

```sql
-- Find employees who are managers (someone reports to them)
SELECT e.name
FROM employees e
WHERE EXISTS (
    SELECT 1                           -- the value doesn't matter
    FROM employees e2
    WHERE e2.manager_id = e.employee_id
);

-- EXISTS short-circuits: as soon as one match is found, stops scanning
-- More efficient than IN for large result sets
-- NULL-safe: EXISTS is not affected by NULLs in the subquery
```

---

## NOT EXISTS

```sql
-- Find employees who are NOT managers
SELECT e.name
FROM employees e
WHERE NOT EXISTS (
    SELECT 1
    FROM employees e2
    WHERE e2.manager_id = e.employee_id
);

-- Preferred over NOT IN when the subquery can return NULLs
-- NOT IN with NULL in subquery returns no rows (NULL-poisoning)
```

---

## ANY / ALL Operators

```sql
-- ANY: true if condition holds for at least one value
SELECT name, salary
FROM employees
WHERE salary > ANY (
    SELECT salary FROM employees WHERE department = 'Sales'
);
-- True if salary > any Sales salary (i.e., > the minimum Sales salary)

-- ALL: true if condition holds for all values
SELECT name, salary
FROM employees
WHERE salary > ALL (
    SELECT salary FROM employees WHERE department = 'Sales'
);
-- True if salary > every Sales salary (i.e., > the maximum Sales salary)

-- = ANY is equivalent to IN
-- <> ALL is equivalent to NOT IN (careful with NULLs)
```

---

## WITH Clause Basics (CTE)

A **Common Table Expression** names a subquery for reuse in the same statement. Improves readability.

```sql
-- Basic CTE syntax
WITH dept_stats AS (
    SELECT
        department,
        AVG(salary) AS avg_salary,
        COUNT(*)    AS headcount
    FROM employees
    GROUP BY department
)
SELECT e.name, e.salary, ds.avg_salary
FROM employees e
JOIN dept_stats ds ON e.department = ds.department
WHERE e.salary > ds.avg_salary;
```

---

## Multiple CTEs (Chained)

```sql
WITH
-- CTE 1: department averages
dept_avg AS (
    SELECT department, AVG(salary) AS avg_sal
    FROM employees
    GROUP BY department
),
-- CTE 2: employees above their dept average
above_avg AS (
    SELECT e.name, e.department, e.salary, d.avg_sal
    FROM employees e
    JOIN dept_avg d ON e.department = d.department
    WHERE e.salary > d.avg_sal
),
-- CTE 3: count above-avg employees per department
dept_stars AS (
    SELECT department, COUNT(*) AS star_count
    FROM above_avg
    GROUP BY department
)
SELECT * FROM dept_stars ORDER BY star_count DESC;

-- CTEs are defined in order; each can reference the previous ones
```

---

## Recursive CTE Syntax

```sql
-- Structure:
WITH RECURSIVE cte_name AS (
    -- Anchor: the base case (non-recursive)
    SELECT ...

    UNION ALL

    -- Recursive member: references cte_name
    SELECT ...
    FROM cte_name
    WHERE <termination condition>
)
SELECT * FROM cte_name;
```

---

## Recursive Hierarchy Traversal

```sql
-- Manager hierarchy: find all reports under Alice (employee_id=1)
WITH RECURSIVE org_chart AS (
    -- Anchor: start with Alice
    SELECT employee_id, name, manager_id, 0 AS depth
    FROM employees
    WHERE employee_id = 1

    UNION ALL

    -- Recursive: find employees reporting to the previous level
    SELECT e.employee_id, e.name, e.manager_id, oc.depth + 1
    FROM employees e
    JOIN org_chart oc ON e.manager_id = oc.employee_id
)
SELECT name, depth FROM org_chart ORDER BY depth, name;

-- Result:
-- Alice  (depth 0)
-- Bob    (depth 1) ← reports to Alice
-- Carol  (depth 1) ← reports to Alice
-- Frank  (depth 1) ← reports to Alice
-- Eve    (depth 2) ← reports to Bob
```

---

## Recursive Date Generation

```sql
-- Generate every date between two dates
WITH RECURSIVE date_spine AS (
    SELECT DATE '2024-01-01' AS dt

    UNION ALL

    SELECT dt + INTERVAL '1 day'
    FROM date_spine
    WHERE dt < DATE '2024-01-31'
)
SELECT dt FROM date_spine;

-- BigQuery syntax:
-- Use GENERATE_DATE_ARRAY or UNNEST(GENERATE_DATE_ARRAY(...))

-- Snowflake syntax:
-- Use GENERATOR(ROWCOUNT => 365) + DATEADD

-- Note: most databases have a recursion depth limit (default 100 in PostgreSQL)
-- Use MAXRECURSION in SQL Server, or restructure for longer ranges
```

---

## Graph Traversal using Recursive CTEs

```sql
-- Find all connected nodes from a starting node
CREATE TABLE graph_edges (from_node INT, to_node INT);
INSERT INTO graph_edges VALUES (1,2),(2,3),(3,4),(1,5),(5,6);

WITH RECURSIVE reachable AS (
    SELECT 1 AS node  -- start node

    UNION ALL

    SELECT e.to_node
    FROM graph_edges e
    JOIN reachable r ON e.from_node = r.node
    WHERE e.to_node NOT IN (SELECT node FROM reachable)  -- prevent cycles
)
SELECT * FROM reachable;
-- Returns all nodes reachable from node 1: 1,2,3,4,5,6
```

---

## CTE vs Subquery

| Aspect | CTE | Subquery |
|---|---|---|
| Readability | High (named, separated) | Lower (inline, nested) |
| Reusability | Can be referenced multiple times | Each reference duplicates the work |
| Recursion | Supported | Not supported |
| Debugging | Easier (isolate each CTE) | Harder |
| Performance | Depends on engine | Same as CTE in most cases |

```sql
-- Subquery approach (harder to read with nesting)
SELECT name, salary FROM employees
WHERE salary > (SELECT AVG(salary) FROM employees)
  AND department IN (
    SELECT department FROM employees
    GROUP BY department HAVING AVG(salary) > 75000
  );

-- CTE approach (same logic, easier to read)
WITH company_avg AS (SELECT AVG(salary) AS avg_sal FROM employees),
     high_pay_depts AS (
         SELECT department FROM employees
         GROUP BY department HAVING AVG(salary) > 75000
     )
SELECT e.name, e.salary
FROM employees e, company_avg ca
WHERE e.salary > ca.avg_sal
  AND e.department IN (SELECT department FROM high_pay_depts);
```

---

## CTE Materialization Concepts

Not all engines handle CTEs the same way:

```sql
-- PostgreSQL (pre-v12): CTEs are always materialized (computed once, result stored)
--   → Acts as an "optimization fence" — can't optimize across CTE boundary
-- PostgreSQL v12+: CTEs are inlined by default (treated like a subquery)
--   → Use MATERIALIZED keyword to force old behavior

WITH ranked AS MATERIALIZED (   -- force materialization in PG 12+
    SELECT *, ROW_NUMBER() OVER (PARTITION BY dept ORDER BY salary DESC) AS rn
    FROM employees
)
SELECT * FROM ranked WHERE rn = 1;

-- SQL Server: CTEs are NOT materialized — always inlined
-- Snowflake: CTEs may be inlined or materialized based on optimizer
-- BigQuery: CTEs are treated as views — not guaranteed to materialize
```

---

## Key Interview Questions

**Q: What is the difference between a correlated and non-correlated subquery?**
A: A non-correlated subquery runs independently of the outer query — executed once. A correlated subquery references outer query columns and is re-executed for each outer row. Correlated subqueries can be very slow on large tables; rewrite them as JOINs when possible.

**Q: EXISTS vs IN — when do you prefer each?**
A: Use EXISTS when checking row existence (short-circuits at first match, NULL-safe). Use IN for simple lists or when the subquery result is small. EXISTS is generally safer and can be faster for large subquery results. Avoid NOT IN if the subquery can return NULLs — use NOT EXISTS instead.

**Q: What is a recursive CTE and what are its common use cases?**
A: A recursive CTE has an anchor member (base case) joined with UNION ALL to a recursive member that references the CTE itself. Use cases: hierarchical tree traversal (org charts, menus), date spine generation, graph traversal. Each engine has a max recursion depth — watch for it.

**Q: When does PostgreSQL materialize a CTE?**
A: PostgreSQL pre-v12 always materializes CTEs (optimization fence). PostgreSQL v12+ inlines CTEs by default. Use the `MATERIALIZED` keyword to force materialization when you want the CTE computed once regardless of how many times it's referenced.

**Q: CTE vs subquery — which should you prefer?**
A: CTEs for readability when logic is complex or reused multiple times in the query. Subqueries for simple inline expressions. Never repeat a subquery in multiple places — extract it to a CTE. CTE performance is identical to subqueries in most modern engines.

**Q: Can you reference one CTE from another in the same WITH clause?**
A: Yes. CTEs are evaluated in order — later CTEs can reference earlier ones. This allows you to build step-by-step transformation pipelines entirely within a single SQL statement.
