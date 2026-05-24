# 20 — JSON & Semi-Structured Data

---

## JSON Basics

JSON (JavaScript Object Notation) is the dominant format for semi-structured data in modern pipelines. SQL engines increasingly support querying JSON natively.

```json
{
  "user_id": 42,
  "name": "Alice",
  "tags": ["sql", "python", "data"],
  "address": {
    "city": "New York",
    "zip": "10001"
  },
  "orders": [
    {"order_id": 101, "amount": 1200.00},
    {"order_id": 102, "amount": 350.00}
  ]
}
```

---

## PostgreSQL JSONB Operators

JSONB is the binary-parsed version — faster to query, supports indexing. Prefer JSONB over JSON.

```sql
CREATE TABLE api_logs (id INT, payload JSONB);
INSERT INTO api_logs VALUES
(1, '{"user_id":42,"action":"login","meta":{"ip":"1.2.3.4","browser":"Chrome"}}'),
(2, '{"user_id":99,"action":"purchase","meta":{"ip":"5.6.7.8"},"amount":150.00}');

-- -> returns JSON value (maintains JSON type):
SELECT payload -> 'user_id' FROM api_logs;       -- 42  (JSON integer)

-- ->> returns TEXT value:
SELECT payload ->> 'user_id' FROM api_logs;      -- '42' (text)
SELECT payload ->> 'action'  FROM api_logs;      -- 'login', 'purchase'

-- Nested path -> then ->:
SELECT payload -> 'meta' ->> 'ip' FROM api_logs;  -- '1.2.3.4'

-- #> path operator (returns JSON):
SELECT payload #> '{meta,browser}' FROM api_logs;

-- #>> path operator (returns text):
SELECT payload #>> '{meta,browser}' FROM api_logs;  -- 'Chrome'

-- Containment @>: does the left include the right?
SELECT * FROM api_logs WHERE payload @> '{"action": "login"}';

-- Existence ?: does key exist?
SELECT * FROM api_logs WHERE payload ? 'amount';

-- ?| exists any key:
SELECT * FROM api_logs WHERE payload ?| ARRAY['amount', 'discount'];

-- ?& exists all keys:
SELECT * FROM api_logs WHERE payload ?& ARRAY['user_id', 'action'];

-- Index for JSONB queries:
CREATE INDEX ON api_logs USING GIN (payload);         -- general JSONB indexing
CREATE INDEX ON api_logs USING GIN (payload jsonb_path_ops);  -- more efficient for @>
```

---

## JSON_EXTRACT (MySQL, BigQuery)

```sql
-- MySQL:
SELECT JSON_EXTRACT('{"user_id":42,"name":"Alice"}', '$.user_id');   -- 42
SELECT JSON_EXTRACT('{"meta":{"ip":"1.2.3.4"}}', '$.meta.ip');       -- "1.2.3.4"
SELECT '{"user_id":42}' ->> '$.user_id';  -- inline operator in MySQL 5.7+

-- BigQuery:
SELECT JSON_EXTRACT('{"user_id":42,"name":"Alice"}', '$.user_id');   -- 42
SELECT JSON_EXTRACT_SCALAR('{"user_id":42}', '$.user_id');           -- '42' (string)
-- JSON_EXTRACT returns JSON; JSON_EXTRACT_SCALAR returns STRING
```

---

## JSON_VALUE and JSON_QUERY (SQL Server)

```sql
-- JSON_VALUE: extracts a scalar value as NVARCHAR
SELECT JSON_VALUE('{"user_id":42,"name":"Alice"}', '$.user_id');   -- '42'
SELECT JSON_VALUE('{"meta":{"ip":"1.2.3.4"}}', '$.meta.ip');       -- '1.2.3.4'

-- JSON_QUERY: extracts an object or array (not scalar)
SELECT JSON_QUERY('{"meta":{"ip":"1.2.3.4"}}', '$.meta');          -- '{"ip":"1.2.3.4"}'
SELECT JSON_QUERY('{"tags":["sql","python"]}', '$.tags');           -- '["sql","python"]'

-- Parse JSON to table columns (OPENJSON):
SELECT *
FROM OPENJSON('{"user_id":42,"name":"Alice"}')
WITH (user_id INT '$.user_id', name NVARCHAR(100) '$.name');
```

---

## JSON_ARRAYAGG and JSON_OBJECTAGG

Aggregate rows into JSON arrays or objects:

```sql
-- PostgreSQL: JSON_AGG, JSON_OBJECT_AGG
SELECT
    department,
    JSON_AGG(name ORDER BY name) AS employees_array,
    JSON_OBJECT_AGG(name, salary) AS name_salary_map
FROM employees
GROUP BY department;

-- MySQL 8.0+:
SELECT department,
    JSON_ARRAYAGG(name) AS employees,
    JSON_OBJECTAGG(name, salary) AS salary_map
FROM employees
GROUP BY department;

-- BigQuery:
SELECT department,
    TO_JSON_STRING(ARRAY_AGG(name)) AS employees_json
FROM employees
GROUP BY department;

-- Snowflake:
SELECT department,
    ARRAY_AGG(name) AS employees_array,   -- returns ARRAY type
    OBJECT_AGG(name, salary) AS salary_map  -- returns OBJECT type
FROM employees
GROUP BY department;
```

---

## PARSE_JSON (Snowflake)

```sql
-- Parse a string into Snowflake's VARIANT type:
SELECT PARSE_JSON('{"user_id":42,"action":"login"}');

-- Access fields with colon : notation:
SELECT
    PARSE_JSON(payload_col):user_id::INT AS user_id,
    PARSE_JSON(payload_col):action::STRING AS action
FROM raw_table;

-- Or if the column is already VARIANT:
SELECT
    v:user_id::INT   AS user_id,
    v:action::STRING AS action,
    v:meta:ip::STRING AS ip_address    -- nested path
FROM variant_table;

-- Array element access:
SELECT v:tags[0]::STRING AS first_tag FROM variant_table;
```

---

## JSON_TABLE (MySQL, Oracle)

Converts a JSON array into relational rows:

```sql
-- MySQL:
SELECT jt.*
FROM orders,
     JSON_TABLE(
         items_json,
         '$[*]' COLUMNS (
             product_id   INT    PATH '$.product_id',
             product_name VARCHAR(100) PATH '$.name',
             quantity     INT    PATH '$.qty'
         )
     ) AS jt;

-- Expands: [{"product_id":1,"name":"Laptop","qty":2},{"product_id":2,"name":"Mouse","qty":3}]
-- Into: (1, 'Laptop', 2), (2, 'Mouse', 3)
```

---

## ARRAY Handling

```sql
-- PostgreSQL ARRAY:
CREATE TABLE user_tags (user_id INT, tags TEXT[]);
INSERT INTO user_tags VALUES (1, ARRAY['sql','python','data']);

-- Query inside array:
SELECT * FROM user_tags WHERE 'sql' = ANY(tags);
SELECT * FROM user_tags WHERE tags @> ARRAY['sql','python'];  -- contains both

-- Array functions:
SELECT ARRAY_LENGTH(tags, 1) AS tag_count FROM user_tags;
SELECT ARRAY_APPEND(tags, 'ml') AS new_tags FROM user_tags;
SELECT UNNEST(tags) AS tag FROM user_tags;   -- expand to rows

-- BigQuery ARRAY:
SELECT user_id, tag
FROM user_tags, UNNEST(tags) AS tag;   -- or CROSS JOIN UNNEST(tags)

-- Check if array contains value:
SELECT user_id FROM user_tags WHERE 'sql' IN UNNEST(tags);  -- BigQuery
```

---

## UNNEST

Expands an array column into multiple rows:

```sql
-- PostgreSQL: UNNEST
SELECT user_id, UNNEST(tags) AS tag FROM user_tags;
-- user_id=1 expands to 3 rows: (1,'sql'), (1,'python'), (1,'data')

-- With ordinality (position in array):
SELECT user_id, tag, position
FROM user_tags, UNNEST(tags) WITH ORDINALITY AS t(tag, position);

-- BigQuery:
SELECT user_id, tag
FROM user_tags
CROSS JOIN UNNEST(tags) AS tag;

-- Or using comma:
SELECT user_id, tag
FROM user_tags, UNNEST(tags) AS tag;

-- Warning: UNNEST multiplies rows
-- If user has 3 tags and 2 orders, joining both UNNEST results → 6 rows per user
-- Always be careful about row multiplication when unnesting multiple arrays
```

---

## STRUCT / RECORD (BigQuery)

Nested structured types:

```sql
-- BigQuery: STRUCT is like a named tuple
SELECT
    STRUCT('Alice' AS name, 42 AS age) AS user_info;

-- Table with nested STRUCT:
CREATE TABLE orders (
    order_id INT64,
    customer STRUCT<name STRING, email STRING, city STRING>,
    items    ARRAY<STRUCT<product STRING, qty INT64, price FLOAT64>>
);

-- Query nested STRUCT:
SELECT order_id, customer.name, customer.city FROM orders;

-- Query nested ARRAY of STRUCT:
SELECT
    order_id,
    item.product,
    item.qty
FROM orders, UNNEST(items) AS item;
```

---

## FLATTEN() in Snowflake

Expands a VARIANT array or object into rows:

```sql
-- Snowflake: FLATTEN lateral flattens nested arrays
CREATE TABLE events (raw_event VARIANT);
INSERT INTO events VALUES
(PARSE_JSON('{"user_id":1,"items":[{"id":10,"price":100},{"id":11,"price":200}]}'));

-- Flatten the items array:
SELECT
    e.raw_event:user_id::INT AS user_id,
    f.value:id::INT           AS item_id,
    f.value:price::DECIMAL    AS price,
    f.index                   AS position
FROM events e,
     LATERAL FLATTEN(input => e.raw_event:items) f;

-- Result: 2 rows for user_id=1 (one per item)
-- f.value: the flattened element
-- f.index: position in array (0-based)
-- f.key: for objects, the key name
-- f.path: full path to the element
```

---

## Semi-Structured Data Best Practices

```sql
-- 1. Extract frequently queried fields into typed columns at landing:
CREATE TABLE events AS
SELECT
    raw:user_id::INT AS user_id,
    raw:event_type::STRING AS event_type,
    raw:occurred_at::TIMESTAMP AS occurred_at,
    raw                         AS raw_payload  -- keep original for other fields
FROM raw_events;

-- 2. Use GIN index on JSONB columns (PostgreSQL):
CREATE INDEX ON events USING GIN (raw_payload);

-- 3. Don't store large arrays in a single cell — UNNEST during ETL
-- 4. Pre-parse VARIANT in Snowflake for frequently queried fields
-- 5. In BigQuery, define schema for repeated/nested fields instead of JSON strings
```

---

## Schema-on-Read vs Schema-on-Write

```sql
-- Schema-on-write (RDBMS, DWH): schema enforced at write time
-- → Data must conform before storage
-- → Fast queries, strict types
-- → Inflexible to schema changes

-- Schema-on-read (Data Lake, JSON, CSV): schema applied at query time
-- → Any data accepted in raw form
-- → Flexible, but parsing overhead at query time
-- → Can evolve schema without modifying stored data

-- Lakehouse (Delta/Iceberg): schema enforcement at write + schema evolution support
-- Best of both: ACID + flexible schema evolution
```

---

## File Formats

### Parquet
```
- Columnar binary format
- Open source (Apache)
- Column-level compression + encoding
- Row groups (horizontal partitions within file)
- Column chunks (vertical): each column stored separately
- Statistics per row group: min, max, null count (enables predicate pushdown)
- Supports nested types (lists, maps, structs)
- Default in Spark, BigQuery external tables, Iceberg, Delta Lake
```

### ORC
```
- Columnar binary format (Optimized Row Columnar)
- Originally from Hive ecosystem
- Better compression than Parquet for some workloads
- ACID support in Hive
- Stripe = horizontal chunk; column in stripe = vertical
- Built-in index: min, max, bloom filter per stripe
- Default in Hive, supported in Spark
```

### Avro
```
- Row-based binary format
- Open source (Apache)
- Schema stored in file header (self-describing)
- Excellent for schema evolution (add/remove/rename fields)
- Schema registry compatible (Confluent Schema Registry for Kafka)
- Good for streaming (write records incrementally)
- Not columnar → slower for analytics, but fast for row-level reads
- Common format in Kafka producers/consumers
```

---

## Compression Codecs

| Codec | Ratio | Speed | CPU | Use Case |
|---|---|---|---|---|
| Snappy | Medium | Very fast | Low | Spark default, real-time |
| Gzip | High | Slow | High | Cold storage, network transfer |
| Zstd | High | Fast | Medium | Parquet default, balanced |
| LZ4 | Low | Fastest | Very low | Hot data, low-latency |
| Brotli | Highest | Slowest | Very high | Maximum compression |

```sql
-- Set compression in Spark:
spark.conf.set("spark.sql.parquet.compression.codec", "zstd")

-- In Snowflake: managed automatically (no manual setting)
-- In BigQuery: LZ4 internally (not user-configurable)
-- In Redshift: per-column encoding (see section 23)
```

---

## Key Interview Questions

**Q: What is the difference between JSON and JSONB in PostgreSQL?**
A: JSON stores the text representation exactly — preserves key order and duplicate keys. JSONB parses and stores a binary format — faster to query, removes duplicate keys, normalizes whitespace, supports GIN indexing. Always use JSONB for querying; use JSON only if you need exact text preservation.

**Q: What is the -> vs ->> operator in PostgreSQL?**
A: `->` extracts a JSON value and returns it as JSON type (e.g., integer stays integer, object stays object). `->>` extracts and returns the value as TEXT. Use `->` for further JSON navigation, `->>` when you need the final scalar value as text.

**Q: What is the difference between Parquet and Avro and when do you use each?**
A: Parquet is columnar — ideal for analytics (read only needed columns, excellent compression). Avro is row-based with excellent schema evolution — ideal for streaming/messaging (Kafka). Use Parquet for data lake analytics storage, Avro for Kafka topics and schema registry integration.

**Q: What is FLATTEN in Snowflake and when do you need it?**
A: FLATTEN (LATERAL FLATTEN) explodes a nested VARIANT array or object into multiple rows — one row per element. You need it whenever you have nested arrays in semi-structured data that need to be analyzed as individual rows (e.g., order items within an order event).

**Q: What does UNNEST do and what risk should you be aware of?**
A: UNNEST expands an array column into multiple rows. The risk is row multiplication — unnesting an array of 3 items on a table joined to another table multiplies rows 3x. Always be explicit about which table drives the UNNEST and avoid accidentally joining multiple UNNEST operations without aggregation.

**Q: What compression codec should you use for Parquet files?**
A: Zstd is the best default — good compression ratio with fast decompression, now Parquet's recommended default. Use Snappy for hot data needing very fast reads with low CPU overhead. Use Gzip when maximum compression is needed (cold storage, bandwidth-limited transfers).
