# 13 — Data Manipulation Language (DML)

DML modifies data within tables. Unlike DDL, DML statements can be wrapped in transactions and rolled back.

---

## INSERT INTO VALUES

```sql
-- Single row:
INSERT INTO employees (first_name, last_name, department, salary)
VALUES ('Alice', 'Smith', 'Engineering', 95000);

-- Multiple rows (one INSERT):
INSERT INTO employees (first_name, last_name, department, salary)
VALUES
    ('Bob',   'Jones',  'Marketing',   72000),
    ('Carol', 'White',  'Engineering', 88000),
    ('David', 'Brown',  'Sales',       65000);

-- Omitting column list (must supply ALL columns in order):
INSERT INTO employees VALUES (5, 'Eve', 'Davis', 'Marketing', NULL, NULL, NOW());

-- PostgreSQL: INSERT ... RETURNING (get back the generated ID):
INSERT INTO employees (first_name, last_name, department)
VALUES ('Frank', 'Miller', 'Engineering')
RETURNING employee_id, created_at;
```

---

## INSERT INTO SELECT

Insert the result of a SELECT query into a table.

```sql
-- Copy rows from one table to another:
INSERT INTO employees_archive (employee_id, name, department, salary)
SELECT employee_id, name, department, salary
FROM employees
WHERE status = 'inactive';

-- Insert with transformations:
INSERT INTO customer_summary (customer_id, total_orders, total_spent)
SELECT
    customer_id,
    COUNT(*)       AS total_orders,
    SUM(amount)    AS total_spent
FROM orders
GROUP BY customer_id;

-- Columns must be compatible (same count, compatible types)
```

---

## UPDATE

```sql
-- Update all rows (rare — usually filter with WHERE)
UPDATE employees SET salary = salary * 1.05;

-- Update with WHERE:
UPDATE employees
SET
    salary     = salary * 1.10,
    updated_at = NOW()
WHERE department = 'Engineering';

-- Update multiple columns:
UPDATE employees
SET
    status     = 'inactive',
    end_date   = CURRENT_DATE,
    updated_at = NOW()
WHERE employee_id = 42;
```

---

## UPDATE with JOIN

Update rows based on data from another table:

```sql
-- PostgreSQL: UPDATE ... FROM
UPDATE employees e
SET salary = e.salary * d.raise_multiplier
FROM department_raises d
WHERE e.department = d.department;

-- SQL Server: UPDATE ... JOIN
UPDATE e
SET e.salary = e.salary * d.raise_multiplier
FROM employees e
JOIN department_raises d ON e.department = d.department;

-- MySQL: UPDATE ... JOIN
UPDATE employees e
JOIN department_raises d ON e.department = d.department
SET e.salary = e.salary * d.raise_multiplier;

-- BigQuery: UPDATE ... FROM
UPDATE employees e
SET salary = e.salary * d.raise_multiplier
FROM department_raises d
WHERE e.department = d.department;
```

---

## DELETE

```sql
-- Delete all rows (use TRUNCATE for this instead — faster):
DELETE FROM staging_table;

-- Delete with WHERE (the usual case):
DELETE FROM employees WHERE status = 'inactive';
DELETE FROM orders    WHERE order_date < '2020-01-01';

-- Delete by ID:
DELETE FROM employees WHERE employee_id = 42;

-- PostgreSQL: DELETE ... RETURNING (see what was deleted):
DELETE FROM employees WHERE status = 'inactive'
RETURNING employee_id, name;
```

---

## DELETE with JOIN

```sql
-- PostgreSQL: DELETE ... USING (acts like FROM in UPDATE)
DELETE FROM orders o
USING customers c
WHERE o.customer_id = c.customer_id
  AND c.is_fraud = TRUE;

-- SQL Server: DELETE ... JOIN
DELETE o
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.is_fraud = TRUE;

-- MySQL:
DELETE o FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
WHERE c.is_fraud = TRUE;

-- BigQuery: DELETE ... WHERE (no DELETE with JOIN — use subquery):
DELETE FROM orders
WHERE customer_id IN (
    SELECT customer_id FROM customers WHERE is_fraud = TRUE
);
```

---

## MERGE / UPSERT

The most important DML pattern for data engineering. Performs INSERT, UPDATE, and optionally DELETE in a single atomic statement based on whether source rows match target rows.

```sql
-- Standard SQL MERGE (PostgreSQL 15+, SQL Server, Snowflake, BigQuery):
MERGE INTO target_table AS t
USING source_table AS s
ON t.id = s.id                            -- join condition

WHEN MATCHED AND t.updated_at < s.updated_at THEN
    UPDATE SET
        t.name       = s.name,
        t.status     = s.status,
        t.updated_at = s.updated_at

WHEN NOT MATCHED THEN
    INSERT (id, name, status, created_at, updated_at)
    VALUES (s.id, s.name, s.status, NOW(), s.updated_at)

WHEN NOT MATCHED BY SOURCE THEN
    DELETE;  -- delete target rows not present in source (SQL Server/Snowflake)
```

---

## MERGE Matched Clauses

You can have multiple WHEN MATCHED clauses with different conditions:

```sql
MERGE INTO employees AS t
USING employee_updates AS s
ON t.employee_id = s.employee_id

-- Update salary only if it changed
WHEN MATCHED AND t.salary <> s.salary THEN
    UPDATE SET
        t.salary     = s.salary,
        t.updated_at = NOW()

-- Reactivate inactive employees
WHEN MATCHED AND t.status = 'inactive' AND s.status = 'active' THEN
    UPDATE SET
        t.status     = 'active',
        t.end_date   = NULL,
        t.updated_at = NOW();
```

---

## MERGE Not Matched Clauses

```sql
MERGE INTO dim_customer AS t
USING staging_customers AS s
ON t.customer_id = s.customer_id

WHEN NOT MATCHED THEN
    INSERT (customer_id, name, email, created_at, is_current)
    VALUES (s.customer_id, s.name, s.email, NOW(), TRUE)

WHEN NOT MATCHED BY SOURCE AND t.is_current = TRUE THEN
    UPDATE SET t.is_current = FALSE, t.expired_at = NOW();
    -- SCD Type 2: close old records not in the source anymore
```

---

## Soft Deletes vs Hard Deletes

```sql
-- HARD DELETE: row is physically removed (lost forever)
DELETE FROM orders WHERE order_id = 123;

-- SOFT DELETE: mark row as deleted, keep data for audit/recovery
ALTER TABLE orders ADD COLUMN is_deleted BOOLEAN DEFAULT FALSE;
ALTER TABLE orders ADD COLUMN deleted_at TIMESTAMPTZ;

UPDATE orders
SET is_deleted = TRUE, deleted_at = NOW()
WHERE order_id = 123;

-- Queries must exclude soft-deleted rows:
SELECT * FROM orders WHERE is_deleted = FALSE;
-- Or: WHERE is_deleted IS NOT TRUE
-- Or: WHERE deleted_at IS NULL

-- Use soft deletes when:
-- 1. Data needs audit trail
-- 2. Undo delete capability needed
-- 3. Regulatory compliance requires data retention

-- Pattern: create a view that filters deleted rows
CREATE VIEW active_orders AS
SELECT * FROM orders WHERE is_deleted = FALSE;
```

---

## Idempotent DML Concepts

An **idempotent** operation produces the same result whether run once or multiple times.

```sql
-- NON-idempotent INSERT (fails or duplicates on second run):
INSERT INTO employees (employee_id, name) VALUES (1, 'Alice');

-- IDEMPOTENT patterns:

-- 1. INSERT ... ON CONFLICT DO NOTHING (PostgreSQL, SQLite):
INSERT INTO employees (employee_id, name)
VALUES (1, 'Alice')
ON CONFLICT (employee_id) DO NOTHING;

-- 2. INSERT ... ON CONFLICT DO UPDATE (PostgreSQL UPSERT):
INSERT INTO employees (employee_id, name, salary)
VALUES (1, 'Alice', 95000)
ON CONFLICT (employee_id) DO UPDATE SET
    name   = EXCLUDED.name,
    salary = EXCLUDED.salary,
    updated_at = NOW();
-- EXCLUDED refers to the row that would have been inserted

-- 3. INSERT OR IGNORE (SQLite, MySQL):
INSERT OR IGNORE INTO employees (employee_id, name) VALUES (1, 'Alice');

-- 4. REPLACE INTO (MySQL): deletes then re-inserts
REPLACE INTO employees (employee_id, name, salary) VALUES (1, 'Alice', 95000);

-- 5. SQL Server: MERGE (as above)
-- 6. BigQuery: MERGE INTO (as above)

-- Snowflake UPSERT shorthand:
-- No INSERT ON CONFLICT, use MERGE instead
```

---

## INSERT ON CONFLICT Patterns Across Dialects

```sql
-- PostgreSQL 9.5+:
-- ON CONFLICT DO NOTHING:
INSERT INTO orders (order_id, amount) VALUES (101, 500)
ON CONFLICT (order_id) DO NOTHING;

-- ON CONFLICT DO UPDATE (upsert):
INSERT INTO orders (order_id, customer_id, amount, updated_at)
VALUES (101, 5, 600, NOW())
ON CONFLICT (order_id) DO UPDATE SET
    amount     = EXCLUDED.amount,
    updated_at = EXCLUDED.updated_at
WHERE orders.updated_at < EXCLUDED.updated_at;  -- only update if newer

-- MySQL 5.7+: INSERT ... ON DUPLICATE KEY UPDATE
INSERT INTO orders (order_id, amount) VALUES (101, 600)
ON DUPLICATE KEY UPDATE amount = VALUES(amount);

-- SQL Server: no INSERT ON CONFLICT — use MERGE
-- BigQuery: no INSERT ON CONFLICT — use MERGE
-- Snowflake: no INSERT ON CONFLICT — use MERGE
```

---

## Key Interview Questions

**Q: What is the difference between TRUNCATE and DELETE?**
A: DELETE removes rows one by one with full logging — slow, fires triggers, can be filtered with WHERE, is rollback-able. TRUNCATE deallocates data pages — extremely fast, no per-row logging, no triggers, no WHERE filter, generally not rollback-able (except SQL Server). Use TRUNCATE to empty large staging tables.

**Q: What is a MERGE statement and what problems does it solve?**
A: MERGE combines INSERT, UPDATE, and DELETE into a single atomic statement. It solves the "upsert" problem — inserting new rows and updating existing ones based on a match condition. Critical for SCD Type 2, incremental loads, and deduplication. Without MERGE you'd need multiple separate DML statements with race condition risks.

**Q: What is idempotent DML and why does it matter in data engineering?**
A: An idempotent operation produces the same result whether run once or multiple times. Idempotent pipelines are safe to retry on failure. Techniques: INSERT ON CONFLICT DO NOTHING, MERGE with full match logic, INSERT OVERWRITE for partition replacement. Never design pipelines that can create duplicates on replay.

**Q: What is the difference between a soft delete and a hard delete?**
A: A hard delete permanently removes the row. A soft delete marks the row as deleted (is_deleted=TRUE, deleted_at=timestamp) but keeps it in the table. Use soft deletes for audit trails, undo capability, and regulatory compliance. Ensure all queries filter `WHERE is_deleted = FALSE`.

**Q: How does EXCLUDED work in PostgreSQL's ON CONFLICT DO UPDATE?**
A: `EXCLUDED` is a pseudo-table that refers to the row proposed for insertion that was rejected due to the conflict. `EXCLUDED.column` gives you the value from the INSERT that conflicted. It lets you use the incoming values in the UPDATE portion of the upsert.

**Q: How do you UPDATE rows in one table based on data from another table in PostgreSQL?**
A: Use `UPDATE ... FROM` (PostgreSQL) — `UPDATE target t SET col = s.col FROM source s WHERE t.id = s.id`. Unlike SQL Server's `UPDATE ... JOIN`, PostgreSQL separates the source tables into the FROM clause.
