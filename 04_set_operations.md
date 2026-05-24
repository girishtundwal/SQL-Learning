# 04 — Set Operations

---

## Sample Data Setup

```sql
CREATE TABLE q1_customers (customer_id INT, name VARCHAR(50), city VARCHAR(50));
CREATE TABLE q2_customers (customer_id INT, name VARCHAR(50), city VARCHAR(50));

INSERT INTO q1_customers VALUES
(1, 'Alice', 'New York'),
(2, 'Bob',   'Chicago'),
(3, 'Carol', 'Austin');

INSERT INTO q2_customers VALUES
(2, 'Bob',   'Chicago'),   -- same as q1
(3, 'Carol', 'Austin'),    -- same as q1
(4, 'David', 'Miami'),     -- only in q2
(5, 'Eve',   'Seattle');   -- only in q2

CREATE TABLE product_a (product_id INT, product_name VARCHAR(50));
CREATE TABLE product_b (product_id INT, product_name VARCHAR(50));

INSERT INTO product_a VALUES (1,'Laptop'),(2,'Phone'),(3,'Tablet');
INSERT INTO product_b VALUES (2,'Phone'),(3,'Tablet'),(4,'Monitor');
```

**Rules for all set operations**:
1. Same number of columns in each SELECT
2. Corresponding columns must have compatible data types
3. Column names come from the first SELECT
4. ORDER BY applies to the final result only (not individual SELECTs)

---

## UNION

Combines results of two queries and **removes duplicates** (like DISTINCT).

```sql
-- All unique customers across both quarters
SELECT customer_id, name, city FROM q1_customers
UNION
SELECT customer_id, name, city FROM q2_customers;

-- Result (5 rows, deduplicated):
-- 1  Alice  New York
-- 2  Bob    Chicago
-- 3  Carol  Austin
-- 4  David  Miami
-- 5  Eve    Seattle

-- Row (2, Bob, Chicago) appears in both but only once in result
```

```sql
-- Combine two different tables with compatible structure
SELECT 'Q1' AS quarter, order_id, amount FROM q1_orders
UNION
SELECT 'Q2' AS quarter, order_id, amount FROM q2_orders
ORDER BY quarter, order_id;
```

---

## UNION ALL

Combines results of two queries and **keeps all duplicates**. Much faster than UNION.

```sql
SELECT customer_id, name, city FROM q1_customers
UNION ALL
SELECT customer_id, name, city FROM q2_customers;

-- Result (7 rows, with duplicates):
-- 1  Alice  New York   ← from q1
-- 2  Bob    Chicago    ← from q1
-- 3  Carol  Austin     ← from q1
-- 2  Bob    Chicago    ← from q2 (duplicate kept)
-- 3  Carol  Austin     ← from q2 (duplicate kept)
-- 4  David  Miami      ← from q2
-- 5  Eve    Seattle    ← from q2
```

**When to use UNION vs UNION ALL**:

| Use | When |
|---|---|
| `UNION ALL` | You know there are no duplicates, OR you want all rows (ETL stacking) |
| `UNION` | You need deduplication and can afford the cost |

**UNION ALL is always preferred when possible** — it avoids the expensive sort/hash deduplication step.

---

## INTERSECT

Returns only rows that appear in **both** queries (the intersection). Deduplicates by default.

```sql
SELECT product_id, product_name FROM product_a
INTERSECT
SELECT product_id, product_name FROM product_b;

-- Result (2 rows):
-- 2  Phone
-- 3  Tablet
-- (products in BOTH tables)

-- Dialect notes:
-- PostgreSQL, SQL Server, BigQuery, Snowflake: INTERSECT supported
-- MySQL: no INTERSECT before v8.0.31 — use INNER JOIN or EXISTS instead
```

```sql
-- Alternative using INNER JOIN (works everywhere):
SELECT a.product_id, a.product_name
FROM product_a a
INNER JOIN product_b b ON a.product_id = b.product_id AND a.product_name = b.product_name;
```

---

## EXCEPT / MINUS

Returns rows from the **first** query that do NOT appear in the second. Deduplicates.

```sql
-- Products in A but NOT in B
SELECT product_id, product_name FROM product_a
EXCEPT
SELECT product_id, product_name FROM product_b;

-- Result (1 row):
-- 1  Laptop
```

```sql
-- Products in B but NOT in A
SELECT product_id, product_name FROM product_b
EXCEPT
SELECT product_id, product_name FROM product_a;

-- Result (1 row):
-- 4  Monitor
```

**Dialect notes**:
- PostgreSQL, SQL Server, BigQuery, Snowflake: `EXCEPT`
- Oracle, Snowflake (also supports): `MINUS`
- MySQL: no EXCEPT — use `NOT IN` or `NOT EXISTS`

```sql
-- MySQL alternative using LEFT JOIN anti-join:
SELECT a.product_id, a.product_name
FROM product_a a
LEFT JOIN product_b b ON a.product_id = b.product_id
WHERE b.product_id IS NULL;
```

---

## Deduplication Cost

`UNION` and `INTERSECT` and `EXCEPT` all perform **deduplication** which is expensive:

1. **Sort-based**: sort all rows, compare adjacent rows → O(n log n)
2. **Hash-based**: build a hash table of seen rows → O(n) but uses memory

```sql
-- Measure the cost difference (run with EXPLAIN ANALYZE):

-- Slower: UNION deduplicates
EXPLAIN ANALYZE
SELECT id FROM table_a UNION SELECT id FROM table_b;

-- Faster: UNION ALL skips deduplication
EXPLAIN ANALYZE
SELECT id FROM table_a UNION ALL SELECT id FROM table_b;

-- If you need UNION behavior but want to deduplicate only on a key:
SELECT DISTINCT id
FROM (
    SELECT id FROM table_a
    UNION ALL
    SELECT id FROM table_b
) combined;
-- This is the same cost as UNION but makes the intent explicit
```

---

## Hash vs Sort Set Operations

How query engines implement set operations internally:

**Sort-based**:
1. Sort both input sets
2. Merge-compare adjacent rows
3. Emit or skip based on set operation
- Advantage: doesn't require the whole set in memory, can spill to disk
- Used when: memory is limited, large datasets

**Hash-based**:
1. Build hash table from first set
2. Probe hash table with second set
3. Emit based on membership
- Advantage: faster for unsorted inputs
- Used when: sets fit in memory

```sql
-- PostgreSQL's EXPLAIN shows which is chosen:
EXPLAIN SELECT id FROM a UNION SELECT id FROM b;
-- You'll see either "HashAggregate" or "Sort + Unique"
```

---

## Key Interview Questions

**Q: What is the difference between UNION and UNION ALL?**
A: UNION removes duplicates (requires sorting or hashing all rows — expensive). UNION ALL keeps all rows including duplicates and is much faster. Always prefer UNION ALL unless you specifically need deduplication.

**Q: When would you use INTERSECT vs INNER JOIN?**
A: INTERSECT is clean for simple row-level existence checks. INNER JOIN is more flexible — you can select different columns from each table, apply additional filters, and join on different keys. Use INTERSECT when both SELECTs have identical structure and you want row-level set intersection.

**Q: EXCEPT vs NOT EXISTS vs LEFT JOIN anti-join — which do you prefer?**
A: All three are equivalent. EXCEPT is cleanest for simple set differences. NOT EXISTS is explicit about intent and handles NULLs safely. LEFT JOIN + IS NULL is most portable (works in MySQL which lacks EXCEPT). In production, I prefer NOT EXISTS for clarity.

**Q: Can you use ORDER BY inside individual UNION parts?**
A: No. ORDER BY applies to the final combined result. To sort within individual parts before combining, use a subquery or CTE: `SELECT * FROM (SELECT ... ORDER BY ...) sub UNION ALL SELECT ...`.

**Q: How do set operations handle NULLs?**
A: For deduplication purposes, NULL = NULL in set operations (unlike WHERE comparisons). Two rows both having NULL in the same column are considered duplicates and UNION will deduplicate them.
