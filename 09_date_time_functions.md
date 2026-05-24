# 09 — Date & Time Functions

---

## Sample Data Setup

```sql
CREATE TABLE events (
    event_id    INT,
    event_name  VARCHAR(100),
    started_at  TIMESTAMPTZ,
    ended_at    TIMESTAMPTZ,
    region      VARCHAR(50)
);

INSERT INTO events VALUES
(1, 'Product Launch',  '2024-01-15 09:00:00+00', '2024-01-15 11:30:00+00', 'US'),
(2, 'Sales Kick-off',  '2024-02-01 14:00:00+00', '2024-02-01 16:00:00+00', 'EU'),
(3, 'Annual Review',   '2024-03-20 10:00:00+00', '2024-03-20 17:00:00+00', 'US'),
(4, 'Q2 Planning',     '2024-04-01 08:00:00+00', '2024-04-01 12:00:00+00', 'APAC');
```

---

## NOW() / CURRENT_TIMESTAMP

Returns current date and time with timezone.

```sql
-- All equivalent in PostgreSQL:
SELECT NOW();                  -- 2024-05-24 13:45:00.123456+00
SELECT CURRENT_TIMESTAMP;      -- same (SQL standard)
SELECT CURRENT_TIMESTAMP(0);   -- rounds to seconds

-- Snowflake:
SELECT CURRENT_TIMESTAMP();    -- includes timezone

-- BigQuery:
SELECT CURRENT_TIMESTAMP();    -- returns TIMESTAMP (UTC)

-- MySQL:
SELECT NOW();        -- without timezone
SELECT SYSDATE();    -- time at which each row is evaluated (differs from NOW in triggers)
```

---

## CURRENT_DATE

Returns today's date without time component.

```sql
SELECT CURRENT_DATE;           -- 2024-05-24 (DATE type)
SELECT CURRENT_DATE + 7;       -- 7 days from now (PostgreSQL)
SELECT CURRENT_DATE - INTERVAL '1 month';  -- one month ago

-- MySQL:
SELECT CURDATE();

-- BigQuery / Snowflake: CURRENT_DATE() or CURRENT_DATE
```

---

## CURRENT_TIME

```sql
SELECT CURRENT_TIME;           -- 13:45:00.123456+00 (PostgreSQL)
SELECT CURRENT_TIME(0);        -- 13:45:00 (without microseconds)
```

---

## DATE_TRUNC()

Truncates a timestamp to the specified unit. **Most used date function in data engineering.**

```sql
-- PostgreSQL / BigQuery / Snowflake / DuckDB:
SELECT DATE_TRUNC('year',    started_at) FROM events;  -- 2024-01-01 00:00:00
SELECT DATE_TRUNC('month',   started_at) FROM events;  -- 2024-01-01 00:00:00
SELECT DATE_TRUNC('week',    started_at) FROM events;  -- 2024-01-15 00:00:00 (Monday)
SELECT DATE_TRUNC('day',     started_at) FROM events;  -- 2024-01-15 00:00:00
SELECT DATE_TRUNC('hour',    started_at) FROM events;  -- 2024-01-15 09:00:00
SELECT DATE_TRUNC('minute',  started_at) FROM events;
SELECT DATE_TRUNC('quarter', started_at) FROM events;  -- 2024-01-01 (Q1 start)

-- Grouping by month (very common pattern):
SELECT
    DATE_TRUNC('month', started_at) AS month,
    COUNT(*) AS events
FROM events
GROUP BY DATE_TRUNC('month', started_at)
ORDER BY month;

-- SQL Server equivalent: DATETRUNC (SQL Server 2022+) or:
SELECT DATEFROMPARTS(YEAR(started_at), MONTH(started_at), 1) AS month_start;
```

---

## EXTRACT()

Extracts a specific part (year, month, day, hour…) from a timestamp. Returns a number.

```sql
SELECT EXTRACT(YEAR   FROM started_at) AS yr   FROM events;
SELECT EXTRACT(MONTH  FROM started_at) AS mo   FROM events;
SELECT EXTRACT(DAY    FROM started_at) AS dy   FROM events;
SELECT EXTRACT(HOUR   FROM started_at) AS hr   FROM events;
SELECT EXTRACT(MINUTE FROM started_at) AS mn   FROM events;
SELECT EXTRACT(DOW    FROM started_at) AS day_of_week FROM events;  -- 0=Sun, 6=Sat (PostgreSQL)
SELECT EXTRACT(WEEK   FROM started_at) AS week_num    FROM events;
SELECT EXTRACT(EPOCH  FROM started_at) AS unix_ts     FROM events;  -- seconds since 1970-01-01

-- Filtering by part:
SELECT * FROM events WHERE EXTRACT(MONTH FROM started_at) = 1;  -- January events
SELECT * FROM events WHERE EXTRACT(DOW   FROM started_at) IN (1,2,3,4,5);  -- weekdays
```

---

## DATE_PART()

Functionally equivalent to EXTRACT in PostgreSQL/Snowflake. Returns float8.

```sql
-- PostgreSQL:
SELECT DATE_PART('year',  started_at) FROM events;
SELECT DATE_PART('month', started_at) FROM events;
SELECT DATE_PART('epoch', started_at) FROM events;  -- UNIX timestamp

-- Snowflake: same as PostgreSQL
-- BigQuery: uses EXTRACT (DATE_PART is not available)
```

---

## DATEADD() / Interval Arithmetic

Add or subtract a duration from a date/timestamp:

```sql
-- SQL Server / Snowflake:
SELECT DATEADD(day,   7,  started_at) AS plus_7_days   FROM events;
SELECT DATEADD(month, 3,  started_at) AS plus_3_months  FROM events;
SELECT DATEADD(year, -1,  started_at) AS last_year       FROM events;
SELECT DATEADD(hour,  2,  started_at) AS plus_2_hours   FROM events;

-- PostgreSQL: use INTERVAL keyword
SELECT started_at + INTERVAL '7 days'   AS plus_7_days  FROM events;
SELECT started_at - INTERVAL '1 month'  AS minus_1_mo   FROM events;
SELECT started_at + INTERVAL '2 hours'  AS plus_2h      FROM events;

-- BigQuery:
SELECT DATETIME_ADD(started_at, INTERVAL 7 DAY)   AS plus_7_days   FROM events;
SELECT DATE_ADD(CURRENT_DATE, INTERVAL 1 MONTH)   AS next_month;

-- MySQL: DATE_ADD / TIMESTAMPADD
SELECT DATE_ADD(started_at, INTERVAL 7 DAY) FROM events;
SELECT TIMESTAMPADD(MONTH, 3, started_at)   FROM events;
```

---

## DATEDIFF()

Calculate the difference between two dates:

```sql
-- SQL Server / Snowflake / MySQL:
SELECT DATEDIFF(day,    '2024-01-01', '2024-12-31') AS days;    -- 365
SELECT DATEDIFF(month,  '2024-01-01', '2024-12-31') AS months;  -- 11
SELECT DATEDIFF(year,   '2020-01-01', '2024-01-01') AS years;   -- 4

-- PostgreSQL: subtract dates directly
SELECT '2024-12-31'::DATE - '2024-01-01'::DATE AS days;  -- 365 (integer)
SELECT AGE('2024-12-31', '2024-01-01');  -- '11 mons 30 days' (interval)
SELECT EXTRACT(DAY FROM (ended_at - started_at)) AS duration_days FROM events;

-- BigQuery:
SELECT DATE_DIFF('2024-12-31', '2024-01-01', DAY)   AS days;
SELECT DATE_DIFF('2024-12-31', '2024-01-01', MONTH) AS months;

-- Duration of events:
SELECT
    event_name,
    EXTRACT(EPOCH FROM (ended_at - started_at))/3600 AS duration_hours
FROM events;
```

---

## TO_DATE()

Parse a string into a DATE type:

```sql
-- PostgreSQL:
SELECT TO_DATE('15-01-2024', 'DD-MM-YYYY');  -- 2024-01-15
SELECT TO_DATE('January 15, 2024', 'Month DD, YYYY');

-- Oracle / Snowflake:
SELECT TO_DATE('2024-01-15', 'YYYY-MM-DD');

-- MySQL / SQL Server: use CAST or CONVERT
SELECT CAST('2024-01-15' AS DATE);
SELECT CONVERT(DATE, '2024-01-15');

-- Best practice: use ISO 8601 format 'YYYY-MM-DD' which is unambiguous
```

---

## TO_TIMESTAMP()

```sql
-- PostgreSQL:
SELECT TO_TIMESTAMP('2024-01-15 09:30:00', 'YYYY-MM-DD HH24:MI:SS');
SELECT TO_TIMESTAMP(1705312200);  -- UNIX timestamp → timestamptz

-- Snowflake:
SELECT TO_TIMESTAMP('2024-01-15 09:30:00');
SELECT TO_TIMESTAMP(1705312200);

-- BigQuery:
SELECT TIMESTAMP('2024-01-15 09:30:00');
SELECT TIMESTAMP_SECONDS(1705312200);  -- UNIX seconds → TIMESTAMP
SELECT TIMESTAMP_MILLIS(1705312200000);  -- UNIX milliseconds
```

---

## TO_CHAR() / FORMAT()

Format a date or number as a string:

```sql
-- PostgreSQL: TO_CHAR(value, format)
SELECT TO_CHAR(CURRENT_DATE, 'YYYY-MM-DD');       -- '2024-01-15'
SELECT TO_CHAR(CURRENT_DATE, 'Month DD, YYYY');   -- 'January 15, 2024'
SELECT TO_CHAR(CURRENT_DATE, 'YYYYMMDD');         -- '20240115'
SELECT TO_CHAR(CURRENT_TIMESTAMP, 'HH24:MI:SS');  -- '09:30:00'
SELECT TO_CHAR(CURRENT_DATE, 'Day');              -- 'Monday   '
SELECT TO_CHAR(1234567.89, '$999,999,999.00');    -- '$1,234,567.89'

-- SQL Server:
SELECT FORMAT(GETDATE(), 'yyyy-MM-dd');           -- '2024-01-15'
SELECT FORMAT(GETDATE(), 'MMMM dd, yyyy');        -- 'January 15, 2024'
SELECT FORMAT(1234567.89, 'C', 'en-US');          -- '$1,234,567.89'

-- BigQuery:
SELECT FORMAT_DATE('%Y-%m-%d', CURRENT_DATE);
SELECT FORMAT_TIMESTAMP('%Y-%m-%dT%H:%M:%S', CURRENT_TIMESTAMP);

-- Snowflake: TO_CHAR (same format as PostgreSQL mostly)
```

---

## LAST_DAY() / EOMONTH()

```sql
-- MySQL / Oracle / BigQuery: LAST_DAY
SELECT LAST_DAY('2024-02-01');   -- '2024-02-29' (leap year!)
SELECT LAST_DAY(CURRENT_DATE);   -- last day of current month

-- SQL Server: EOMONTH
SELECT EOMONTH('2024-02-01');    -- '2024-02-29'
SELECT EOMONTH(GETDATE(), 1);    -- last day of next month

-- PostgreSQL: no built-in — compute it:
SELECT DATE_TRUNC('month', CURRENT_DATE) + INTERVAL '1 month' - INTERVAL '1 day';
-- or:
SELECT (DATE_TRUNC('month', CURRENT_DATE) + INTERVAL '1 month - 1 day')::DATE;

-- Snowflake:
SELECT LAST_DAY(CURRENT_DATE);
SELECT LAST_DAY(CURRENT_DATE, 'QUARTER');  -- last day of current quarter
```

---

## DAY / MONTH / YEAR Functions

```sql
-- PostgreSQL: use EXTRACT
SELECT EXTRACT(YEAR  FROM CURRENT_DATE) AS year;
SELECT EXTRACT(MONTH FROM CURRENT_DATE) AS month;
SELECT EXTRACT(DAY   FROM CURRENT_DATE) AS day;

-- SQL Server / MySQL / Snowflake: dedicated functions
SELECT YEAR(started_at)   FROM events;
SELECT MONTH(started_at)  FROM events;
SELECT DAY(started_at)    FROM events;

-- BigQuery:
SELECT EXTRACT(YEAR  FROM started_at);
SELECT EXTRACT(MONTH FROM started_at);
```

---

## DAYOFWEEK / DAYOFYEAR

```sql
-- MySQL:
SELECT DAYOFWEEK(CURRENT_DATE);   -- 1=Sun, 7=Sat
SELECT DAYOFYEAR(CURRENT_DATE);   -- 1-366

-- SQL Server:
SELECT DATEPART(WEEKDAY, GETDATE());   -- 1=Sun, 7=Sat (locale-dependent)
SELECT DATEPART(DAYOFYEAR, GETDATE()); -- 1-366

-- PostgreSQL:
SELECT EXTRACT(DOW  FROM CURRENT_DATE);  -- 0=Sun, 6=Sat
SELECT EXTRACT(ISODOW FROM CURRENT_DATE);  -- 1=Mon, 7=Sun (ISO)
SELECT EXTRACT(DOY FROM CURRENT_DATE);    -- day of year

-- BigQuery:
SELECT EXTRACT(DAYOFWEEK FROM CURRENT_DATE);  -- 1=Sun, 7=Sat
SELECT EXTRACT(DAYOFYEAR FROM CURRENT_DATE);
```

---

## Timezone Conversion

```sql
-- PostgreSQL: AT TIME ZONE
SELECT '2024-01-15 14:00:00+00' AT TIME ZONE 'America/New_York';  -- 09:00 EST
SELECT NOW() AT TIME ZONE 'Europe/London';
SELECT NOW() AT TIME ZONE 'Asia/Tokyo';

-- Snowflake: CONVERT_TIMEZONE
SELECT CONVERT_TIMEZONE('UTC', 'America/New_York', started_at) FROM events;
SELECT CONVERT_TIMEZONE('America/Los_Angeles', CURRENT_TIMESTAMP);

-- BigQuery:
SELECT DATETIME(started_at, 'America/New_York') FROM events;
SELECT TIMESTAMP_TRUNC(started_at, DAY, 'America/New_York') FROM events;

-- MySQL:
SELECT CONVERT_TZ(started_at, '+00:00', 'America/New_York') FROM events;

-- SQL Server:
SELECT started_at AT TIME ZONE 'UTC' AT TIME ZONE 'Eastern Standard Time';
```

---

## UNIX Timestamp Conversion

```sql
-- PostgreSQL: EPOCH seconds ↔ timestamp
SELECT EXTRACT(EPOCH FROM NOW())::BIGINT AS unix_now;  -- e.g., 1705312200
SELECT TO_TIMESTAMP(1705312200) AS ts_from_unix;

-- BigQuery:
SELECT UNIX_SECONDS(CURRENT_TIMESTAMP);          -- epoch seconds
SELECT UNIX_MILLIS(CURRENT_TIMESTAMP);           -- epoch milliseconds
SELECT TIMESTAMP_SECONDS(1705312200);            -- unix → timestamp
SELECT TIMESTAMP_MILLIS(1705312200000);          -- unix ms → timestamp

-- Snowflake:
SELECT DATE_PART(epoch_second, CURRENT_TIMESTAMP);
SELECT TO_TIMESTAMP(1705312200);

-- MySQL:
SELECT UNIX_TIMESTAMP(NOW());
SELECT FROM_UNIXTIME(1705312200);
```

---

## ISO Week Concepts

ISO 8601 defines weeks as Monday–Sunday. Week 1 is the week containing the first Thursday of the year.

```sql
-- ISO week number (PostgreSQL):
SELECT EXTRACT(ISOYEAR FROM '2024-01-01'::DATE);  -- 2024 (not 2023!)
SELECT EXTRACT(WEEK    FROM '2024-01-01'::DATE);   -- ISO week 1
SELECT TO_CHAR('2024-01-01'::DATE, 'IYYY-IW');    -- '2024-01'

-- Why it matters: Jan 1 of a year may be in ISO week 52 of the previous year
-- Always use ISOYEAR (not YEAR) when grouping by ISO week

-- BigQuery:
SELECT EXTRACT(ISOWEEK FROM '2024-01-01');         -- ISO week
SELECT EXTRACT(ISOYEAR FROM '2024-01-01');
```

---

## Calendar Table Concepts

A **calendar table** (dim_date) is a pre-built dimension table with one row per date and many derived attributes. **Much faster than computing date parts at query time.**

```sql
CREATE TABLE dim_date (
    date_key        INT PRIMARY KEY,     -- YYYYMMDD as integer
    full_date       DATE UNIQUE NOT NULL,
    year            INT,
    quarter         INT,
    month           INT,
    month_name      VARCHAR(20),
    week_of_year    INT,    -- ISO week
    day_of_week     INT,    -- 1=Mon, 7=Sun
    day_name        VARCHAR(20),
    is_weekend      BOOLEAN,
    is_holiday      BOOLEAN,
    fiscal_year     INT,    -- if fiscal year differs from calendar year
    fiscal_quarter  INT
);

-- Usage: join fact table to dim_date for fast date grouping
SELECT
    d.year,
    d.month_name,
    d.is_weekend,
    SUM(f.revenue) AS revenue
FROM fact_sales f
JOIN dim_date d ON f.date_key = d.date_key
WHERE d.year = 2024
GROUP BY d.year, d.month_name, d.is_weekend;

-- Generate calendar table with recursive CTE:
WITH RECURSIVE dates AS (
    SELECT '2020-01-01'::DATE AS dt
    UNION ALL
    SELECT dt + 1 FROM dates WHERE dt < '2030-12-31'
)
INSERT INTO dim_date (date_key, full_date, year, quarter, month, ...)
SELECT
    TO_CHAR(dt, 'YYYYMMDD')::INT,
    dt,
    EXTRACT(YEAR    FROM dt)::INT,
    EXTRACT(QUARTER FROM dt)::INT,
    EXTRACT(MONTH   FROM dt)::INT,
    ...
FROM dates;
```

---

## Date Function Cheat Sheet

| Task | PostgreSQL | BigQuery | Snowflake | SQL Server | MySQL |
|---|---|---|---|---|---|
| Current datetime | NOW() | CURRENT_TIMESTAMP | CURRENT_TIMESTAMP | GETDATE() | NOW() |
| Current date | CURRENT_DATE | CURRENT_DATE | CURRENT_DATE | CAST(GETDATE() AS DATE) | CURDATE() |
| Truncate to month | DATE_TRUNC('month', ts) | DATE_TRUNC(ts, MONTH) | DATE_TRUNC('MONTH', ts) | DATETRUNC(month, ts) | DATE_FORMAT(ts,'%Y-%m-01') |
| Extract year | EXTRACT(YEAR FROM ts) | EXTRACT(YEAR FROM ts) | YEAR(ts) | YEAR(ts) | YEAR(ts) |
| Add 1 month | ts + INTERVAL '1 month' | DATE_ADD(ts, INTERVAL 1 MONTH) | DATEADD(MONTH,1,ts) | DATEADD(month,1,ts) | DATE_ADD(ts, INTERVAL 1 MONTH) |
| Diff in days | date2-date1 (int) | DATE_DIFF(d2,d1,DAY) | DATEDIFF(DAY,d1,d2) | DATEDIFF(day,d1,d2) | DATEDIFF(d2,d1) |
| Unix to timestamp | TO_TIMESTAMP(unix) | TIMESTAMP_SECONDS(unix) | TO_TIMESTAMP(unix) | DATEADD(s, unix, '1970-01-01') | FROM_UNIXTIME(unix) |
| Last day of month | (DATE_TRUNC+1mo-1day) | LAST_DAY(dt) | LAST_DAY(dt) | EOMONTH(dt) | LAST_DAY(dt) |
| Format date | TO_CHAR(ts, 'YYYY-MM') | FORMAT_DATE('%Y-%m',dt) | TO_CHAR(ts,'YYYY-MM') | FORMAT(ts,'yyyy-MM') | DATE_FORMAT(ts,'%Y-%m') |

---

## Key Interview Questions

**Q: What is DATE_TRUNC and why is it so important?**
A: DATE_TRUNC truncates a timestamp to a specified unit (year, month, week, day, hour). It's essential for time-series grouping — `GROUP BY DATE_TRUNC('month', event_time)` groups all events in the same month together. Without it, every distinct timestamp would be its own group.

**Q: What is the difference between EXTRACT(YEAR) and EXTRACT(ISOYEAR)?**
A: ISOYEAR is the ISO 8601 year — Jan 1 of a given year may belong to the previous ISO year if it falls in ISO week 52/53. For example, Jan 1, 2023 is in ISO week 52 of 2022. Always use ISOYEAR when grouping by ISO week to avoid off-by-one errors.

**Q: Why should you always store timestamps in UTC?**
A: Storing local time creates ambiguity — "09:00:00" means nothing without a timezone. UTC is unambiguous. Convert to user's local timezone at display time only. This avoids DST bugs, makes arithmetic reliable, and ensures consistent behavior across timezones.

**Q: What is a calendar/date dimension table and why do companies build one?**
A: A pre-built table with one row per date and pre-computed attributes (is_weekend, is_holiday, fiscal_quarter, etc.). Joining to it is faster than computing these at query time, and it centralizes business logic (e.g., "what are our company holidays?") in one place.

**Q: What is DATEDIFF and how does it behave with months?**
A: DATEDIFF(month, start, end) counts the number of month boundaries crossed, not calendar months. Dec 31 to Jan 1 = 1 month. Use it carefully — for exact duration calculations, work in days and divide.

**Q: How do you get the last day of the month in PostgreSQL (no LAST_DAY function)?**
A: `DATE_TRUNC('month', date) + INTERVAL '1 month' - INTERVAL '1 day'` — truncate to first of month, add a month, subtract one day. Or: `(date + INTERVAL '1 month')::DATE - 1`.
