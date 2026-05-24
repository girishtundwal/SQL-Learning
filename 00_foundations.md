# 00 — SQL Foundations & Database Concepts

---

## What is a Database?

A **database** is an organized collection of structured data stored electronically. A **Database Management System (DBMS)** is software that manages storage, retrieval, and manipulation of that data.

Types of databases:
| Type | Examples | Use Case |
|---|---|---|
| Relational (RDBMS) | PostgreSQL, MySQL, SQL Server | Structured data with relationships |
| Columnar | BigQuery, Redshift, Snowflake | Analytics / OLAP |
| Document | MongoDB, Firestore | Semi-structured / JSON data |
| Key-Value | Redis, DynamoDB | Caching, session storage |
| Graph | Neo4j | Highly connected data |

---

## Relational Database Concepts

A **relational database** organizes data into **tables** (relations). Tables are related to each other through **keys**. The relational model was introduced by Edgar Codd in 1970.

Key principles:
- Data is stored in rows and columns (tabular format)
- Relationships between tables are expressed via foreign keys
- SQL (Structured Query Language) is used to query and manipulate data
- The schema enforces data integrity via constraints

---

## Tables, Rows, Columns

```sql
-- A table is a 2D structure
-- Columns = attributes (what you measure)
-- Rows = records (individual instances)

CREATE TABLE employees (
    employee_id   INT,         -- column
    first_name    VARCHAR(50), -- column
    department    VARCHAR(50), -- column
    salary        DECIMAL(10,2)
);

-- Each row is one employee:
-- (1, 'Alice', 'Engineering', 95000.00)
-- (2, 'Bob',   'Marketing',  72000.00)
```

- **Column** (field/attribute): defines the data type and meaning
- **Row** (record/tuple): one complete data entry
- **Cell**: the intersection of one row and one column

---

## Schemas

A **schema** is a namespace that contains database objects (tables, views, functions). Think of it as a folder inside a database.

```sql
-- Create a schema
CREATE SCHEMA analytics;

-- Create a table inside it
CREATE TABLE analytics.daily_revenue (
    report_date DATE,
    revenue     DECIMAL(15,2)
);

-- Query it
SELECT * FROM analytics.daily_revenue;
```

In data warehouses:
- **Snowflake**: `database.schema.table`
- **BigQuery**: `project.dataset.table`
- **Redshift**: `database.schema.table`

---

## Primary Key vs Foreign Key

**Primary Key (PK)**: uniquely identifies each row in a table. Cannot be NULL, must be unique.

**Foreign Key (FK)**: references the primary key of another table. Enforces referential integrity.

```sql
CREATE TABLE customers (
    customer_id   SERIAL PRIMARY KEY,  -- PK: unique, not null
    name          VARCHAR(100) NOT NULL,
    email         VARCHAR(100) UNIQUE
);

CREATE TABLE orders (
    order_id      SERIAL PRIMARY KEY,
    customer_id   INT NOT NULL,
    order_date    DATE,
    total         DECIMAL(10,2),
    FOREIGN KEY (customer_id) REFERENCES customers(customer_id)
    -- FK: every order must belong to a valid customer
);
```

**Composite PK**: multiple columns together form the unique key.

```sql
CREATE TABLE order_items (
    order_id    INT,
    product_id  INT,
    quantity    INT,
    PRIMARY KEY (order_id, product_id)  -- composite PK
);
```

---

## OLTP vs OLAP

| Aspect | OLTP | OLAP |
|---|---|---|
| Full name | Online Transaction Processing | Online Analytical Processing |
| Purpose | Day-to-day operations | Analytics, reporting |
| Query type | Simple, short, point lookups | Complex, long, aggregations |
| Data volume | Thousands of rows per query | Millions–billions of rows |
| Schema | Normalized (3NF) | Denormalized (star/snowflake) |
| Examples | MySQL, PostgreSQL (app DB) | Snowflake, BigQuery, Redshift |
| Optimized for | Write throughput | Read throughput |
| Indexes | Many indexes | Few indexes, sort/cluster keys |

```sql
-- OLTP: Look up one order
SELECT * FROM orders WHERE order_id = 12345;

-- OLAP: Aggregate millions of orders
SELECT
    DATE_TRUNC('month', order_date) AS month,
    SUM(total) AS revenue,
    COUNT(*) AS order_count
FROM orders
GROUP BY 1
ORDER BY 1;
```

---

## Row Store vs Column Store

**Row Store** (heap tables): stores all columns of a row together on disk.
- Good for: reading full rows (OLTP)
- Bad for: aggregating single columns across many rows

**Column Store** (columnar): stores each column separately.
- Good for: analytics (read only 2–3 columns out of 100)
- Excellent compression (same-type data in a column compresses well)
- Bad for: row-level updates

```
Row Store (PostgreSQL heap):
[id=1, name='Alice', dept='Eng', salary=95000]
[id=2, name='Bob',   dept='Mkt', salary=72000]

Column Store (Redshift, BigQuery, Snowflake):
id:     [1, 2, 3, ...]
name:   ['Alice', 'Bob', 'Carol', ...]
dept:   ['Eng', 'Mkt', 'Eng', ...]
salary: [95000, 72000, 88000, ...]
```

When you run `SELECT AVG(salary) FROM employees`, a column store reads only the `salary` column. A row store reads every row entirely.

---

## SQL Execution Lifecycle

When you submit a SQL query, the engine does this:

```
1. Parse       → Tokenize SQL, build AST (abstract syntax tree)
2. Bind        → Resolve table/column names, check permissions
3. Optimize    → Cost-based optimizer picks the best plan
4. Execute     → Physical plan runs (scans, joins, aggregations)
5. Return      → Results sent to client
```

The **Query Optimizer** is the most critical step. It considers:
- Table statistics (row counts, data distribution)
- Available indexes
- Join order (which table to scan first)
- Join algorithm (hash join vs nested loop vs merge join)

---

## Relational Algebra Basics

SQL is built on relational algebra. Key operations:

| Operation | SQL Equivalent | Description |
|---|---|---|
| Selection (σ) | WHERE | Filter rows |
| Projection (π) | SELECT cols | Select specific columns |
| Join (⋈) | JOIN | Combine tables |
| Union (∪) | UNION | Combine rows |
| Difference (−) | EXCEPT | Rows in A not in B |
| Intersection (∩) | INTERSECT | Rows in both |
| Cartesian Product (×) | CROSS JOIN | All combinations |
| Rename (ρ) | AS | Alias |

---

## Data Warehouse Basics

A **Data Warehouse (DWH)** is a centralized repository of integrated data from multiple sources, optimized for analytics.

Key characteristics:
- **Subject-oriented**: organized around business subjects (sales, customers)
- **Integrated**: data from multiple source systems (CRM, ERP, web)
- **Non-volatile**: historical data is not deleted
- **Time-variant**: data is timestamped and historical

```
Source Systems → ETL/ELT → Data Warehouse → BI Tools
  (OLTP DBs)                (Snowflake/BQ)   (Tableau/Looker)
```

---

## Data Lake vs Warehouse vs Lakehouse

| Aspect | Data Lake | Data Warehouse | Lakehouse |
|---|---|---|---|
| Data format | Raw (any format) | Structured (tables) | Structured on raw storage |
| Schema | Schema-on-read | Schema-on-write | Schema-on-read + governance |
| Storage | Cheap (S3, GCS) | Expensive | Cheap (S3 + table format) |
| Query speed | Slow (raw scan) | Fast (optimized) | Fast (Delta/Iceberg) |
| Use cases | ML, exploration | BI, reporting | Both |
| Examples | S3 + Spark | Snowflake, Redshift | Databricks, Apache Iceberg |

**Lakehouse** = open table formats (Delta Lake, Apache Iceberg, Apache Hudi) that bring warehouse-like features (ACID, schema enforcement, time travel) directly on cheap object storage.

---

## CAP Theorem Basics

The **CAP Theorem** states that a distributed system can guarantee at most **2 of 3** properties:

- **C**onsistency: every read gets the most recent write
- **A**vailability: every request gets a response (may not be latest)
- **P**artition Tolerance: system works despite network failures

Since network partitions are unavoidable in distributed systems, you choose between **CP** or **AP**:

| Choice | Behavior | Examples |
|---|---|---|
| CP | Consistent but may reject requests | HBase, Zookeeper |
| AP | Always available but may return stale data | DynamoDB (eventual), Cassandra |
| CA | Not possible in practice for distributed systems | Single-node RDBMS |

For data engineering: most DWH systems (Snowflake, BigQuery) are **CP** — they sacrifice availability under failure to ensure consistency.

---

## Cost-Based Optimizer Basics

A **Cost-Based Optimizer (CBO)** estimates the cost (CPU, I/O, memory) of different query execution plans and picks the cheapest one.

How it works:
1. Generates multiple candidate plans
2. Uses **table statistics** (row count, distinct values, histograms) to estimate cost of each plan
3. Picks the plan with the lowest estimated cost

```sql
-- PostgreSQL: update statistics so CBO has fresh data
ANALYZE employees;

-- View what the optimizer chose
EXPLAIN SELECT * FROM employees WHERE salary > 80000;
```

**Key insight**: If statistics are stale, the optimizer may make bad choices. Always run `ANALYZE` (PostgreSQL) or `COMPUTE STATISTICS` (Spark/Hive) after loading large data.

---

## Fact vs Dimension Tables

**Fact Table**: contains measurable events/transactions. Has many rows. Contains foreign keys to dimensions + numeric measures.

**Dimension Table**: contains descriptive attributes about entities. Fewer rows, more columns. Referenced by fact tables.

```sql
-- Fact table: one row per sale transaction
CREATE TABLE fact_sales (
    sale_id       BIGINT,
    date_key      INT,         -- FK to dim_date
    product_key   INT,         -- FK to dim_product
    customer_key  INT,         -- FK to dim_customer
    quantity      INT,         -- measure
    revenue       DECIMAL(12,2) -- measure
);

-- Dimension table: one row per product
CREATE TABLE dim_product (
    product_key   INT PRIMARY KEY,  -- surrogate key
    product_id    VARCHAR(20),      -- natural/business key
    product_name  VARCHAR(200),
    category      VARCHAR(100),
    brand         VARCHAR(100)
);
```

---

## Star vs Snowflake Schema Overview

**Star Schema**: fact table surrounded by denormalized dimension tables. Simple joins, faster queries.

```
           dim_date
              |
dim_customer—fact_sales—dim_product
              |
           dim_store
```

**Snowflake Schema**: dimension tables are normalized into sub-dimensions. More joins, saves storage.

```
dim_category
     |
dim_product—fact_sales—dim_customer—dim_city—dim_country
```

**Rule of thumb**: Use star schema for analytics (simpler queries, faster). Use snowflake if storage is a concern or dimensions change frequently.

---

## Query Execution Order

SQL is **written** in one order but **executed** in a different logical order:

```sql
-- Written order:
SELECT   department, AVG(salary) AS avg_sal   -- 6
FROM     employees                             -- 1
JOIN     departments USING (dept_id)           -- 2
WHERE    hire_date >= '2020-01-01'             -- 3
GROUP BY department                            -- 4
HAVING   AVG(salary) > 70000                  -- 5
ORDER BY avg_sal DESC                          -- 7
LIMIT    10;                                   -- 8
```

**Logical execution order**:
1. `FROM` — identify source tables
2. `JOIN` — combine tables
3. `WHERE` — filter rows (before aggregation)
4. `GROUP BY` — group remaining rows
5. `HAVING` — filter groups (after aggregation)
6. `SELECT` — compute output columns
7. `ORDER BY` — sort results
8. `LIMIT` — restrict output count

**Critical implication**: You cannot use a `SELECT` alias in `WHERE` because `WHERE` runs before `SELECT`.

```sql
-- WRONG:
SELECT salary * 1.1 AS new_salary FROM employees WHERE new_salary > 100000;

-- CORRECT:
SELECT salary * 1.1 AS new_salary FROM employees WHERE salary * 1.1 > 100000;
-- or use a subquery / CTE
```

---

## ACID Overview

**ACID** defines properties that guarantee database transactions are processed reliably.

| Property | Meaning | Example |
|---|---|---|
| **A**tomicity | All operations in a transaction succeed or all fail | Bank transfer: debit + credit both happen, or neither |
| **C**onsistency | Transaction brings DB from one valid state to another | Account balance can't go negative if a constraint exists |
| **I**solation | Concurrent transactions don't interfere | Two users booking the last seat see independent state |
| **D**urability | Committed data survives crashes | Power loss after COMMIT doesn't lose the data |

```sql
-- ACID example: bank transfer
BEGIN;
  UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
  UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;  -- both updates become permanent atomically

-- If the second UPDATE fails, ROLLBACK happens automatically
-- Neither balance changes — Atomicity guaranteed
```

---

## Key Interview Questions

**Q: What is the difference between OLTP and OLAP?**
A: OLTP handles real-time transactional workloads (inserts/updates of individual rows), uses normalized schemas, and is optimized for write throughput. OLAP handles analytical queries aggregating millions of rows, uses denormalized schemas (star/snowflake), and is optimized for read throughput with columnar storage.

**Q: What is a data lakehouse?**
A: A lakehouse combines cheap object storage (S3/GCS) with table formats like Delta Lake or Apache Iceberg that add ACID transactions, schema enforcement, and time travel on top of raw files — giving you warehouse-like features at data lake costs.

**Q: What is the logical execution order of SQL?**
A: FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → ORDER BY → LIMIT. This matters because you can't reference SELECT aliases in WHERE.

**Q: What is the difference between a fact table and a dimension table?**
A: A fact table stores measurable events (sales, clicks) with foreign keys to dimensions and numeric measures. A dimension table stores descriptive context (product details, customer info) with fewer rows but many descriptive columns.

**Q: What is the CAP theorem and does it affect data warehouses?**
A: CAP says distributed systems can guarantee at most 2 of: Consistency, Availability, and Partition Tolerance. Cloud DWHs like Snowflake and BigQuery prioritize Consistency + Partition Tolerance — they may be briefly unavailable under failure rather than serve stale results.

**Q: What does a cost-based optimizer do?**
A: It generates multiple candidate execution plans, estimates the cost of each using table statistics (row counts, cardinality, histograms), and selects the cheapest plan. Stale statistics lead to bad plan choices — always run ANALYZE after bulk loads.
