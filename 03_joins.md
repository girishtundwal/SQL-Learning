# 03 — SQL Joins

---

## Sample Data Setup

```sql
CREATE TABLE customers (
    customer_id   INT PRIMARY KEY,
    name          VARCHAR(100),
    city          VARCHAR(50),
    segment       VARCHAR(50)
);

CREATE TABLE orders (
    order_id      INT PRIMARY KEY,
    customer_id   INT,
    product_id    INT,
    amount        DECIMAL(10,2),
    order_date    DATE,
    status        VARCHAR(20)
);

CREATE TABLE products (
    product_id    INT PRIMARY KEY,
    product_name  VARCHAR(100),
    category      VARCHAR(50),
    price         DECIMAL(10,2)
);

INSERT INTO customers VALUES
(1, 'Alice',   'New York',  'Enterprise'),
(2, 'Bob',     'Chicago',   'SMB'),
(3, 'Carol',   'Austin',    'Enterprise'),
(4, 'David',   'Miami',     'SMB'),
(5, 'Eve',     'Seattle',   'Consumer');   -- no orders

INSERT INTO orders VALUES
(101, 1, 10, 1200.00, '2024-01-05', 'completed'),
(102, 2, 11, 800.00,  '2024-01-12', 'completed'),
(103, 1, 12, 450.00,  '2024-02-01', 'returned'),
(104, 3, 10, 250.00,  '2024-02-14', 'completed'),
(105, 6, 13, 600.00,  '2024-03-01', 'pending');   -- customer_id=6 doesn't exist

INSERT INTO products VALUES
(10, 'Laptop',   'Electronics', 1200.00),
(11, 'Phone',    'Electronics', 800.00),
(12, 'Desk',     'Furniture',   450.00),
(13, 'Tablet',   'Electronics', 600.00),
(14, 'Monitor',  'Electronics', 350.00);   -- no orders
```

---

## INNER JOIN

Returns only rows where the join condition is TRUE in **both** tables.

```sql
SELECT
    c.name,
    o.order_id,
    o.amount
FROM customers c
INNER JOIN orders o ON c.customer_id = o.customer_id;

-- Result: Alice (2 rows), Bob (1 row), Carol (1 row)
-- Eve (customer_id=5) excluded — no orders
-- Order 105 (customer_id=6) excluded — no matching customer
```

---

## LEFT JOIN

Returns all rows from the **left** table, plus matching rows from the right. Non-matching right rows get NULL.

```sql
SELECT
    c.name,
    o.order_id,
    o.amount
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id;

-- Eve appears with NULL for order_id and amount
-- Order 105 still excluded (left table is customers, not orders)

-- Classic use: find customers with NO orders
SELECT c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;
-- Returns: Eve
```

---

## RIGHT JOIN

Returns all rows from the **right** table plus matching left rows. Rarely used — just swap table order and use LEFT JOIN.

```sql
-- Right join: all orders including those with no matching customer
SELECT
    c.name,
    o.order_id,
    o.amount
FROM customers c
RIGHT JOIN orders o ON c.customer_id = o.customer_id;

-- Order 105 (customer_id=6) appears with NULL for c.name
-- Equivalent LEFT JOIN (preferred):
SELECT c.name, o.order_id, o.amount
FROM orders o
LEFT JOIN customers c ON o.customer_id = c.customer_id;
```

---

## FULL OUTER JOIN

Returns all rows from **both** tables. NULLs fill non-matching sides.

```sql
SELECT
    c.customer_id,
    c.name,
    o.order_id,
    o.amount
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;

-- Eve: appears with NULL order data
-- Order 105: appears with NULL customer data

-- Use case: reconciliation — find unmatched records on either side
SELECT
    COALESCE(c.customer_id, o.customer_id) AS id,
    c.name,
    o.order_id,
    CASE
        WHEN c.customer_id IS NULL THEN 'Orphan Order'
        WHEN o.order_id    IS NULL THEN 'No Orders'
        ELSE 'Matched'
    END AS status
FROM customers c
FULL OUTER JOIN orders o ON c.customer_id = o.customer_id;
```

---

## SELF JOIN

A table joined to itself. Requires table aliases.

```sql
-- Find employees and their managers (from the same table)
CREATE TABLE employees (
    employee_id INT,
    name        VARCHAR(50),
    manager_id  INT
);
INSERT INTO employees VALUES (1,'Alice',NULL),(2,'Bob',1),(3,'Carol',1),(4,'Dave',2);

SELECT
    e.name      AS employee,
    m.name      AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.employee_id;
-- Alice → NULL (no manager)
-- Bob → Alice, Carol → Alice, Dave → Bob
```

---

## CROSS JOIN

Returns the **Cartesian product** — every combination of rows from both tables. No join condition.

```sql
-- Generate all combinations of sizes and colors
SELECT sizes.size, colors.color
FROM (VALUES ('S'),('M'),('L')) AS sizes(size)
CROSS JOIN (VALUES ('Red'),('Blue'),('Green')) AS colors(color);
-- Returns 9 rows (3 × 3)

-- Real use: generate a date × region grid
SELECT d.report_date, r.region
FROM dim_dates d
CROSS JOIN (SELECT DISTINCT region FROM orders) r;
```

---

## NATURAL JOIN

Automatically joins on columns with the **same name**. Avoid in production — fragile.

```sql
-- Joins on all columns with matching names (here: customer_id)
SELECT * FROM customers NATURAL JOIN orders;

-- Dangerous: if someone adds a column 'status' to customers,
-- the join condition changes silently
-- Always prefer explicit JOIN ... ON
```

---

## LATERAL JOIN / CROSS JOIN LATERAL

`LATERAL` lets a subquery reference columns from the preceding table in the FROM clause. Enables per-row correlated subqueries that are set-returning.

```sql
-- PostgreSQL: for each customer, get their last 2 orders
SELECT
    c.name,
    recent.order_id,
    recent.amount
FROM customers c
CROSS JOIN LATERAL (
    SELECT order_id, amount
    FROM orders o
    WHERE o.customer_id = c.customer_id  -- references c from outer
    ORDER BY order_date DESC
    LIMIT 2
) recent;

-- BigQuery equivalent: use UNNEST or subquery
-- Snowflake: use LATERAL + flatten
```

---

## Joining on Multiple Conditions

```sql
-- Join on two columns
SELECT *
FROM orders o
JOIN shipments s ON o.order_id = s.order_id AND o.warehouse_id = s.warehouse_id;

-- Join with additional filter
SELECT *
FROM customers c
JOIN orders o ON c.customer_id = o.customer_id AND o.status = 'completed';
-- Note: putting filter in ON vs WHERE has different behavior for outer joins
-- In LEFT JOIN: ON filter removes non-matching rows from right BEFORE joining
--               WHERE filter removes rows AFTER the join (may eliminate NULLs from left)
```

---

## Joining More than 2 Tables

```sql
-- Join customers + orders + products
SELECT
    c.name      AS customer,
    p.product_name,
    p.category,
    o.amount,
    o.order_date
FROM customers c
JOIN orders   o ON c.customer_id = o.customer_id
JOIN products p ON o.product_id  = p.product_id
WHERE c.segment = 'Enterprise';
```

---

## Non-Equi Joins

Join condition uses inequality operators instead of `=`.

```sql
-- Price tiers table
CREATE TABLE price_tiers (
    tier_name  VARCHAR(20),
    min_amount DECIMAL(10,2),
    max_amount DECIMAL(10,2)
);
INSERT INTO price_tiers VALUES
('Low', 0, 299.99), ('Mid', 300, 799.99), ('High', 800, 9999.99);

SELECT o.order_id, o.amount, pt.tier_name
FROM orders o
JOIN price_tiers pt ON o.amount BETWEEN pt.min_amount AND pt.max_amount;

-- Self-join non-equi: find all pairs of products in same category
SELECT a.product_name, b.product_name
FROM products a
JOIN products b ON a.category = b.category AND a.product_id < b.product_id;
```

---

## Semi Join Pattern (EXISTS / IN)

A **semi join** returns rows from one table based on matching rows in another, but doesn't return columns from the second table.

```sql
-- EXISTS (preferred — short-circuits at first match)
SELECT c.name
FROM customers c
WHERE EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- IN (equivalent for this case, but avoid with NULLs)
SELECT c.name
FROM customers c
WHERE c.customer_id IN (SELECT customer_id FROM orders);

-- EXISTS vs IN performance:
-- EXISTS short-circuits: stops as soon as one match is found
-- IN may scan entire subquery result
-- Prefer EXISTS for correlated checks
```

---

## Anti Join Pattern

Returns rows from one table where NO matching row exists in the other.

```sql
-- Customers with NO orders (anti join)
-- Method 1: LEFT JOIN + IS NULL (most common)
SELECT c.name
FROM customers c
LEFT JOIN orders o ON c.customer_id = o.customer_id
WHERE o.order_id IS NULL;

-- Method 2: NOT EXISTS (clearest intent)
SELECT c.name
FROM customers c
WHERE NOT EXISTS (
    SELECT 1 FROM orders o WHERE o.customer_id = c.customer_id
);

-- Method 3: NOT IN (DANGEROUS if subquery can return NULL)
SELECT c.name
FROM customers c
WHERE c.customer_id NOT IN (
    SELECT customer_id FROM orders WHERE customer_id IS NOT NULL
);
```

---

## Join Cardinality

How many rows result from a join depends on the relationship:

| Relationship | Result |
|---|---|
| 1:1 | Same row count as input |
| 1:many | Multiplied (fan-out) |
| many:many | Explosive growth |

```sql
-- 1-to-many: each customer can have many orders
-- Result has MORE rows than customers table

-- Detect cardinality mismatch:
SELECT customer_id, COUNT(*) as cnt
FROM orders
GROUP BY customer_id
HAVING COUNT(*) > 1;
-- Customers with multiple orders would cause fan-out
```

---

## One-to-One vs One-to-Many vs Many-to-Many

```sql
-- 1:1 — user and user_profile (same PK)
-- 1:many — customer to orders (one customer, many orders)
-- many:many — students to courses — requires a bridge/junction table

CREATE TABLE student_courses (
    student_id INT,
    course_id  INT,
    enrolled_at DATE,
    PRIMARY KEY (student_id, course_id)  -- composite PK in bridge table
);
-- Many students can take many courses
```

---

## Join Explosion

Joining two many-sided tables multiplies rows uncontrollably.

```sql
-- orders has 3 rows for customer_id=1
-- promotions has 2 rows for customer_id=1
-- JOIN produces 3 × 2 = 6 rows for customer_id=1 — EXPLOSION!

SELECT c.customer_id, o.order_id, p.promo_code
FROM customers c
JOIN orders o     ON c.customer_id = o.customer_id
JOIN promotions p ON c.customer_id = p.customer_id;
-- Row count = customers × avg_orders_per_customer × avg_promos_per_customer

-- Fix: aggregate first, then join
WITH order_counts AS (
    SELECT customer_id, COUNT(*) AS order_count FROM orders GROUP BY customer_id
),
promo_counts AS (
    SELECT customer_id, COUNT(*) AS promo_count FROM promotions GROUP BY customer_id
)
SELECT c.customer_id, oc.order_count, pc.promo_count
FROM customers c
LEFT JOIN order_counts oc ON c.customer_id = oc.customer_id
LEFT JOIN promo_counts pc ON c.customer_id = pc.customer_id;
```

---

## Broadcast Joins

Used in distributed query engines (BigQuery, Spark, Snowflake). A small table is **broadcast** (copied) to all nodes so each node can join locally without network shuffle.

```sql
-- Spark SQL hint
SELECT /*+ BROADCAST(small_dim) */ f.*, d.name
FROM fact_table f
JOIN small_dim d ON f.dim_key = d.dim_key;

-- BigQuery: uses broadcast automatically for small tables
-- Snowflake: optimizer decides based on table size statistics

-- When to broadcast: small table (< few hundred MB)
-- When NOT to: both tables are large → use hash join / shuffle
```

---

## Star Schema Joins

In a star schema, the fact table sits at the center, joined to dimension tables:

```sql
SELECT
    dd.year,
    dd.month,
    dp.category,
    dc.city,
    SUM(fs.revenue) AS total_revenue
FROM fact_sales fs
JOIN dim_date    dd ON fs.date_key     = dd.date_key
JOIN dim_product dp ON fs.product_key  = dp.product_key
JOIN dim_customer dc ON fs.customer_key = dc.customer_key
WHERE dd.year = 2024
  AND dp.category = 'Electronics'
GROUP BY dd.year, dd.month, dp.category, dc.city
ORDER BY dd.year, dd.month;
```

---

## Data Skew in Joins

When most join keys concentrate in one value, one reducer handles most work.

```sql
-- Detect skew: check key distribution
SELECT customer_id, COUNT(*) AS cnt
FROM orders
GROUP BY customer_id
ORDER BY cnt DESC
LIMIT 10;
-- If customer_id=1 has 10M rows and others have 1K, you have skew

-- Mitigation in Spark: use skew hints or salting
-- Mitigation in BigQuery: use APPROX functions, re-cluster table
-- Mitigation in Snowflake: automatic with result caching + micro-partitions
```

---

## Key Interview Questions

**Q: What is the difference between INNER JOIN and LEFT JOIN?**
A: INNER JOIN returns only rows where a match exists in both tables. LEFT JOIN returns all rows from the left table plus matched rows from the right — non-matching right rows appear as NULLs. Use LEFT JOIN when you want to keep all records from one side regardless of whether a match exists.

**Q: What is a semi join and anti join?**
A: A semi join (EXISTS / IN) returns rows from table A that have at least one match in table B — but no columns from B. An anti join (NOT EXISTS / LEFT JOIN + IS NULL) returns rows from A that have NO match in B. These are critical for "find customers with orders" or "find customers with no orders" patterns.

**Q: What is join explosion and how do you prevent it?**
A: Join explosion occurs when joining two many-to-many related tables causes the result to multiply: N rows × M rows. Prevent it by aggregating each table first (reduce to 1:1 or 1:many), then joining the aggregated results.

**Q: When would you use CROSS JOIN?**
A: To generate all combinations of two sets — e.g., all dates × all regions for a reporting scaffold, all sizes × all colors for a product matrix, or as a controlled Cartesian product when you explicitly want every combination.

**Q: What is a LATERAL join?**
A: LATERAL allows a subquery in the FROM clause to reference columns from tables listed earlier in the same FROM clause. It enables per-row correlated subqueries that return multiple rows — like "for each customer, get their 3 most recent orders."

**Q: What is the difference between putting a filter in ON vs WHERE for outer joins?**
A: In a LEFT JOIN, a filter in `ON` is applied before the join (only affects which right-table rows match — left rows still appear). A filter in `WHERE` is applied after the join (excludes rows from the final result, including LEFT JOIN NULLs). This is a common source of bugs.

**Q: What is a broadcast join?**
A: A distributed query optimization where a small table is replicated to every compute node, allowing each node to join locally without a network shuffle. BigQuery and Spark use this automatically when one table is small enough; Spark also accepts `/*+ BROADCAST(t) */` hints.
