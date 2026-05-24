# 25 — Data Modeling

---

## Normalization

Normalization reduces data redundancy and ensures data integrity by organizing data into related tables.

### 1NF — First Normal Form
Each column contains atomic (indivisible) values. No repeating groups.

```sql
-- VIOLATES 1NF: multiple values in one column
CREATE TABLE orders (
    order_id INT,
    products VARCHAR(200)  -- 'Laptop, Phone, Tablet' — BAD!
);

-- 1NF compliant: one value per cell
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT
);
```

### 2NF — Second Normal Form
1NF + every non-key column depends on the WHOLE primary key (no partial dependency).

```sql
-- VIOLATES 2NF: product_name depends only on product_id (not the full composite key)
CREATE TABLE order_items (
    order_id     INT,
    product_id   INT,
    quantity     INT,
    product_name VARCHAR(100),  -- depends only on product_id — partial dependency!
    PRIMARY KEY (order_id, product_id)
);

-- 2NF compliant: move product_name to its own table
CREATE TABLE products (
    product_id   INT PRIMARY KEY,
    product_name VARCHAR(100)
);
CREATE TABLE order_items (
    order_id   INT,
    product_id INT,
    quantity   INT,
    PRIMARY KEY (order_id, product_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

### 3NF — Third Normal Form
2NF + no transitive dependencies (non-key columns must depend ONLY on the primary key, not on other non-key columns).

```sql
-- VIOLATES 3NF: city → zip_code → state (state depends on zip, not directly on order_id)
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(100),
    zip_code    VARCHAR(10),
    state       VARCHAR(2)    -- depends on zip_code, not customer_id — transitive!
);

-- 3NF compliant: move zip/state to a separate table
CREATE TABLE zip_codes (
    zip_code VARCHAR(10) PRIMARY KEY,
    state    VARCHAR(2),
    city     VARCHAR(100)
);
CREATE TABLE customers (
    customer_id INT PRIMARY KEY,
    name        VARCHAR(100),
    zip_code    VARCHAR(10),
    FOREIGN KEY (zip_code) REFERENCES zip_codes(zip_code)
);
```

---

## Denormalization

Intentionally violating normalization rules for **query performance** in analytics.

```sql
-- Instead of joining 5 tables, pre-join into one wide table:
CREATE TABLE fact_sales_wide AS
SELECT
    o.order_id,
    o.order_date,
    c.customer_name,
    c.customer_segment,
    p.product_name,
    p.category,
    p.brand,
    r.region_name,
    r.country,
    o.quantity,
    o.amount
FROM orders o
JOIN customers c ON o.customer_id = c.customer_id
JOIN products  p ON o.product_id  = p.product_id
JOIN regions   r ON o.region_id   = r.region_id;

-- Trade-off: faster analytics queries, but redundant data (product_name repeated millions of times)
```

---

## Star Schema

Fact table at the center, denormalized dimension tables surrounding it. Named for the star shape.

```
                  dim_date
                     |
dim_customer — fact_sales — dim_product
                     |
                  dim_store
```

```sql
-- Fact table: one row per sale transaction
CREATE TABLE fact_sales (
    sale_sk      BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    date_key     INT    REFERENCES dim_date(date_key),
    customer_key INT    REFERENCES dim_customer(customer_key),
    product_key  INT    REFERENCES dim_product(product_key),
    store_key    INT    REFERENCES dim_store(store_key),
    -- Degenerate dimension (natural key stored in fact)
    invoice_number VARCHAR(20),
    -- Measures
    quantity     INT,
    unit_price   DECIMAL(10,2),
    discount_pct DECIMAL(5,2),
    revenue      DECIMAL(12,2)
);

-- Dimension table (denormalized — all product attributes in one table)
CREATE TABLE dim_product (
    product_key  INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,  -- surrogate key
    product_id   VARCHAR(20),   -- natural/business key
    product_name VARCHAR(200),
    category     VARCHAR(100),
    subcategory  VARCHAR(100),
    brand        VARCHAR(100),
    cost         DECIMAL(10,2),
    -- SCD Type 2 columns:
    is_current   BOOLEAN DEFAULT TRUE,
    effective_from DATE DEFAULT CURRENT_DATE,
    effective_to   DATE DEFAULT '9999-12-31'
);
```

---

## Snowflake Schema

Dimension tables are normalized — related attributes in sub-tables.

```
dim_brand ← dim_product ← fact_sales → dim_customer → dim_city → dim_country
            dim_category ←/
```

```sql
-- Normalized product dimension:
CREATE TABLE dim_brand    (brand_key INT PRIMARY KEY, brand_name VARCHAR(100));
CREATE TABLE dim_category (category_key INT PRIMARY KEY, category_name VARCHAR(100));
CREATE TABLE dim_product (
    product_key  INT PRIMARY KEY,
    product_name VARCHAR(200),
    brand_key    INT REFERENCES dim_brand(brand_key),
    category_key INT REFERENCES dim_category(category_key)
    -- No redundant brand_name or category_name — must join to get them
);
-- Pro: saves storage, easier to update brand name in one place
-- Con: more joins, slower queries
```

---

## Fact Tables — Types

| Type | Description | Example |
|---|---|---|
| Transaction | One row per event/transaction | Sales, clicks, log events |
| Periodic Snapshot | One row per period per entity | Daily account balance |
| Accumulating Snapshot | One row per process instance, updated as it progresses | Order fulfillment lifecycle |

---

## SCD Types 0–6

**Slowly Changing Dimensions** handle how dimension data changes over time.

### SCD Type 0 — Fixed / No Change
```sql
-- Attribute never changes (e.g., original signup country)
-- Simply don't update it
```

### SCD Type 1 — Overwrite
```sql
-- Just update in place. No history kept.
UPDATE dim_customer
SET city = 'Austin'
WHERE customer_id = 42 AND is_current = TRUE;
-- Previous city is lost forever
```

### SCD Type 2 — Add New Row (Full History)
Most common for data warehousing. A new row is added for each change.

```sql
CREATE TABLE dim_customer (
    customer_key   INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id    INT NOT NULL,          -- natural key (same across versions)
    name           VARCHAR(100),
    city           VARCHAR(50),
    email          VARCHAR(150),
    is_current     BOOLEAN DEFAULT TRUE,
    effective_from DATE NOT NULL DEFAULT CURRENT_DATE,
    effective_to   DATE NOT NULL DEFAULT '9999-12-31'
);

-- When customer changes city:
-- Step 1: Close the old record
UPDATE dim_customer
SET is_current = FALSE, effective_to = CURRENT_DATE - 1
WHERE customer_id = 42 AND is_current = TRUE;

-- Step 2: Insert new version
INSERT INTO dim_customer (customer_id, name, city, email, is_current, effective_from)
VALUES (42, 'Alice', 'Austin', 'alice@new.com', TRUE, CURRENT_DATE);

-- Query history:
SELECT * FROM dim_customer WHERE customer_id = 42 ORDER BY effective_from;

-- Query current state:
SELECT * FROM dim_customer WHERE is_current = TRUE;

-- Query at a point in time:
SELECT * FROM dim_customer
WHERE customer_id = 42
  AND effective_from <= '2023-06-01'
  AND effective_to   >= '2023-06-01';
```

### SCD Type 3 — Add Column (Limited History)
```sql
-- Only tracks current + one previous value
CREATE TABLE dim_customer (
    customer_key INT PRIMARY KEY,
    customer_id  INT,
    current_city VARCHAR(50),
    previous_city VARCHAR(50),    -- only one level of history
    city_changed_at DATE
);

-- Update:
UPDATE dim_customer
SET previous_city = current_city,
    current_city  = 'Austin',
    city_changed_at = CURRENT_DATE
WHERE customer_id = 42;
```

### SCD Type 2 Comparison Table

| Type | Description | History | Complexity |
|---|---|---|---|
| 0 | Fixed, never changes | None | None |
| 1 | Overwrite | None | Low |
| 2 | Add new row per change | Full | Medium |
| 3 | Add prev value column | One version | Low |
| 4 | Separate history table | Full | Medium |
| 6 | 1+2+3 combined | Full + current cols | High |

---

## Surrogate vs Natural Keys

```sql
-- Natural key: the business identifier (can change, may not be unique across systems)
customer_id VARCHAR(20)  -- from source system
email       VARCHAR(150) -- can change

-- Surrogate key: a synthetic integer generated by the warehouse
-- Never shown to users, never changes, unique across all sources
customer_key INT GENERATED ALWAYS AS IDENTITY PRIMARY KEY

-- Always use surrogate keys in dimension tables:
-- 1. Natural key can change (email, customer ID from source system)
-- 2. Multiple source systems may have overlapping IDs
-- 3. Supports SCD Type 2 (multiple rows same natural key, each with unique surrogate key)
-- 4. Join performance: integer key join > string key join
```

---

## Data Vault Modeling

An approach for enterprise data warehouse that separates business keys, relationships, and context.

```sql
-- Three types of tables:
-- HUB: stores business keys (one row per unique business entity)
-- LINK: stores relationships between hubs (many-to-many)
-- SATELLITE: stores descriptive attributes (historical, timestamped)

-- Hub:
CREATE TABLE hub_customer (
    hub_customer_hk CHAR(32) PRIMARY KEY,  -- hash of business key
    customer_id     VARCHAR(20) NOT NULL,  -- business key
    load_dts        TIMESTAMP NOT NULL,
    record_source   VARCHAR(50) NOT NULL
);

-- Link (relationship between customer and order):
CREATE TABLE link_customer_order (
    link_hk         CHAR(32) PRIMARY KEY,
    hub_customer_hk CHAR(32) REFERENCES hub_customer,
    hub_order_hk    CHAR(32) REFERENCES hub_order,
    load_dts        TIMESTAMP NOT NULL,
    record_source   VARCHAR(50)
);

-- Satellite (attributes that change over time):
CREATE TABLE sat_customer_details (
    hub_customer_hk CHAR(32) REFERENCES hub_customer,
    load_dts        TIMESTAMP NOT NULL,
    load_end_dts    TIMESTAMP,
    hash_diff       CHAR(32),     -- hash of all attributes (detect changes)
    name            VARCHAR(100),
    email           VARCHAR(150),
    city            VARCHAR(50),
    PRIMARY KEY (hub_customer_hk, load_dts)
);
```

---

## Medallion Architecture

The most widely adopted modern data lakehouse architecture:

```
Raw Sources → Bronze → Silver → Gold
```

```sql
-- BRONZE (Landing): raw ingested data, immutable, no transformation
-- Schema: raw JSON/CSV as-is, plus audit columns
CREATE TABLE bronze.raw_orders (
    raw_data     STRING,          -- original JSON/CSV as text
    source_file  STRING,
    ingested_at  TIMESTAMP
);

-- SILVER (Cleaned): validated, deduplicated, typed, joined
-- Schema: structured, clean, conformed
CREATE TABLE silver.orders (
    order_id     BIGINT,
    customer_id  INT,
    amount       DECIMAL(10,2),
    order_date   DATE,
    -- Audit columns:
    _loaded_at   TIMESTAMP,
    _source      STRING
);

-- GOLD (Business-Ready): aggregated, business metrics, star schema
-- Schema: analytical, denormalized, aggregated
CREATE TABLE gold.daily_revenue (
    report_date  DATE,
    region       STRING,
    category     STRING,
    revenue      DECIMAL(15,2),
    order_count  INT
);

-- Key principles:
-- Bronze → Silver: deduplicate, type-cast, validate, parse
-- Silver → Gold: aggregate, join, apply business rules
-- Never modify Bronze (append-only, source of truth)
```

---

## Key Interview Questions

**Q: What is the difference between a star schema and a snowflake schema?**
A: Star schema has denormalized dimension tables — all attributes in one table, fewer joins. Snowflake schema normalizes dimensions into sub-tables — fewer redundant attributes, more joins. Use star schema for analytics (simpler, faster). Use snowflake when storage is critical or dimensions change frequently.

**Q: What is SCD Type 2 and how do you implement it?**
A: SCD Type 2 tracks full history by adding a new row for each change. Each row has effective_from, effective_to, and is_current columns. On change: close the old record (effective_to = today - 1, is_current = FALSE), insert a new record (effective_from = today, is_current = TRUE). Implemented via MERGE in production.

**Q: Why do data warehouses use surrogate keys instead of natural keys?**
A: Natural keys can change (email, business IDs), may overlap across source systems, and are often strings (slower joins). Surrogate keys are synthetic integers — stable, unique across sources, fast for joins. They also enable SCD Type 2 (multiple rows per natural key, each version has its own surrogate key).

**Q: What is the Medallion Architecture and what does each layer contain?**
A: Bronze = raw ingested data (append-only, no transformation, immutable audit trail). Silver = cleaned, validated, deduplicated, typed data (standardized schema). Gold = business-ready aggregated data (star schema, metrics, ready for BI tools). Each layer progressively adds value and quality.

**Q: What is a fact table grain and why does it matter?**
A: The grain is the most atomic level of detail one row in the fact table represents (e.g., "one row per line item per order" vs "one row per order"). Getting the grain wrong causes double-counting or missed data. Always define grain explicitly before designing the fact table, and choose the finest grain that makes sense for your use cases.
