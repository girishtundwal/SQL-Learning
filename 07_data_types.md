# 07 — Data Types & Type Casting

---

## Integer Types

Integers store whole numbers. Choose the smallest type that fits your data range to save storage.

| Type | Storage | Range | Use |
|---|---|---|---|
| TINYINT | 1 byte | 0–255 (unsigned) or -128–127 | Flags, small codes |
| SMALLINT | 2 bytes | -32,768 to 32,767 | Small IDs |
| INT / INTEGER | 4 bytes | -2.1B to 2.1B | Most IDs, counts |
| BIGINT | 8 bytes | -9.2 × 10^18 to 9.2 × 10^18 | Large IDs, timestamps |

```sql
CREATE TABLE events (
    event_id    BIGINT,          -- large sequential ID
    event_type  SMALLINT,        -- type code 1-100
    user_id     INT,
    status_flag TINYINT          -- 0 or 1
);

-- PostgreSQL auto-incrementing integer:
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,    -- SERIAL = INT + sequence
    order_id BIGSERIAL PRIMARY KEY  -- BIGSERIAL = BIGINT + sequence
);
```

---

## Floating Point Types (FLOAT, DOUBLE)

Approximate numeric types using binary representation. **Cannot represent all decimals exactly.**

```sql
-- FLOAT (4 bytes, ~7 sig digits)
-- DOUBLE PRECISION / DOUBLE (8 bytes, ~15 sig digits)

SELECT 0.1 + 0.2;  -- Returns 0.30000000000000004 in many systems!

-- Floating point is fine for:
-- Scientific calculations, ML features, approximate analytics

-- Floating point is BAD for:
-- Money, financial calculations (use DECIMAL instead)
```

---

## DECIMAL / NUMERIC

**Exact** numeric type. Stores numbers as decimal digits, not binary fractions. Essential for money.

```sql
-- DECIMAL(precision, scale) or NUMERIC(precision, scale)
-- precision = total significant digits
-- scale = digits after the decimal point

CREATE TABLE transactions (
    amount    DECIMAL(15, 2),   -- up to 9,999,999,999,999.99
    tax_rate  DECIMAL(5, 4),    -- e.g., 0.0875 (8.75%)
    subtotal  NUMERIC(12, 2)    -- NUMERIC and DECIMAL are synonyms in SQL standard
);

INSERT INTO transactions VALUES (1234.56, 0.0875, 1234.56);
SELECT amount * (1 + tax_rate) FROM transactions;  -- exact arithmetic
```

---

## CHAR vs VARCHAR vs TEXT

```sql
-- CHAR(n): fixed-length, padded with spaces to length n
-- Slightly faster for fixed-length codes (e.g., 2-letter state codes)
CREATE TABLE states (state_code CHAR(2));  -- 'CA', 'NY', 'TX'

-- VARCHAR(n): variable-length, up to n characters
-- Use for most string columns where length varies
CREATE TABLE customers (
    name    VARCHAR(100),   -- up to 100 chars
    email   VARCHAR(255)
);

-- TEXT: unlimited length (no defined max)
-- PostgreSQL, MySQL: TEXT stores any length
-- SQL Server: use VARCHAR(MAX) instead of TEXT
CREATE TABLE articles (
    title   VARCHAR(500),
    body    TEXT            -- long content, no practical limit
);

-- Performance note: VARCHAR vs TEXT is negligible in PostgreSQL
-- In MySQL, TEXT is stored out-of-row for large values
-- Snowflake / BigQuery: use STRING (alias for VARCHAR)
```

---

## BOOLEAN

```sql
-- PostgreSQL: TRUE, FALSE, NULL
CREATE TABLE features (
    feature_name VARCHAR(100),
    is_enabled   BOOLEAN DEFAULT FALSE
);

INSERT INTO features VALUES ('dark_mode', TRUE), ('beta_ui', FALSE);

SELECT * FROM features WHERE is_enabled;           -- same as WHERE is_enabled = TRUE
SELECT * FROM features WHERE NOT is_enabled;       -- is_enabled = FALSE

-- MySQL: TINYINT(1) — 0 is false, anything else is true
-- SQL Server: BIT — 0 or 1
-- BigQuery / Snowflake: BOOLEAN — TRUE/FALSE
```

---

## DATE / TIME / TIMESTAMP

```sql
-- DATE: calendar date only (no time)
CREATE TABLE events (event_date DATE);
INSERT INTO events VALUES ('2024-01-15');

-- TIME: time of day only (no date)
CREATE TABLE shifts (start_time TIME, end_time TIME);
INSERT INTO shifts VALUES ('09:00:00', '17:30:00');

-- TIMESTAMP: date + time (no timezone info stored)
CREATE TABLE logs (created_at TIMESTAMP);
INSERT INTO logs VALUES ('2024-01-15 14:30:00');

-- Arithmetic
SELECT '2024-03-01'::DATE - '2024-01-01'::DATE;  -- 60 (days)
SELECT NOW() - INTERVAL '7 days';                 -- 7 days ago
```

---

## TIMESTAMPTZ (Timezone-Aware)

```sql
-- TIMESTAMPTZ (PostgreSQL): stores UTC, displays in session timezone
CREATE TABLE user_events (
    event_id    INT,
    occurred_at TIMESTAMPTZ DEFAULT NOW()
);

-- When you insert a local time, it converts to UTC internally
INSERT INTO user_events VALUES (1, '2024-01-15 09:00:00-05:00');  -- EST → stored as 14:00 UTC

-- When you query, it converts back to session timezone
SHOW timezone;
SET timezone = 'America/New_York';
SELECT occurred_at FROM user_events;  -- shows 09:00 EST

SET timezone = 'UTC';
SELECT occurred_at FROM user_events;  -- shows 14:00 UTC

-- Best practice: always store UTC, convert at display time
```

---

## ARRAY Type

```sql
-- PostgreSQL: native ARRAY type
CREATE TABLE user_tags (
    user_id INT,
    tags    TEXT[]   -- array of text
);

INSERT INTO user_tags VALUES (1, ARRAY['sql', 'python', 'data']);
INSERT INTO user_tags VALUES (2, '{analytics, bi, tableau}');

-- Query: check if a value is in the array
SELECT * FROM user_tags WHERE 'sql' = ANY(tags);

-- Expand array to rows:
SELECT user_id, UNNEST(tags) AS tag FROM user_tags;

-- BigQuery: ARRAY<STRING>, ARRAY<INT64>
-- Snowflake: ARRAY (semi-structured)
```

---

## JSON / JSONB

```sql
-- JSON (PostgreSQL): stores text representation, validates JSON
-- JSONB (PostgreSQL): stores binary parsed form — faster to query, supports indexing

CREATE TABLE api_logs (
    log_id    INT,
    payload   JSONB,   -- use JSONB for querying, JSON for exact storage
    logged_at TIMESTAMP
);

INSERT INTO api_logs VALUES (
    1,
    '{"user_id": 42, "action": "login", "metadata": {"ip": "1.2.3.4", "browser": "Chrome"}}',
    NOW()
);

-- JSONB operators:
SELECT payload -> 'user_id'             FROM api_logs;  -- returns JSON value: 42
SELECT payload ->> 'user_id'            FROM api_logs;  -- returns text: '42'
SELECT payload -> 'metadata' ->> 'ip'   FROM api_logs;  -- '1.2.3.4'
SELECT payload #>> '{metadata,browser}' FROM api_logs;  -- 'Chrome' (path operator)

-- Containment operator @>:
SELECT * FROM api_logs WHERE payload @> '{"action": "login"}';

-- Existence operator ?:
SELECT * FROM api_logs WHERE payload ? 'user_id';  -- has key 'user_id'

-- Index on JSONB:
CREATE INDEX ON api_logs USING GIN (payload);  -- enables fast containment queries
```

---

## BLOB / BINARY

```sql
-- BYTEA (PostgreSQL): store raw binary data (images, files)
CREATE TABLE files (
    file_id   INT,
    filename  VARCHAR(255),
    content   BYTEA
);

-- In practice: store binary files in object storage (S3) and keep URLs in DB
-- BLOB is rarely queried directly in SQL

-- SQL Server: VARBINARY(MAX)
-- MySQL: BLOB / MEDIUMBLOB / LONGBLOB
```

---

## INTERVAL Type

```sql
-- PostgreSQL / BigQuery: native INTERVAL type
SELECT NOW() + INTERVAL '3 months';
SELECT NOW() - INTERVAL '1 year 2 months 3 days';

-- Date arithmetic with INTERVAL:
SELECT
    order_date,
    order_date + INTERVAL '30 days' AS due_date,
    order_date + INTERVAL '1 month' AS next_month_same_day
FROM orders;

-- Snowflake: DATEADD('month', 1, order_date)
-- SQL Server: DATEADD(month, 1, order_date)
```

---

## Precision vs Scale in DECIMAL(p, s)

```sql
-- DECIMAL(p, s):
-- p = total number of significant digits (precision)
-- s = digits after the decimal point (scale)

-- DECIMAL(10, 2): up to 99,999,999.99
-- DECIMAL(5, 2):  up to 999.99
-- DECIMAL(18, 6): up to 999,999,999,999.999999

-- Overflow: if value exceeds precision → error
-- Truncation: if value has more decimal places than scale → truncated or rounded

SELECT CAST(123.456 AS DECIMAL(5,2));  -- Returns 123.46 (rounded, not truncated)
```

---

## Type Casting — CAST()

Standard SQL casting function.

```sql
-- Convert types explicitly
SELECT CAST('42' AS INT);
SELECT CAST(95000 AS DECIMAL(10,2));
SELECT CAST('2024-01-15' AS DATE);
SELECT CAST(NOW() AS DATE);  -- strip time component

-- Casting in expressions
SELECT
    order_id,
    CAST(amount AS INT) AS rounded_amount,    -- 1234.56 → 1234
    CAST(quantity AS DECIMAL(10,2)) / 3       -- integer division becomes decimal
FROM orders;
```

---

## TRY_CAST() — Safe Cast

Returns NULL instead of an error when the cast fails.

```sql
-- SQL Server, Snowflake, DuckDB:
SELECT TRY_CAST('abc' AS INT);    -- returns NULL (no error)
SELECT TRY_CAST('123' AS INT);    -- returns 123

-- Useful for dirty data:
SELECT
    raw_value,
    TRY_CAST(raw_value AS DECIMAL(10,2)) AS parsed_amount
FROM raw_ingestion_table;
-- Rows where parsing fails get NULL instead of crashing the query

-- PostgreSQL equivalent (no TRY_CAST):
-- Create a safe_cast function or use CASE WHEN with regex validation
```

---

## CONVERT()

SQL Server-specific casting function with format options.

```sql
-- SQL Server:
SELECT CONVERT(INT, '42');
SELECT CONVERT(VARCHAR(10), GETDATE(), 101);  -- 01/15/2024 (US date format)
SELECT CONVERT(DECIMAL(10,2), '1234.56');

-- MySQL also has CONVERT:
SELECT CONVERT('42', UNSIGNED INTEGER);
```

---

## PostgreSQL ::type Syntax

PostgreSQL shorthand for CAST:

```sql
SELECT '42'::INT;
SELECT '2024-01-15'::DATE;
SELECT '{"key": "value"}'::JSONB;
SELECT 95000::DECIMAL(10,2);
SELECT NOW()::DATE;   -- timestamp → date

-- Chained:
SELECT '3.14'::TEXT::DECIMAL(5,2);
```

---

## Timezone Storage Best Practices

```sql
-- ALWAYS store timestamps in UTC
-- Convert to user's timezone at display time, not storage time

-- Bad: storing local time
-- What timezone is '2024-01-15 09:00:00'? Nobody knows.

-- Good: store UTC
INSERT INTO events (occurred_at) VALUES ('2024-01-15 14:00:00+00:00');

-- Convert for display:
SELECT
    event_id,
    occurred_at AT TIME ZONE 'America/New_York' AS eastern_time,  -- PostgreSQL
    CONVERT_TIMEZONE('UTC', 'America/New_York', occurred_at)       -- Snowflake
FROM events;

-- BigQuery:
SELECT DATETIME(occurred_at, 'America/New_York') FROM events;
```

---

## Data Type Cheat Sheet by Dialect

| Purpose | PostgreSQL | BigQuery | Snowflake | SQL Server | MySQL |
|---|---|---|---|---|---|
| Auto-ID | SERIAL / BIGSERIAL | INT64 | NUMBER(38,0) | INT IDENTITY | INT AUTO_INCREMENT |
| Large int | BIGINT | INT64 | NUMBER(18,0) | BIGINT | BIGINT |
| Decimal money | DECIMAL(15,2) | NUMERIC(15,2) | NUMBER(15,2) | DECIMAL(15,2) | DECIMAL(15,2) |
| Variable text | VARCHAR(n) or TEXT | STRING | VARCHAR(n) | VARCHAR(n) | VARCHAR(n) |
| Fixed text | CHAR(n) | - | CHAR(n) | CHAR(n) | CHAR(n) |
| Boolean | BOOLEAN | BOOL | BOOLEAN | BIT | TINYINT(1) |
| Date only | DATE | DATE | DATE | DATE | DATE |
| Datetime | TIMESTAMP | DATETIME | TIMESTAMP_NTZ | DATETIME2 | DATETIME |
| UTC datetime | TIMESTAMPTZ | TIMESTAMP | TIMESTAMP_LTZ | DATETIMEOFFSET | - |
| JSON | JSONB / JSON | JSON | VARIANT | NVARCHAR(JSON) | JSON |

---

## Key Interview Questions

**Q: Why should you use DECIMAL instead of FLOAT for financial data?**
A: FLOAT uses binary representation which can't exactly represent most decimal fractions (e.g., 0.1 + 0.2 ≠ 0.3). DECIMAL/NUMERIC stores exact decimal digits, ensuring precise arithmetic — critical for money, tax, and financial calculations.

**Q: What is the difference between TIMESTAMP and TIMESTAMPTZ?**
A: TIMESTAMP stores date and time without timezone context — the interpretation is ambiguous. TIMESTAMPTZ (PostgreSQL) converts input to UTC on storage and back to session timezone on read. Always use TIMESTAMPTZ or equivalent to avoid timezone bugs.

**Q: CHAR vs VARCHAR — when would you use CHAR?**
A: CHAR(n) is fixed-length — always pads to n characters. Slightly faster for fixed-length codes (country codes, state abbreviations) because the DB knows the exact column width. VARCHAR is better for variable-length data — no wasted storage. In practice, the performance difference is negligible in modern databases.

**Q: What is the difference between JSON and JSONB in PostgreSQL?**
A: JSON stores the text exactly as inserted (preserves key order, duplicate keys). JSONB parses and stores in a binary format — faster to query, supports GIN indexing, removes duplicate keys, and normalizes whitespace. Always use JSONB when you need to query into the JSON structure.

**Q: What does TRY_CAST do and why is it important in data engineering?**
A: TRY_CAST returns NULL instead of raising an error when a cast fails. Critical in data engineering when processing raw ingested data with type inconsistencies — use TRY_CAST to gracefully handle bad values rather than failing the entire pipeline.

**Q: Explain DECIMAL(15, 4) — what values can it store?**
A: Up to 15 total significant digits, with 4 digits after the decimal point. Max value: 99,999,999,999.9999 (~100 billion with 4 decimal places).
