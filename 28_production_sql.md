# 28 — Production SQL Engineering

---

## SQL Style Guides

Consistent, readable SQL is essential for team collaboration and code reviews.

```sql
-- BAD: hard to read
select e.employee_id,e.name,d.dept_name,sum(o.amount) total from employees e join departments d on e.dept_id=d.dept_id left join orders o on e.employee_id=o.sales_rep_id where e.status='active' group by e.employee_id,e.name,d.dept_name having sum(o.amount)>10000 order by total desc

-- GOOD: properly formatted
SELECT
    e.employee_id,
    e.name,
    d.dept_name,
    SUM(o.amount)   AS total_revenue
FROM employees         AS e
JOIN departments       AS d ON e.dept_id        = d.dept_id
LEFT JOIN orders       AS o ON e.employee_id    = o.sales_rep_id
WHERE e.status = 'active'
GROUP BY
    e.employee_id,
    e.name,
    d.dept_name
HAVING SUM(o.amount) > 10000
ORDER BY total_revenue DESC;
```

**Key style rules**:
- Keywords in UPPERCASE
- One clause per line (FROM, JOIN, WHERE, GROUP BY, HAVING, ORDER BY)
- Indent column lists
- Always use explicit table aliases
- Trailing commas vs leading commas (choose one convention, be consistent)
- Max line length: 120 characters

---

## Naming Conventions

```sql
-- Tables: lowercase_snake_case, plural nouns
CREATE TABLE customers (...);           -- not: Customer, tblCustomer
CREATE TABLE order_items (...);
CREATE TABLE dim_date (...);            -- prefix dim_, fact_, stg_ for DWH layers
CREATE TABLE fact_sales (...);
CREATE TABLE stg_raw_orders (...);

-- Columns: lowercase_snake_case
customer_id, order_date, is_active, created_at, updated_at

-- Boolean columns: is_ or has_ prefix
is_active, is_deleted, has_premium, is_current

-- Timestamp columns: _at suffix
created_at, updated_at, deleted_at, completed_at

-- Date columns: _date suffix
order_date, birth_date, effective_from

-- Keys: _id for natural keys, _key for surrogate keys
customer_id, order_id          -- natural keys (from source)
customer_key, product_key      -- surrogate keys (DWH generated)

-- Foreign keys: same name as the PK it references
order_id INT REFERENCES orders(order_id)  -- not: order_fk, fk_order

-- Indexes: idx_{table}_{columns}
CREATE INDEX idx_orders_customer_id ON orders (customer_id);
CREATE INDEX idx_orders_date_status ON orders (order_date, status);
```

---

## dbt Basics

dbt (data build tool) is the standard for SQL-based ELT transformation in modern data stacks.

```
Project structure:
my_dbt_project/
├── dbt_project.yml      # project config
├── models/
│   ├── staging/         # stg_* models: clean raw data
│   │   ├── stg_orders.sql
│   │   └── sources.yml  # source definitions
│   ├── intermediate/    # int_* models: intermediate transforms
│   │   └── int_order_items.sql
│   └── marts/           # fact/dim models
│       ├── fact_orders.sql
│       └── dim_customers.sql
├── seeds/               # static CSV reference data
├── tests/               # custom test SQL
├── macros/              # Jinja macros
└── snapshots/           # SCD Type 2 snapshots
```

```sql
-- Simple dbt model (models/marts/fact_orders.sql):
SELECT
    o.order_id,
    o.customer_id,
    o.amount,
    o.order_date,
    c.customer_name,
    c.customer_segment
FROM {{ ref('stg_orders') }} o        -- reference another model
JOIN {{ ref('stg_customers') }} c ON o.customer_id = c.customer_id
WHERE o.status = 'completed'
```

---

## Incremental Models

dbt incremental models only process new/changed rows:

```sql
-- models/marts/fact_orders.sql
{{ config(
    materialized = 'incremental',
    unique_key   = 'order_id',
    incremental_strategy = 'merge'   -- or 'append', 'delete+insert', 'insert_overwrite'
) }}

SELECT
    order_id,
    customer_id,
    amount,
    order_date,
    updated_at
FROM {{ ref('stg_orders') }}

{% if is_incremental() %}
    -- Only process new/updated rows
    WHERE updated_at > (SELECT MAX(updated_at) FROM {{ this }})
{% endif %}

-- First run: full load
-- Subsequent runs: incremental (only updated_at > last max)
```

---

## Snapshots (SCD Type 2 in dbt)

dbt manages SCD Type 2 automatically:

```sql
-- snapshots/customers_snapshot.sql
{% snapshot customers_snapshot %}

{{ config(
    target_schema  = 'snapshots',
    unique_key     = 'customer_id',
    strategy       = 'check',              -- check if any column changed
    check_cols     = ['email', 'city', 'segment'],
    -- or: strategy = 'timestamp', updated_at = 'updated_at'
) }}

SELECT * FROM {{ source('crm', 'customers') }}

{% endsnapshot %}

-- dbt adds automatically:
-- dbt_scd_id (surrogate key per version)
-- dbt_updated_at
-- dbt_valid_from
-- dbt_valid_to (NULL = current record)
```

---

## Seeds

Static reference data as CSV files managed by dbt:

```csv
# seeds/country_codes.csv
country_code,country_name,region
US,United States,Americas
GB,United Kingdom,Europe
JP,Japan,APAC
```

```yaml
# dbt_project.yml
seeds:
  my_project:
    country_codes:
      column_types:
        country_code: varchar(2)
        region: varchar(50)
```

```bash
# Load seed to DWH:
dbt seed

# Use in model:
SELECT * FROM {{ ref('country_codes') }}
```

---

## Tests (dbt Tests)

Built-in data quality tests:

```yaml
# models/staging/schema.yml
version: 2

models:
  - name: stg_orders
    columns:
      - name: order_id
        tests:
          - unique           # no duplicate order_ids
          - not_null         # no NULL order_ids
      - name: status
        tests:
          - accepted_values:
              values: ['completed', 'pending', 'cancelled', 'returned']
      - name: customer_id
        tests:
          - relationships:
              to: ref('stg_customers')
              field: customer_id   # FK relationship test
      - name: amount
        tests:
          - not_null
```

```sql
-- Custom test (tests/positive_amounts.sql):
SELECT *
FROM {{ model }}
WHERE amount < 0;
-- Test passes if this query returns 0 rows

-- Run tests:
-- dbt test
-- dbt test --select stg_orders
```

---

## Macros (Jinja Macros in dbt)

Reusable SQL logic defined in macros and called in models:

```sql
-- macros/cents_to_dollars.sql
{% macro cents_to_dollars(column_name, precision=2) %}
    ROUND({{ column_name }} / 100.0, {{ precision }})
{% endmacro %}

-- Use in model:
SELECT
    order_id,
    {{ cents_to_dollars('amount_cents') }} AS amount_dollars
FROM raw.orders


-- macros/generate_surrogate_key.sql (built-in dbt_utils macro)
{{ dbt_utils.generate_surrogate_key(['customer_id', 'order_date']) }}
-- generates: MD5(COALESCE(customer_id::varchar,'') || '-' || COALESCE(order_date::varchar,''))


-- Macro for current timestamp in any dialect:
{% macro current_timestamp() %}
    {% if target.type == 'snowflake' %}
        CURRENT_TIMESTAMP()
    {% elif target.type == 'bigquery' %}
        CURRENT_TIMESTAMP()
    {% else %}
        NOW()
    {% endif %}
{% endmacro %}
```

---

## Jinja Templating in dbt

```sql
-- Reference another model:
SELECT * FROM {{ ref('stg_orders') }}

-- Reference a source (raw table):
SELECT * FROM {{ source('crm', 'customers') }}

-- Conditional logic:
{% if var('include_historical', false) %}
    AND order_date >= '2020-01-01'
{% else %}
    AND order_date >= dateadd(year, -1, current_date)
{% endif %}

-- Loop:
SELECT
    {% for col in ['amount', 'quantity', 'discount'] %}
        SUM({{ col }}) AS total_{{ col }}{% if not loop.last %},{% endif %}
    {% endfor %}
FROM orders

-- Dynamic table name:
{% set table = 'orders_' ~ var('year') %}
SELECT * FROM {{ table }}

-- Environment-specific config:
{{ config(
    materialized = 'table' if target.name == 'prod' else 'view'
) }}
```

---

## SQL Linting

Enforce code quality standards automatically:

```yaml
# .sqlfluff config
[sqlfluff]
dialect = snowflake
templater = dbt
max_line_length = 120

[sqlfluff:rules:L010]  # keywords uppercase
capitalisation_policy = upper

[sqlfluff:rules:L030]  # function names uppercase
capitalisation_policy = upper

[sqlfluff:rules:L031]  # table aliases
force_enable = False

# Run linter:
# sqlfluff lint models/
# sqlfluff fix models/    (auto-fix)
```

---

## RBAC (Role-Based Access Control)

```sql
-- PostgreSQL:
-- Create roles:
CREATE ROLE data_engineers;
CREATE ROLE analysts;
CREATE ROLE read_only;

-- Grant to roles (not users directly):
GRANT CONNECT ON DATABASE analytics TO analysts;
GRANT USAGE ON SCHEMA public TO analysts;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO analysts;
ALTER DEFAULT PRIVILEGES IN SCHEMA public GRANT SELECT ON TABLES TO analysts;

GRANT SELECT, INSERT, UPDATE, DELETE ON ALL TABLES IN SCHEMA public TO data_engineers;
GRANT CREATE ON SCHEMA public TO data_engineers;

-- Assign users to roles:
GRANT analysts TO alice;
GRANT data_engineers TO bob;

-- Snowflake RBAC (more granular):
CREATE ROLE analyst_role;
GRANT USAGE ON DATABASE analytics_db TO ROLE analyst_role;
GRANT USAGE ON SCHEMA analytics_db.public TO ROLE analyst_role;
GRANT SELECT ON ALL TABLES IN SCHEMA analytics_db.public TO ROLE analyst_role;
GRANT FUTURE GRANTS ON TABLES TO ROLE analyst_role;

-- Assign role to user:
GRANT ROLE analyst_role TO USER alice;

-- Revoke:
REVOKE SELECT ON orders FROM analyst_role;
```

---

## Row-Level Security (RLS)

Filter rows based on the querying user's attributes:

```sql
-- PostgreSQL: Row Level Security
ALTER TABLE orders ENABLE ROW LEVEL SECURITY;

-- Policy: users see only their own orders
CREATE POLICY orders_owner_policy ON orders
    USING (sales_rep_id = (SELECT employee_id FROM employees WHERE email = current_user));

-- Policy: managers see all orders in their region
CREATE POLICY orders_regional_policy ON orders
    TO manager_role
    USING (region IN (SELECT region FROM employee_regions WHERE manager_email = current_user));

-- Bypass RLS:
ALTER TABLE orders FORCE ROW LEVEL SECURITY;    -- applies to table owners too
ALTER TABLE orders DISABLE ROW LEVEL SECURITY;  -- turn off

-- Snowflake: Row Access Policy
CREATE ROW ACCESS POLICY region_filter
AS (region STRING) RETURNS BOOLEAN ->
    CURRENT_ROLE() IN ('ADMIN', 'SYSADMIN')  -- admins see all
    OR region = (SELECT home_region FROM user_profiles WHERE user_email = CURRENT_USER());

ALTER TABLE orders ADD ROW ACCESS POLICY region_filter ON (region);
```

---

## Column-Level Security

```sql
-- PostgreSQL: column-level GRANT
-- Grant SELECT on specific columns only:
GRANT SELECT (customer_id, order_date, amount) ON orders TO analyst_role;
-- analyst_role can query customer_id, order_date, amount but NOT email, phone

-- Snowflake: Dynamic Data Masking (masking policies)
CREATE MASKING POLICY ssn_mask AS (val STRING) RETURNS STRING ->
    CASE
        WHEN CURRENT_ROLE() IN ('HR_ADMIN') THEN val   -- see full SSN
        ELSE CONCAT('***-**-', RIGHT(val, 4))           -- mask: ***-**-1234
    END;

ALTER TABLE employees MODIFY COLUMN ssn SET MASKING POLICY ssn_mask;

-- BigQuery: column-level access via policy tags
-- Apply a policy tag to a column
-- Grant user/SA access to the tag's associated policy
```

---

## dbt Documentation

```yaml
# models/marts/schema.yml
version: 2

models:
  - name: fact_orders
    description: "One row per completed order. Grain: one row per order_id."
    meta:
      owner: "data-team@company.com"
    columns:
      - name: order_id
        description: "Unique identifier for each order (from source system)"
        tests: [unique, not_null]
      - name: revenue
        description: "Net revenue after discounts. Calculated as quantity * unit_price * (1 - discount_pct)"
      - name: order_date
        description: "Date the order was placed (UTC). Truncated to day."

sources:
  - name: crm
    description: "Customer data from Salesforce CRM"
    database: raw_db
    schema: salesforce
    tables:
      - name: customers
        freshness:
          warn_after: {count: 1, period: day}
          error_after: {count: 2, period: day}
        loaded_at_field: updated_at
```

```bash
# Generate and serve docs:
dbt docs generate
dbt docs serve  # opens browser at localhost:8080
```

---

## Version Control for SQL

```bash
# Git workflow for dbt:
# Feature branch:
git checkout -b feature/add-revenue-model

# Make changes to SQL models
# Run locally against dev target:
dbt run --select new_model --target dev
dbt test --select new_model --target dev

# Commit:
git add models/marts/fact_revenue.sql models/marts/schema.yml
git commit -m "Add fact_revenue model with daily revenue aggregation"

# PR review:
git push origin feature/add-revenue-model
# → Create PR → reviewer runs dbt compile --select state:modified to see changes
# → dbt test --select state:modified+  (also test downstream)

# Merge to main → CI/CD deploys to production
```

---

## Data Contracts

Define the schema and quality SLA between data producers and consumers:

```yaml
# data_contract.yml (using Data Contract CLI or OpenDataContract spec)
id: orders-contract-v1
info:
  title: Orders Data Contract
  version: "1.0.0"
  owner: "data-team"

servers:
  production:
    type: snowflake
    account: mycompany
    database: analytics
    schema: public

models:
  orders:
    description: "Completed customer orders"
    fields:
      - name: order_id
        type: bigint
        required: true
        unique: true
      - name: amount
        type: decimal(10,2)
        required: true
        constraints:
          - type: range
            min: 0

servicelevels:
  freshness:
    description: "Orders table must be updated within 1 hour of source"
    threshold: PT1H   # ISO 8601 duration
  completeness:
    description: "No more than 0.01% null amounts"
    threshold: 0.9999
```

---

## Data Observability

Monitor data pipelines for quality issues automatically:

```sql
-- Key observability checks to automate:

-- 1. Freshness: is data up to date?
SELECT
    CASE WHEN MAX(updated_at) < NOW() - INTERVAL '25 hours'
         THEN 'STALE' ELSE 'FRESH' END AS freshness_status,
    MAX(updated_at) AS last_updated
FROM fact_orders;

-- 2. Volume: is row count in expected range?
SELECT
    DATE(loaded_at) AS load_date,
    COUNT(*) AS rows_loaded
FROM fact_orders
WHERE loaded_at >= CURRENT_DATE - 7
GROUP BY load_date
ORDER BY load_date;
-- Alert if today's count < 50% of 7-day average

-- 3. Schema drift: did columns change?
-- Compare current INFORMATION_SCHEMA.COLUMNS to stored snapshot
-- Alert on new, dropped, or type-changed columns

-- 4. Distribution shift: did value distributions change?
SELECT
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount) AS median_amount,
    AVG(amount) AS avg_amount,
    STDDEV(amount) AS stddev_amount
FROM fact_orders WHERE order_date = CURRENT_DATE;
-- Compare to historical stats — alert on anomalies

-- Tools: Great Expectations, dbt tests, Monte Carlo, Soda, Acceldata
```

---

## Production SQL Cheat Sheet

| Practice | What to do |
|---|---|
| Keywords | UPPERCASE |
| Names | lowercase_snake_case |
| SELECT | Always name columns explicitly |
| Aliases | Always use meaningful table aliases |
| NULLs | Handle explicitly with COALESCE / IS NULL |
| Joins | Always explicit (INNER JOIN, not comma-join) |
| Filters | WHERE before GROUP BY for row filters |
| Performance | EXPLAIN ANALYZE before shipping |
| idempotency | MERGE or INSERT ON CONFLICT |
| dbt models | stg_ → int_ → mart_ naming |
| Testing | unique + not_null on every PK |
| Documentation | Every model and column described |
| Version control | All SQL in git, reviewed via PR |

---

## Key Interview Questions

**Q: What is dbt and what problem does it solve?**
A: dbt (data build tool) manages SQL-based ELT transformations. It handles: model dependencies (ref() → execution order), incrementality (only process changed rows), documentation (auto-generated data catalog), testing (unique, not_null, relationships, custom tests), and version control integration. It turns ad-hoc SQL into production-grade, tested, documented pipelines.

**Q: What is an incremental dbt model and when do you use one?**
A: An incremental model only processes new/changed rows on subsequent runs (not the full dataset). Use it for large tables where a full refresh is too slow. Configure with `materialized='incremental'` and add `{% if is_incremental() %} WHERE updated_at > (SELECT MAX(updated_at) FROM {{ this }}) {% endif %}` to limit data on incremental runs.

**Q: What is row-level security and how is it implemented in PostgreSQL?**
A: RLS policies automatically filter rows based on the current user's identity. `CREATE POLICY` defines the predicate, `ENABLE ROW LEVEL SECURITY` activates it on the table. Users can only see rows matching their policy — the filter is invisible and automatic. Used for multi-tenant apps, regional data isolation, GDPR compliance.

**Q: What is a data contract and why does it matter?**
A: A data contract defines the schema, quality guarantees, and SLAs that a data producer commits to maintaining for consumers. It prevents breaking changes — consumers know what to expect (column names, types, freshness). Tools like OpenDataContract CLI, Great Expectations, and dbt docs help enforce and publish contracts.

**Q: What is RBAC and how should you structure roles in a DWH?**
A: Role-Based Access Control assigns permissions to roles rather than users. Structure: create functional roles (analyst_role, engineer_role, admin_role), assign permissions to roles, assign users to roles. Never grant permissions directly to users — that's unmanageable at scale. Principle of least privilege: each role gets only what it needs.

**Q: What is data observability and what do you monitor?**
A: Data observability monitors the health of your data pipelines: freshness (is data up to date?), volume (is row count in expected range?), schema drift (did columns change?), distribution shift (did value patterns change unexpectedly?), and lineage (which upstream changes caused this?). Tools: Monte Carlo, Soda, dbt tests, Great Expectations.
