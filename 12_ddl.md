# 12 — Data Definition Language (DDL)

DDL defines and modifies the **structure** of database objects. DDL statements are auto-committed in most databases (no ROLLBACK available).

---

## CREATE TABLE

```sql
-- Full CREATE TABLE with all constraint types:
CREATE TABLE employees (
    employee_id   SERIAL          PRIMARY KEY,
    first_name    VARCHAR(50)     NOT NULL,
    last_name     VARCHAR(50)     NOT NULL,
    email         VARCHAR(150)    UNIQUE NOT NULL,
    department_id INT,
    salary        DECIMAL(10,2)   CHECK (salary > 0),
    hire_date     DATE            NOT NULL DEFAULT CURRENT_DATE,
    status        VARCHAR(20)     NOT NULL DEFAULT 'active'
                                  CHECK (status IN ('active','inactive','on_leave')),
    created_at    TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    updated_at    TIMESTAMPTZ     NOT NULL DEFAULT NOW(),
    FOREIGN KEY (department_id) REFERENCES departments(dept_id)
        ON DELETE SET NULL
        ON UPDATE CASCADE
);

-- IF NOT EXISTS: avoid error if table already exists
CREATE TABLE IF NOT EXISTS employees (...);
```

---

## CREATE TABLE AS SELECT (CTAS)

Creates a new table from a query result. **Does not copy constraints or indexes.**

```sql
-- Create summary table:
CREATE TABLE customer_summary AS
SELECT
    customer_id,
    COUNT(*)    AS order_count,
    SUM(amount) AS total_spent,
    MAX(order_date) AS last_order_date
FROM orders
GROUP BY customer_id;

-- Snowflake: same syntax
-- BigQuery: CREATE TABLE AS SELECT or CREATE OR REPLACE TABLE
-- SQL Server: SELECT * INTO new_table FROM source WHERE 1=0  (empty structure)
-- SQL Server: SELECT * INTO new_table FROM source             (with data)

-- CTAS with no data (just structure):
CREATE TABLE employees_backup AS
SELECT * FROM employees WHERE 1 = 0;  -- false condition = no rows
```

---

## DROP TABLE

```sql
-- Drop a table (irreversible!)
DROP TABLE employees;

-- Safe drop: no error if table doesn't exist
DROP TABLE IF EXISTS employees;

-- CASCADE: also drop dependent objects (views, foreign keys)
DROP TABLE departments CASCADE;

-- BigQuery / Snowflake:
DROP TABLE IF EXISTS my_dataset.my_table;
```

---

## ALTER TABLE ADD COLUMN

```sql
-- Add a single column (goes to the end):
ALTER TABLE employees ADD COLUMN phone VARCHAR(20);

-- Add with default (safe for large tables if default is not evaluated per row):
ALTER TABLE employees ADD COLUMN is_remote BOOLEAN DEFAULT FALSE;

-- Add multiple columns (PostgreSQL):
ALTER TABLE employees
    ADD COLUMN phone VARCHAR(20),
    ADD COLUMN linkedin_url VARCHAR(255);

-- BigQuery: cannot add columns at specific positions — always appended
-- Snowflake: ALTER TABLE t ADD COLUMN c TYPE DEFAULT val
```

---

## ALTER TABLE DROP COLUMN

```sql
-- Drop a column (data lost!)
ALTER TABLE employees DROP COLUMN phone;

-- Safe drop:
ALTER TABLE employees DROP COLUMN IF EXISTS phone;

-- CASCADE: also drop dependent objects
ALTER TABLE employees DROP COLUMN department_id CASCADE;

-- Note: in some databases, dropping a column only marks it as dropped
-- (PostgreSQL: physical space not reclaimed until VACUUM FULL)
```

---

## ALTER TABLE RENAME COLUMN

```sql
-- PostgreSQL:
ALTER TABLE employees RENAME COLUMN phone TO phone_number;

-- SQL Server (uses stored procedure):
EXEC sp_rename 'employees.phone', 'phone_number', 'COLUMN';

-- MySQL 8.0+:
ALTER TABLE employees RENAME COLUMN phone TO phone_number;

-- BigQuery: no RENAME COLUMN — must recreate column
-- Snowflake:
ALTER TABLE employees RENAME COLUMN phone TO phone_number;
```

---

## ALTER TABLE MODIFY COLUMN

Change a column's data type or constraints:

```sql
-- PostgreSQL:
ALTER TABLE employees ALTER COLUMN salary TYPE DECIMAL(15,2);
ALTER TABLE employees ALTER COLUMN salary SET NOT NULL;
ALTER TABLE employees ALTER COLUMN salary DROP NOT NULL;
ALTER TABLE employees ALTER COLUMN status SET DEFAULT 'active';
ALTER TABLE employees ALTER COLUMN status DROP DEFAULT;

-- MySQL:
ALTER TABLE employees MODIFY COLUMN salary DECIMAL(15,2) NOT NULL;

-- SQL Server:
ALTER TABLE employees ALTER COLUMN salary DECIMAL(15,2) NOT NULL;

-- Type change caveats:
-- INT → BIGINT: safe (widening)
-- BIGINT → INT: may fail if values exceed INT range
-- VARCHAR(50) → VARCHAR(100): safe
-- VARCHAR(100) → VARCHAR(50): may fail if existing data exceeds 50
```

---

## RENAME TABLE

```sql
-- PostgreSQL:
ALTER TABLE employees RENAME TO staff;

-- MySQL:
RENAME TABLE employees TO staff;

-- SQL Server:
EXEC sp_rename 'employees', 'staff';

-- Snowflake:
ALTER TABLE employees RENAME TO staff;
```

---

## TRUNCATE TABLE

Removes all rows instantly without logging individual row deletions. Much faster than DELETE.

```sql
-- Remove all rows (cannot be rolled back in most databases):
TRUNCATE TABLE staging_orders;

-- Reset identity/sequence counter:
TRUNCATE TABLE employees RESTART IDENTITY;  -- PostgreSQL

-- CASCADE (truncate dependent tables too):
TRUNCATE TABLE departments CASCADE;

-- vs DELETE FROM table:
-- DELETE: logged per-row, fires triggers, can WHERE filter, rollback-able
-- TRUNCATE: bulk operation, no per-row logging, usually NOT rollback-able,
--           resets sequences (if RESTART IDENTITY), much faster

-- SQL Server: TRUNCATE TABLE employees  (can be in transaction!)
-- BigQuery: TRUNCATE TABLE ds.table_name
```

---

## Constraints Overview

```sql
-- PRIMARY KEY: unique + not null
-- FOREIGN KEY: references another table's PK
-- UNIQUE: unique values in column(s) (nulls usually allowed)
-- NOT NULL: column cannot be NULL
-- CHECK: boolean expression must be true
-- DEFAULT: value used when not specified in INSERT

-- Add constraint after creation:
ALTER TABLE employees ADD CONSTRAINT pk_emp PRIMARY KEY (employee_id);
ALTER TABLE employees ADD CONSTRAINT uq_email UNIQUE (email);
ALTER TABLE employees ADD CONSTRAINT chk_sal CHECK (salary > 0);
ALTER TABLE employees ADD CONSTRAINT fk_dept
    FOREIGN KEY (department_id) REFERENCES departments(dept_id);

-- Drop constraint:
ALTER TABLE employees DROP CONSTRAINT chk_sal;
```

---

## PRIMARY KEY

```sql
-- Single column PK (auto-generate with SERIAL):
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,  -- PostgreSQL: SERIAL = INT + auto-increment
    ...
);

-- SQL Server:
CREATE TABLE orders (
    order_id INT IDENTITY(1,1) PRIMARY KEY,
    ...
);

-- MySQL:
CREATE TABLE orders (
    order_id INT AUTO_INCREMENT PRIMARY KEY,
    ...
);

-- Composite PK (multiple columns):
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT,
    PRIMARY KEY (order_id, product_id)  -- combination is unique
);

-- Natural keys: use business identifiers (risky — they change)
-- Surrogate keys: use synthetic IDs (preferred — stable)
```

---

## FOREIGN KEY

```sql
CREATE TABLE orders (
    order_id    INT PRIMARY KEY,
    customer_id INT NOT NULL,
    FOREIGN KEY (customer_id)
        REFERENCES customers(customer_id)
        ON DELETE CASCADE    -- delete orders when customer deleted
        ON UPDATE CASCADE    -- update customer_id in orders when customer_id changes
);

-- ON DELETE options:
-- CASCADE     : delete child rows automatically
-- SET NULL    : set FK to NULL (column must be nullable)
-- SET DEFAULT : set FK to column's default value
-- RESTRICT    : prevent parent delete if children exist (default)
-- NO ACTION   : like RESTRICT but deferred

-- FK enforcement can be disabled for bulk loading (re-enable after):
-- PostgreSQL:
ALTER TABLE orders DISABLE TRIGGER ALL;  -- disables FK checks via triggers
SET session_replication_role = 'replica';  -- faster: disables all FK checks

-- Snowflake: FKs are defined but NOT enforced (data warehouses rarely enforce FKs)
-- BigQuery: no FK enforcement
```

---

## UNIQUE Constraint

```sql
-- Column-level:
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    email   VARCHAR(150) UNIQUE
);

-- Table-level (composite unique):
CREATE TABLE memberships (
    user_id    INT,
    org_id     INT,
    UNIQUE (user_id, org_id)  -- same user can't join same org twice
);

-- NULL behavior: most databases allow multiple NULLs in UNIQUE columns
-- (NULL ≠ NULL, so two NULLs are considered distinct)
-- SQL Server: only one NULL allowed per UNIQUE column
```

---

## NOT NULL Constraint

```sql
CREATE TABLE employees (
    employee_id INT          NOT NULL,
    name        VARCHAR(100) NOT NULL,
    email       VARCHAR(150) NOT NULL,
    phone       VARCHAR(20)  NULL      -- explicitly nullable (same as no constraint)
);

-- Add NOT NULL (must have no existing NULLs):
ALTER TABLE employees ALTER COLUMN name SET NOT NULL;

-- Remove NOT NULL:
ALTER TABLE employees ALTER COLUMN name DROP NOT NULL;
```

---

## CHECK Constraint

```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY,
    price      DECIMAL(10,2) CHECK (price >= 0),
    discount   DECIMAL(5,2)  CHECK (discount BETWEEN 0 AND 100),
    status     VARCHAR(20)   CHECK (status IN ('active', 'discontinued', 'pending'))
);

-- Cross-column CHECK:
CREATE TABLE events (
    start_date DATE,
    end_date   DATE,
    CHECK (end_date >= start_date)
);

-- Named CHECK constraint:
CREATE TABLE employees (
    salary DECIMAL(10,2),
    CONSTRAINT chk_positive_salary CHECK (salary > 0)
);
```

---

## DEFAULT Constraint

```sql
CREATE TABLE orders (
    order_id    SERIAL PRIMARY KEY,
    status      VARCHAR(20)  DEFAULT 'pending',
    created_at  TIMESTAMPTZ  DEFAULT NOW(),
    is_priority BOOLEAN      DEFAULT FALSE,
    region      VARCHAR(50)  DEFAULT 'US'
);

-- Insert without specifying defaulted columns:
INSERT INTO orders (customer_id, amount) VALUES (1, 100.00);
-- status='pending', created_at=now(), is_priority=FALSE, region='US' are auto-set

-- NULL vs DEFAULT:
INSERT INTO orders (customer_id, amount, status) VALUES (1, 100.00, NULL);
-- This sets status=NULL explicitly (overrides DEFAULT)
```

---

## Identity / Sequence Columns

```sql
-- PostgreSQL: SERIAL (shorthand for integer + sequence)
CREATE TABLE t (id SERIAL PRIMARY KEY);          -- INT with sequence
CREATE TABLE t (id BIGSERIAL PRIMARY KEY);       -- BIGINT with sequence

-- PostgreSQL SQL Standard (v10+):
CREATE TABLE t (id INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY);
CREATE TABLE t (id INT GENERATED BY DEFAULT AS IDENTITY PRIMARY KEY);

-- SQL Server:
CREATE TABLE t (id INT IDENTITY(1, 1) PRIMARY KEY);
-- IDENTITY(seed, increment): start at 1, increment by 1

-- MySQL:
CREATE TABLE t (id INT AUTO_INCREMENT PRIMARY KEY);

-- Snowflake:
CREATE TABLE t (id INT AUTOINCREMENT PRIMARY KEY);
-- or: id INT IDENTITY(1,1) PRIMARY KEY

-- BigQuery: no auto-increment — use GENERATE_UUID() for string keys
```

---

## Schema Evolution

Safe strategies for changing production table schemas:

```sql
-- 1. Adding a nullable column (always safe):
ALTER TABLE orders ADD COLUMN delivery_notes TEXT;

-- 2. Adding a NOT NULL column with a default (safe):
ALTER TABLE orders ADD COLUMN source VARCHAR(50) DEFAULT 'web';
-- Then backfill nulls:
UPDATE orders SET source = 'web' WHERE source IS NULL;
-- Then add NOT NULL constraint:
ALTER TABLE orders ALTER COLUMN source SET NOT NULL;

-- 3. Widening a column (safe): VARCHAR(50) → VARCHAR(100)
ALTER TABLE orders ALTER COLUMN status TYPE VARCHAR(100);

-- 4. Narrowing a column (risky — may fail):
ALTER TABLE orders ALTER COLUMN notes TYPE VARCHAR(100);
-- Fails if any row has > 100 chars

-- 5. Rename column (safe if no hardcoded queries):
ALTER TABLE orders RENAME COLUMN notes TO delivery_notes;

-- 6. Changing type (risky — explicit cast needed):
ALTER TABLE orders ALTER COLUMN amount TYPE BIGINT USING amount::BIGINT;
```

---

## Generated Columns

Computed automatically from other columns. Cannot be inserted directly.

```sql
-- PostgreSQL (v12+):
CREATE TABLE orders (
    quantity    INT,
    unit_price  DECIMAL(10,2),
    total_price DECIMAL(10,2) GENERATED ALWAYS AS (quantity * unit_price) STORED
    -- STORED: computed and stored on disk
    -- VIRTUAL (not yet in PostgreSQL, but in MySQL/SQLite): computed on read
);

-- MySQL 8.0+:
CREATE TABLE orders (
    quantity    INT,
    unit_price  DECIMAL(10,2),
    total_price DECIMAL(10,2) AS (quantity * unit_price) STORED,
    total_price DECIMAL(10,2) AS (quantity * unit_price) VIRTUAL
);

-- SQL Server: computed columns
CREATE TABLE orders (
    quantity    INT,
    unit_price  DECIMAL(10,2),
    total_price AS (quantity * unit_price) PERSISTED  -- PERSISTED = stored on disk
);
```

---

## Key Interview Questions

**Q: What is the difference between DROP TABLE and TRUNCATE TABLE?**
A: DROP TABLE removes the table definition and all its data permanently. TRUNCATE TABLE removes all rows but keeps the table structure. TRUNCATE is much faster than DELETE because it doesn't log individual rows — it deallocates data pages. TRUNCATE is generally not rollback-able (except in SQL Server where it can be in a transaction).

**Q: What happens if you add a NOT NULL column to a large table?**
A: In PostgreSQL, adding NOT NULL without a DEFAULT requires updating every row — which can lock the table. Best practice: add the column as nullable first, backfill with UPDATE, then add the NOT NULL constraint. Or add NOT NULL with a DEFAULT (PostgreSQL 11+ avoids a full table rewrite for constant defaults).

**Q: What is the difference between SERIAL and IDENTITY in PostgreSQL?**
A: SERIAL is a PostgreSQL shorthand that creates a sequence and sets it as the default. IDENTITY (SQL standard, v10+) is more portable — `GENERATED ALWAYS AS IDENTITY` doesn't allow manual inserts unless you use OVERRIDING SYSTEM VALUE.

**Q: What are the ON DELETE options for FOREIGN KEY and when do you use each?**
A: CASCADE (delete children automatically), SET NULL (null out the FK), RESTRICT (prevent parent deletion if children exist), SET DEFAULT (set FK to default value). In data warehouses, FK enforcement is often disabled — CASCADE and RESTRICT matter more in OLTP systems.

**Q: Why do data warehouses like Snowflake and BigQuery not enforce foreign keys?**
A: Enforcing FK constraints at query time requires checking every insert against another table — too expensive for bulk loads of billions of rows. DWHs define FKs for documentation and optimizer hints only. Data quality is enforced in the ETL pipeline instead.
