# 08 — String Functions

---

## Sample Data

```sql
CREATE TABLE contacts (
    contact_id  INT,
    full_name   VARCHAR(100),
    email       VARCHAR(150),
    phone       VARCHAR(20),
    notes       TEXT
);

INSERT INTO contacts VALUES
(1, '  Alice Smith  ', 'alice@example.com',   '(555) 123-4567', 'Senior engineer at TechCorp'),
(2, 'bob jones',       'BOB.JONES@EMAIL.COM', '555.987.6543',   'Marketing manager'),
(3, 'Carol   White',   'carol@company.org',   NULL,             NULL),
(4, 'DAVID BROWN',     'david@startup.io',    '555-555-0199',   'Sales rep; prefers email');
```

---

## CONCAT / ||

```sql
-- CONCAT: join strings together
SELECT CONCAT(first_name, ' ', last_name) AS full_name FROM employees;

-- Multiple values (NULL-safe — CONCAT ignores NULLs in most DBs)
SELECT CONCAT('Hello, ', first_name, '!') FROM employees;

-- || operator (PostgreSQL, SQLite, Oracle, BigQuery):
SELECT first_name || ' ' || last_name AS full_name FROM employees;
-- Note: in PostgreSQL, NULL || 'text' = NULL (NOT null-safe)
-- Use CONCAT() which ignores NULLs

-- CONCAT_WS: concatenate with separator (skips NULLs)
SELECT CONCAT_WS(', ', first_name, middle_name, last_name) AS full_name FROM employees;
-- If middle_name is NULL: 'Alice, Smith' (not 'Alice, , Smith')
```

---

## LENGTH / LEN

```sql
-- PostgreSQL, MySQL, BigQuery: LENGTH()
SELECT full_name, LENGTH(full_name) AS char_count FROM contacts;

-- SQL Server: LEN() (excludes trailing spaces)
SELECT full_name, LEN(full_name) AS char_count FROM contacts;

-- CHAR_LENGTH(): character count (different from byte count for multibyte chars)
SELECT LENGTH('café');       -- 5 bytes in UTF-8
SELECT CHAR_LENGTH('café');  -- 4 characters

-- OCTET_LENGTH(): byte length
SELECT OCTET_LENGTH('café'); -- 5 bytes (é = 2 bytes in UTF-8)
```

---

## UPPER / LOWER

```sql
-- Normalize case for comparisons
SELECT UPPER('hello world');   -- 'HELLO WORLD'
SELECT LOWER('HELLO World');   -- 'hello world'

-- Practical use: case-insensitive comparison
SELECT * FROM contacts WHERE LOWER(email) = LOWER('BOB.JONES@EMAIL.COM');

-- Standardize email storage:
UPDATE contacts SET email = LOWER(email);
```

---

## TRIM / LTRIM / RTRIM

```sql
-- TRIM: remove leading and trailing whitespace (or specified characters)
SELECT TRIM('  Alice Smith  ');      -- 'Alice Smith'

-- LTRIM: remove leading whitespace only
SELECT LTRIM('  Alice Smith  ');     -- 'Alice Smith  '

-- RTRIM: remove trailing whitespace only
SELECT RTRIM('  Alice Smith  ');     -- '  Alice Smith'

-- TRIM specific characters (non-whitespace):
SELECT TRIM('$' FROM '$$$100.00$'); -- '100.00' (PostgreSQL)
SELECT TRIM(BOTH '$' FROM '$100$'); -- '100'
SELECT TRIM(LEADING '#' FROM '##Header'); -- 'Header'

-- SQL Server: TRIM (SQL Server 2017+), LTRIM/RTRIM only remove spaces
-- Best practice: always TRIM on ingestion to clean user-entered data
```

---

## LPAD / RPAD

```sql
-- LPAD: pad string on the left to reach target length
SELECT LPAD('42', 5, '0');      -- '00042' (zero-pad to 5 digits)
SELECT LPAD('abc', 8, '-');     -- '-----abc'

-- RPAD: pad on the right
SELECT RPAD('hello', 10, '.');  -- 'hello.....'
SELECT RPAD('42', 5, '0');      -- '42000'

-- Use case: formatting fixed-width output, generating codes
SELECT LPAD(CAST(order_id AS TEXT), 8, '0') AS formatted_id FROM orders;
-- '00001234'
```

---

## REPLACE

```sql
-- REPLACE(string, from_text, to_text): replace all occurrences
SELECT REPLACE('Hello World', 'World', 'SQL');  -- 'Hello SQL'
SELECT REPLACE('555.987.6543', '.', '-');         -- '555-987-6543'

-- Remove characters:
SELECT REPLACE(REPLACE(phone, '(', ''), ')', '') FROM contacts;  -- strip parentheses

-- Case-sensitive in most engines
-- For case-insensitive replace: use REGEXP_REPLACE with 'i' flag
```

---

## SUBSTRING / SUBSTR

```sql
-- SUBSTRING(string, start, length):
-- Note: 1-based indexing in SQL (not 0-based)
SELECT SUBSTRING('Hello World', 1, 5);   -- 'Hello'
SELECT SUBSTRING('Hello World', 7, 5);   -- 'World'
SELECT SUBSTRING('Hello World', 7);      -- 'World' (to end of string)

-- SQL standard syntax:
SELECT SUBSTRING('Hello World' FROM 7 FOR 5);  -- 'World'

-- SUBSTR (alias used in Oracle, MySQL):
SELECT SUBSTR('Hello World', 7, 5);

-- Negative start (MySQL): counts from end
SELECT SUBSTRING('Hello World', -5, 5);  -- 'World'

-- Practical: extract domain from email
SELECT SUBSTRING(email FROM POSITION('@' IN email) + 1) AS domain FROM contacts;
```

---

## LEFT / RIGHT

```sql
-- LEFT(string, n): first n characters
SELECT LEFT('Hello World', 5);    -- 'Hello'
SELECT LEFT(email, 3) FROM contacts;  -- first 3 chars of email

-- RIGHT(string, n): last n characters
SELECT RIGHT('Hello World', 5);   -- 'World'

-- Extract file extension:
SELECT RIGHT(filename, POSITION('.' IN REVERSE(filename)) - 1) AS extension FROM files;

-- Dialect support: PostgreSQL, MySQL, SQL Server, BigQuery all support LEFT/RIGHT
-- Snowflake: also supported
```

---

## POSITION / CHARINDEX / INSTR

Find the position of a substring within a string (1-based, 0 if not found):

```sql
-- PostgreSQL / BigQuery / MySQL: POSITION
SELECT POSITION('@' IN 'alice@example.com');  -- 6

-- SQL Server: CHARINDEX(substring, string, [start])
SELECT CHARINDEX('@', 'alice@example.com');  -- 6

-- MySQL / Oracle / Snowflake: INSTR
SELECT INSTR('alice@example.com', '@');      -- 6

-- Practical: extract username from email
SELECT SUBSTRING(email, 1, POSITION('@' IN email) - 1) AS username FROM contacts;
-- 'alice' from 'alice@example.com'
```

---

## SPLIT_PART / STRING_SPLIT

```sql
-- PostgreSQL: SPLIT_PART(string, delimiter, field_number)
SELECT SPLIT_PART('alice@example.com', '@', 1);  -- 'alice'
SELECT SPLIT_PART('alice@example.com', '@', 2);  -- 'example.com'
SELECT SPLIT_PART('2024-01-15', '-', 2);          -- '01' (month)

-- BigQuery: SPLIT returns an array, index with [offset]
SELECT SPLIT('alice@example.com', '@')[OFFSET(0)];  -- 'alice'
SELECT SPLIT('alice@example.com', '@')[SAFE_OFFSET(1)];  -- 'example.com'

-- Snowflake: SPLIT_PART (same as PostgreSQL)
SELECT SPLIT_PART('alice@example.com', '@', 1);

-- SQL Server: STRING_SPLIT returns a table
SELECT value FROM STRING_SPLIT('alice@example.com', '@');
-- Use WITH ORDINALITY or ROW_NUMBER for positional access (2022+)
```

---

## REGEXP_REPLACE

```sql
-- Replace matches of a regex pattern
-- PostgreSQL:
SELECT REGEXP_REPLACE('Phone: (555) 123-4567', '[^0-9]', '', 'g');
-- 'g' flag = replace all occurrences → '5551234567'

SELECT REGEXP_REPLACE('hello_world_2024', '_', ' ', 'g');  -- 'hello world 2024'

-- Snowflake / MySQL:
SELECT REGEXP_REPLACE('(555) 123-4567', '[^0-9]', '');

-- BigQuery:
SELECT REGEXP_REPLACE('(555) 123-4567', r'[^0-9]', '');

-- SQL Server: no native REGEXP_REPLACE (use TRANSLATE or CLR functions)
-- Workaround: chain multiple REPLACE() calls for simple cases

-- Flags: g=global, i=case-insensitive (PostgreSQL uses 'gi' or 'i')
```

---

## REGEXP_EXTRACT / REGEXP_SUBSTR

```sql
-- BigQuery: REGEXP_EXTRACT(value, pattern) — returns first capture group
SELECT REGEXP_EXTRACT('Order #12345 processed', r'#(\d+)');  -- '12345'

-- PostgreSQL: REGEXP_MATCH returns array, REGEXP_SUBSTR returns string (v15+)
SELECT (REGEXP_MATCH('Order #12345', '#(\d+)'))[1];  -- '12345'

-- Snowflake: REGEXP_SUBSTR
SELECT REGEXP_SUBSTR('Order #12345', '[0-9]+');  -- '12345'

-- MySQL: REGEXP_SUBSTR (8.0+)
SELECT REGEXP_SUBSTR('Order #12345', '[0-9]+');

-- SQL Server: no native — use PATINDEX + SUBSTRING workaround
```

---

## REGEXP_LIKE / REGEXP_CONTAINS

```sql
-- Test if string matches a pattern:

-- PostgreSQL: ~ (case-sensitive), ~* (case-insensitive)
SELECT * FROM contacts WHERE email ~ '^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$';

-- BigQuery: REGEXP_CONTAINS
SELECT REGEXP_CONTAINS('alice@example.com', r'^[\w.]+@[\w.]+\.[a-z]{2,}$');  -- TRUE

-- Snowflake: REGEXP_LIKE or RLIKE
SELECT REGEXP_LIKE('alice@example.com', '^[a-zA-Z0-9.]+@[a-zA-Z0-9.]+\\.[a-z]{2,}$');

-- MySQL: REGEXP or RLIKE
SELECT * FROM contacts WHERE email REGEXP '^[a-zA-Z0-9.]+@[a-zA-Z0-9.]+\\.[a-z]{2,}$';

-- SQL Server: no native REGEXP — use LIKE with limited patterns
```

---

## STRING_AGG / LISTAGG / GROUP_CONCAT

Aggregate multiple rows of strings into a single delimited string:

```sql
-- PostgreSQL / BigQuery / SQL Server 2017+: STRING_AGG
SELECT
    department,
    STRING_AGG(name, ', ' ORDER BY name) AS employees
FROM employees
GROUP BY department;
-- Engineering → 'Alice, Carol, Frank'

-- Snowflake / Oracle: LISTAGG
SELECT department, LISTAGG(name, ', ') WITHIN GROUP (ORDER BY name)
FROM employees
GROUP BY department;

-- MySQL: GROUP_CONCAT
SELECT department, GROUP_CONCAT(name ORDER BY name SEPARATOR ', ')
FROM employees
GROUP BY department;

-- With DISTINCT:
SELECT STRING_AGG(DISTINCT category, ', ' ORDER BY category) FROM orders;
```

---

## REPEAT

```sql
SELECT REPEAT('ab', 3);    -- 'ababab'
SELECT REPEAT('-', 20);    -- '--------------------'

-- Use case: generate separator lines in reports
SELECT
    report_title,
    REPEAT('=', LENGTH(report_title)) AS underline
FROM reports;
```

---

## REVERSE

```sql
SELECT REVERSE('Hello');  -- 'olleH'

-- Palindrome check:
SELECT word FROM words WHERE word = REVERSE(word);

-- Right-to-left position search:
SELECT
    filename,
    -- find last dot (for extension extraction)
    LENGTH(filename) - POSITION('.' IN REVERSE(filename)) + 1 AS last_dot_pos
FROM files;
```

---

## INITCAP / PROPER

```sql
-- PostgreSQL: INITCAP — capitalize first letter of each word
SELECT INITCAP('hello world sql');    -- 'Hello World Sql'
SELECT INITCAP(LOWER('JOHN DOE'));    -- 'John Doe'

-- Snowflake: INITCAP also supported
-- BigQuery: no native — use REGEXP_REPLACE + UPPER workaround
-- SQL Server: no native — use a user-defined function or UPPER(LEFT(col,1)) + LOWER(SUBSTRING(col,2,...))

-- Practical: normalize messy name data
UPDATE contacts SET full_name = INITCAP(LOWER(TRIM(full_name)));
```

---

## Unicode & Encoding Basics

```sql
-- SQL databases store text in a character set/encoding
-- Most modern systems use UTF-8

-- ASCII range: 0-127 (single byte, same in all encodings)
-- Non-ASCII: 'é', 'ñ', '中', '🎉' require multiple bytes in UTF-8

-- Character functions:
SELECT ASCII('A');           -- 65 (ASCII code)
SELECT CHR(65);              -- 'A' (PostgreSQL)
SELECT CHAR(65);             -- 'A' (SQL Server, MySQL)

-- Byte length vs character length:
SELECT LENGTH('café');       -- may differ by function and encoding
SELECT CHAR_LENGTH('café');  -- 4 characters always

-- Collation: rules for string comparison (case, accent, locale)
-- 'CASE INSENSITIVE' collation: 'apple' = 'Apple' = 'APPLE'
-- PostgreSQL: SET collation per column or use citext extension
-- MySQL: utf8mb4_general_ci is case-insensitive (ci = case insensitive)
-- SQL Server: SQL_Latin1_General_CP1_CI_AS is case-insensitive
```

---

## String Functions Cheat Sheet by Dialect

| Function | PostgreSQL | BigQuery | Snowflake | SQL Server | MySQL |
|---|---|---|---|---|---|
| Concat | `\|\|` or CONCAT | CONCAT or `\|\|` | `\|\|` or CONCAT | + or CONCAT | CONCAT |
| Length | LENGTH | LENGTH | LENGTH | LEN | LENGTH |
| Substring | SUBSTRING or SUBSTR | SUBSTR | SUBSTRING | SUBSTRING | SUBSTRING |
| Find position | POSITION / STRPOS | INSTR | POSITION / CHARINDEX | CHARINDEX | INSTR |
| Split | SPLIT_PART | SPLIT | SPLIT_PART | STRING_SPLIT | SUBSTRING_INDEX |
| Regex replace | REGEXP_REPLACE | REGEXP_REPLACE | REGEXP_REPLACE | — | REGEXP_REPLACE |
| Regex match | ~ / REGEXP_MATCH | REGEXP_CONTAINS | RLIKE | — | REGEXP |
| Title case | INITCAP | — | INITCAP | — | — |
| Agg to string | STRING_AGG | STRING_AGG | LISTAGG | STRING_AGG | GROUP_CONCAT |

---

## Key Interview Questions

**Q: What is the difference between LENGTH and CHAR_LENGTH?**
A: LENGTH returns the byte count, CHAR_LENGTH returns the character count. They differ for multibyte characters (UTF-8 emoji, accented chars). For example, 'café' is 4 characters but 5 bytes in UTF-8. Use CHAR_LENGTH when counting user-visible characters.

**Q: How do you safely extract a domain from an email address in SQL?**
A: `SUBSTRING(email FROM POSITION('@' IN email) + 1)` in PostgreSQL, or `SPLIT_PART(email, '@', 2)` which is cleaner. Always handle edge cases (no '@' → POSITION returns 0).

**Q: What does STRING_AGG do and what is the equivalent in different databases?**
A: STRING_AGG aggregates string values from multiple rows into a single delimited string. BigQuery/PostgreSQL/SQL Server 2017+: STRING_AGG. Snowflake/Oracle: LISTAGG. MySQL: GROUP_CONCAT. All support ordering within the aggregation.

**Q: How is REGEXP_REPLACE useful in data cleaning?**
A: It removes or replaces patterns — e.g., strip all non-numeric characters from phone numbers: `REGEXP_REPLACE(phone, '[^0-9]', '', 'g')`. Far cleaner than chaining multiple REPLACE() calls.

**Q: What is the difference between NULL handling in || vs CONCAT()?**
A: In PostgreSQL, `NULL || 'text'` returns NULL (NULL propagates). `CONCAT(NULL, 'text')` returns 'text' (NULL treated as empty string). For safe concatenation, use CONCAT() or COALESCE(col, '').
