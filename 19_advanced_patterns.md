# 19 — Advanced SQL Patterns

These are the patterns that differentiate strong data engineers in interviews. Master every one.

---

## Sample Data Setup

```sql
CREATE TABLE sales (sale_id INT, rep_id INT, rep_name VARCHAR(50), region VARCHAR(20),
    category VARCHAR(30), sale_date DATE, amount DECIMAL(10,2));

INSERT INTO sales VALUES
(1,1,'Alice','East','Electronics','2024-01-05',1200),
(2,2,'Bob','East','Electronics','2024-01-10',800),
(3,1,'Alice','East','Furniture','2024-01-15',450),
(4,3,'Carol','West','Electronics','2024-01-20',900),
(5,2,'Bob','East','Electronics','2024-02-01',1500),
(6,3,'Carol','West','Furniture','2024-02-05',300),
(7,1,'Alice','East','Electronics','2024-02-10',750),
(8,4,'David','West','Electronics','2024-02-15',600),
(9,2,'Bob','East','Furniture','2024-03-01',420),
(10,3,'Carol','West','Electronics','2024-03-10',1100);

CREATE TABLE user_events (user_id INT, event_type VARCHAR(50), occurred_at TIMESTAMP);
INSERT INTO user_events VALUES
(1,'signup','2024-01-01 10:00:00'),(1,'login','2024-01-02 09:00:00'),
(1,'purchase','2024-01-03 14:00:00'),(1,'login','2024-01-15 09:00:00'),
(2,'signup','2024-01-05 11:00:00'),(2,'login','2024-01-06 10:00:00'),
(2,'login','2024-01-07 08:00:00'),(3,'signup','2024-02-01 09:00:00'),
(3,'purchase','2024-02-03 16:00:00'),(4,'signup','2024-01-10 12:00:00');
```

---

## Pivoting with CASE WHEN

Convert rows to columns manually — no PIVOT operator needed:

```sql
-- Raw data: one row per sale per category
-- Goal: one row per rep, one column per category

SELECT
    rep_name,
    SUM(CASE WHEN category = 'Electronics' THEN amount ELSE 0 END) AS electronics,
    SUM(CASE WHEN category = 'Furniture'   THEN amount ELSE 0 END) AS furniture,
    SUM(amount) AS total
FROM sales
GROUP BY rep_name
ORDER BY rep_name;

-- Result:
-- Alice | 1950 | 450  | 2400
-- Bob   | 2300 | 420  | 2720
-- Carol | 2000 | 300  | 2300
-- David | 600  | 0    | 600
```

---

## PIVOT Operator

Available in SQL Server and Snowflake:

```sql
-- SQL Server:
SELECT rep_name, [Electronics], [Furniture]
FROM (
    SELECT rep_name, category, amount FROM sales
) src
PIVOT (
    SUM(amount)
    FOR category IN ([Electronics], [Furniture])
) AS pvt;

-- Snowflake:
SELECT * FROM sales
PIVOT (SUM(amount) FOR category IN ('Electronics', 'Furniture'))
AS p (rep_name, region, sale_date, electronics, furniture);
```

---

## UNPIVOT with UNION ALL

Convert columns to rows:

```sql
-- Wide table with one column per month:
-- rep | jan | feb | mar
-- → Long table with one row per rep per month

SELECT rep_name, 'Jan' AS month, jan_sales AS amount FROM monthly_sales
UNION ALL
SELECT rep_name, 'Feb' AS month, feb_sales AS amount FROM monthly_sales
UNION ALL
SELECT rep_name, 'Mar' AS month, mar_sales AS amount FROM monthly_sales
ORDER BY rep_name, month;
```

---

## UNPIVOT Operator

```sql
-- SQL Server:
SELECT rep_name, month, amount
FROM monthly_sales
UNPIVOT (
    amount FOR month IN (jan_sales, feb_sales, mar_sales)
) AS upvt;

-- Snowflake: no UNPIVOT — use UNION ALL pattern
```

---

## Date Spine Generation

Generate a row for every date in a range, then LEFT JOIN metrics. Ensures no dates are missing from reports.

```sql
-- Generate date spine (PostgreSQL with recursive CTE):
WITH RECURSIVE date_spine AS (
    SELECT '2024-01-01'::DATE AS dt
    UNION ALL
    SELECT dt + 1 FROM date_spine WHERE dt < '2024-03-31'
),
daily_sales AS (
    SELECT sale_date, SUM(amount) AS revenue
    FROM sales
    GROUP BY sale_date
)
SELECT
    ds.dt AS sale_date,
    COALESCE(dsal.revenue, 0) AS revenue
FROM date_spine ds
LEFT JOIN daily_sales dsal ON ds.dt = dsal.sale_date
ORDER BY ds.dt;
-- Dates with no sales show 0 (not missing from result)

-- BigQuery: use GENERATE_DATE_ARRAY
SELECT dt, COALESCE(revenue, 0) AS revenue
FROM UNNEST(GENERATE_DATE_ARRAY('2024-01-01', '2024-03-31')) AS dt
LEFT JOIN (SELECT sale_date, SUM(amount) AS revenue FROM sales GROUP BY 1) USING (sale_date);
```

---

## SCD Type 2 MERGE

Slowly Changing Dimension Type 2 — track full history with effective date ranges:

```sql
-- SCD Type 2 table structure:
CREATE TABLE dim_customer (
    customer_sk    BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id    INT NOT NULL,         -- natural key
    name           VARCHAR(100),
    email          VARCHAR(150),
    city           VARCHAR(50),
    is_current     BOOLEAN DEFAULT TRUE,
    effective_from DATE NOT NULL,
    effective_to   DATE DEFAULT '9999-12-31'  -- NULL or far-future = current record
);

-- SCD Type 2 MERGE logic:
-- When a customer attribute changes:
-- 1. Close the old record (set effective_to = today, is_current = FALSE)
-- 2. Insert a new record (effective_from = today, is_current = TRUE)

MERGE INTO dim_customer AS t
USING staging_customers AS s
ON t.customer_id = s.customer_id AND t.is_current = TRUE

-- Customer changed → close current record
WHEN MATCHED AND (t.email <> s.email OR t.city <> s.city) THEN
    UPDATE SET
        is_current   = FALSE,
        effective_to = CURRENT_DATE - 1

-- New customer → insert
WHEN NOT MATCHED THEN
    INSERT (customer_id, name, email, city, is_current, effective_from, effective_to)
    VALUES (s.customer_id, s.name, s.email, s.city, TRUE, CURRENT_DATE, '9999-12-31');

-- Then insert the new version for changed customers:
INSERT INTO dim_customer (customer_id, name, email, city, is_current, effective_from, effective_to)
SELECT s.customer_id, s.name, s.email, s.city, TRUE, CURRENT_DATE, '9999-12-31'
FROM staging_customers s
JOIN dim_customer t ON s.customer_id = t.customer_id
WHERE t.effective_to = CURRENT_DATE - 1;  -- just expired records
```

---

## Deduplication Patterns

```sql
-- Find duplicates:
SELECT customer_id, COUNT(*) AS cnt
FROM customers
GROUP BY customer_id
HAVING COUNT(*) > 1;

-- Keep the LATEST record per customer (dedup by customer_id, keep max created_at):
WITH ranked AS (
    SELECT *,
        ROW_NUMBER() OVER(
            PARTITION BY customer_id
            ORDER BY created_at DESC
        ) AS rn
    FROM customers
)
SELECT * FROM ranked WHERE rn = 1;

-- Delete duplicates, keep latest (PostgreSQL):
DELETE FROM customers
WHERE customer_pk NOT IN (
    SELECT MAX(customer_pk)  -- keep row with highest PK per customer_id
    FROM customers
    GROUP BY customer_id
);

-- Create deduplicated table:
CREATE TABLE customers_clean AS
SELECT DISTINCT ON (customer_id) *  -- PostgreSQL: keep first row per customer_id
FROM customers
ORDER BY customer_id, created_at DESC;
```

---

## Finding Duplicates

```sql
-- Find all duplicate emails:
SELECT email, COUNT(*) AS occurrences
FROM customers
GROUP BY email
HAVING COUNT(*) > 1;

-- Show all duplicate rows (not just the count):
SELECT c.*
FROM customers c
INNER JOIN (
    SELECT email FROM customers
    GROUP BY email HAVING COUNT(*) > 1
) dups ON c.email = dups.email
ORDER BY c.email;

-- Find exact row duplicates:
SELECT *, COUNT(*) AS cnt
FROM (SELECT customer_id, name, email FROM customers) sub
GROUP BY customer_id, name, email
HAVING COUNT(*) > 1;
```

---

## Gap and Island Problems

Find **consecutive sequences** (islands) and the gaps between them.

```sql
-- Scenario: find consecutive days of activity per user
CREATE TABLE user_activity (user_id INT, activity_date DATE);
INSERT INTO user_activity VALUES
(1,'2024-01-01'),(1,'2024-01-02'),(1,'2024-01-03'),  -- island: Jan 1-3
(1,'2024-01-05'),(1,'2024-01-06'),                    -- gap Jan 4, island: Jan 5-6
(1,'2024-01-10');                                      -- island: Jan 10 only

-- Step 1: assign sequential row number within user
-- Step 2: date - row_number is constant within an island (key insight!)
-- Step 3: group by (user_id, date - row_number) to identify islands

WITH numbered AS (
    SELECT
        user_id,
        activity_date,
        ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY activity_date) AS rn,
        activity_date - ROW_NUMBER() OVER(PARTITION BY user_id ORDER BY activity_date)::INT AS grp
    FROM user_activity
)
SELECT
    user_id,
    MIN(activity_date) AS island_start,
    MAX(activity_date) AS island_end,
    COUNT(*) AS days_in_island
FROM numbered
GROUP BY user_id, grp
ORDER BY user_id, island_start;

-- Result:
-- 1 | 2024-01-01 | 2024-01-03 | 3
-- 1 | 2024-01-05 | 2024-01-06 | 2
-- 1 | 2024-01-10 | 2024-01-10 | 1
```

---

## Sessionization

Group events into sessions based on inactivity gaps (e.g., 30-minute timeout):

```sql
-- A new session starts when the gap from the previous event > 30 minutes

WITH event_gaps AS (
    SELECT
        user_id,
        occurred_at,
        LAG(occurred_at) OVER(PARTITION BY user_id ORDER BY occurred_at) AS prev_event_at
    FROM user_events
),
session_flags AS (
    SELECT
        user_id,
        occurred_at,
        CASE
            WHEN prev_event_at IS NULL
              OR occurred_at - prev_event_at > INTERVAL '30 minutes'
            THEN 1
            ELSE 0
        END AS new_session_flag
    FROM event_gaps
),
sessions AS (
    SELECT
        user_id,
        occurred_at,
        SUM(new_session_flag) OVER(PARTITION BY user_id ORDER BY occurred_at) AS session_id
    FROM session_flags
)
SELECT
    user_id,
    session_id,
    MIN(occurred_at) AS session_start,
    MAX(occurred_at) AS session_end,
    COUNT(*)          AS events_in_session,
    EXTRACT(EPOCH FROM MAX(occurred_at) - MIN(occurred_at))/60 AS duration_minutes
FROM sessions
GROUP BY user_id, session_id
ORDER BY user_id, session_id;
```

---

## Funnel Analysis

Track step-by-step conversion through a sequence of events:

```sql
-- Funnel: signup → login → purchase
SELECT
    COUNT(DISTINCT signup.user_id)   AS step1_signups,
    COUNT(DISTINCT login.user_id)    AS step2_logins,
    COUNT(DISTINCT purchase.user_id) AS step3_purchases,
    ROUND(COUNT(DISTINCT login.user_id)::DECIMAL / NULLIF(COUNT(DISTINCT signup.user_id), 0) * 100, 1) AS signup_to_login_pct,
    ROUND(COUNT(DISTINCT purchase.user_id)::DECIMAL / NULLIF(COUNT(DISTINCT login.user_id), 0) * 100, 1) AS login_to_purchase_pct
FROM (SELECT DISTINCT user_id FROM user_events WHERE event_type = 'signup')    signup
LEFT JOIN (SELECT DISTINCT user_id FROM user_events WHERE event_type = 'login')    login    ON signup.user_id = login.user_id
LEFT JOIN (SELECT DISTINCT user_id FROM user_events WHERE event_type = 'purchase') purchase ON login.user_id  = purchase.user_id;

-- Ordered funnel (must complete steps in order):
WITH ordered_events AS (
    SELECT user_id, event_type, occurred_at,
           MIN(CASE WHEN event_type='signup'   THEN occurred_at END) OVER(PARTITION BY user_id) AS signup_time,
           MIN(CASE WHEN event_type='login'    THEN occurred_at END) OVER(PARTITION BY user_id) AS login_time,
           MIN(CASE WHEN event_type='purchase' THEN occurred_at END) OVER(PARTITION BY user_id) AS purchase_time
    FROM user_events
)
SELECT DISTINCT user_id,
    signup_time IS NOT NULL AS did_signup,
    login_time > signup_time AS did_login_after_signup,
    purchase_time > login_time AS did_purchase_after_login
FROM ordered_events;
```

---

## Retention Analysis

Measure what fraction of users who performed action in period T return in period T+N.

```sql
-- Day-1, Day-7, Day-30 retention
WITH signups AS (
    SELECT user_id, MIN(DATE(occurred_at)) AS signup_date
    FROM user_events WHERE event_type = 'signup'
    GROUP BY user_id
),
activity AS (
    SELECT DISTINCT user_id, DATE(occurred_at) AS active_date
    FROM user_events
)
SELECT
    s.signup_date AS cohort_date,
    COUNT(DISTINCT s.user_id) AS cohort_size,
    COUNT(DISTINCT CASE WHEN a.active_date = s.signup_date + 1  THEN s.user_id END) AS day1_retained,
    COUNT(DISTINCT CASE WHEN a.active_date = s.signup_date + 7  THEN s.user_id END) AS day7_retained,
    COUNT(DISTINCT CASE WHEN a.active_date = s.signup_date + 30 THEN s.user_id END) AS day30_retained
FROM signups s
LEFT JOIN activity a ON s.user_id = a.user_id AND a.active_date > s.signup_date
GROUP BY s.signup_date
ORDER BY s.signup_date;
```

---

## Cohort Analysis

Group users by signup month and measure their behavior over time:

```sql
-- Monthly cohort revenue analysis
WITH cohorts AS (
    SELECT user_id, DATE_TRUNC('month', MIN(occurred_at)) AS cohort_month
    FROM user_events WHERE event_type = 'signup'
    GROUP BY user_id
),
monthly_revenue AS (
    SELECT user_id, DATE_TRUNC('month', occurred_at) AS activity_month,
           SUM(amount) AS revenue
    FROM purchases
    GROUP BY user_id, DATE_TRUNC('month', occurred_at)
)
SELECT
    c.cohort_month,
    EXTRACT(MONTH FROM AGE(mr.activity_month, c.cohort_month)) AS month_number,
    COUNT(DISTINCT mr.user_id) AS active_users,
    SUM(mr.revenue) AS cohort_revenue
FROM cohorts c
JOIN monthly_revenue mr ON c.user_id = mr.user_id
WHERE mr.activity_month >= c.cohort_month
GROUP BY c.cohort_month, month_number
ORDER BY c.cohort_month, month_number;
```

---

## Top-N per Group

Get the top N rows for each group:

```sql
-- Top 2 sales per region:
WITH ranked AS (
    SELECT
        *,
        ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) AS rn
    FROM sales
)
SELECT * FROM ranked WHERE rn <= 2;

-- Snowflake / BigQuery / DuckDB shorthand:
SELECT * FROM sales
QUALIFY ROW_NUMBER() OVER(PARTITION BY region ORDER BY amount DESC) <= 2;

-- RANK instead of ROW_NUMBER if you want ties included:
SELECT * FROM sales
QUALIFY RANK() OVER(PARTITION BY region ORDER BY amount DESC) <= 2;
-- Returns 3 rows if two tied for rank 2
```

---

## Percentile Calculations

```sql
-- PERCENTILE_CONT: interpolates (may return non-existent value)
SELECT
    PERCENTILE_CONT(0.5)  WITHIN GROUP (ORDER BY amount) AS median,
    PERCENTILE_CONT(0.25) WITHIN GROUP (ORDER BY amount) AS p25,
    PERCENTILE_CONT(0.75) WITHIN GROUP (ORDER BY amount) AS p75,
    PERCENTILE_CONT(0.95) WITHIN GROUP (ORDER BY amount) AS p95
FROM sales;

-- PERCENTILE_DISC: returns actual existing value
SELECT PERCENTILE_DISC(0.5) WITHIN GROUP (ORDER BY amount) AS median FROM sales;

-- As a window function:
SELECT
    rep_name,
    amount,
    PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount)
        OVER(PARTITION BY region) AS region_median
FROM sales;

-- Approximate percentiles (faster for large datasets):
SELECT APPROX_PERCENTILE(amount, 0.5) FROM sales;  -- Snowflake
SELECT APPROX_QUANTILES(amount, 100)[OFFSET(50)] AS p50 FROM sales;  -- BigQuery
```

---

## Median Calculation

```sql
-- Standard (PERCENTILE_CONT):
SELECT PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY amount) AS median FROM sales;

-- Manual alternative (works everywhere):
SELECT AVG(amount) AS median FROM (
    SELECT amount, ROW_NUMBER() OVER(ORDER BY amount) AS rn,
           COUNT(*) OVER() AS total
    FROM sales
) t
WHERE rn IN (FLOOR((total + 1) / 2.0), CEIL((total + 1) / 2.0));
```

---

## Running Totals

```sql
SELECT
    sale_date,
    rep_name,
    amount,
    SUM(amount) OVER(ORDER BY sale_date, sale_id
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS running_total,
    SUM(amount) OVER(PARTITION BY rep_name ORDER BY sale_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS rep_running_total
FROM sales
ORDER BY sale_date;
```

---

## Month-over-Month Growth

```sql
WITH monthly AS (
    SELECT
        DATE_TRUNC('month', sale_date) AS month,
        SUM(amount) AS revenue
    FROM sales
    GROUP BY 1
)
SELECT
    month,
    revenue,
    LAG(revenue) OVER(ORDER BY month) AS prev_month_revenue,
    ROUND(
        (revenue - LAG(revenue) OVER(ORDER BY month))
        / NULLIF(LAG(revenue) OVER(ORDER BY month), 0) * 100,
        1
    ) AS mom_growth_pct
FROM monthly
ORDER BY month;
```

---

## Forward Fill (Carry Last Known Value Forward)

Fill NULL values with the most recent non-null value:

```sql
-- Data has sparse readings: value only recorded when it changes
WITH raw AS (
    SELECT user_id, reading_date, score FROM (VALUES
        (1, '2024-01-01', 85),
        (1, '2024-01-02', NULL),
        (1, '2024-01-03', NULL),
        (1, '2024-01-04', 90),
        (1, '2024-01-05', NULL)
    ) t(user_id, reading_date, score)
)
-- Snowflake / SQL Server 2022+ / BigQuery: IGNORE NULLS
SELECT
    user_id,
    reading_date,
    score,
    LAST_VALUE(score IGNORE NULLS) OVER(PARTITION BY user_id ORDER BY reading_date
        ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW) AS score_filled
FROM raw;

-- PostgreSQL workaround (no IGNORE NULLS):
SELECT
    user_id,
    reading_date,
    score,
    MAX(score) OVER(PARTITION BY user_id, grp ORDER BY reading_date) AS score_filled
FROM (
    SELECT *, COUNT(score) OVER(PARTITION BY user_id ORDER BY reading_date) AS grp
    FROM raw
) t;
-- COUNT(score) increments only when score is not null → creates groups
```

---

## Churn Detection

Users who were active in period T-1 but NOT in period T:

```sql
WITH monthly_active AS (
    SELECT DISTINCT
        user_id,
        DATE_TRUNC('month', occurred_at) AS active_month
    FROM user_events
),
churned AS (
    SELECT
        prev.user_id,
        prev.active_month AS last_active_month,
        curr.active_month AS churn_detected_month
    FROM monthly_active prev
    LEFT JOIN monthly_active curr ON prev.user_id = curr.user_id
        AND curr.active_month = prev.active_month + INTERVAL '1 month'
    WHERE curr.user_id IS NULL   -- no activity in the next month
)
SELECT churn_detected_month, COUNT(DISTINCT user_id) AS churned_users
FROM churned
GROUP BY churn_detected_month
ORDER BY churn_detected_month;
```

---

## Rolling Window Metrics

```sql
-- 30-day rolling average (using RANGE frame for calendar days):
SELECT
    sale_date,
    SUM(amount) AS daily_revenue,
    AVG(SUM(amount)) OVER(
        ORDER BY sale_date
        RANGE BETWEEN INTERVAL '29 days' PRECEDING AND CURRENT ROW
    ) AS rolling_30day_avg
FROM sales
GROUP BY sale_date
ORDER BY sale_date;

-- Rolling 7-day unique users (BigQuery):
SELECT
    event_date,
    COUNT(DISTINCT user_id) OVER(
        ORDER BY event_date
        RANGE BETWEEN INTERVAL 6 DAY PRECEDING AND CURRENT ROW
    ) AS rolling_7d_users
FROM daily_events
ORDER BY event_date;
```

---

## Frequently Bought Together

```sql
-- Find pairs of products often bought in the same order
SELECT
    a.product_id AS product_a,
    b.product_id AS product_b,
    COUNT(DISTINCT a.order_id) AS co_occurrence_count
FROM order_items a
JOIN order_items b ON a.order_id = b.order_id
    AND a.product_id < b.product_id   -- avoid duplicates: (1,2) but not (2,1)
GROUP BY a.product_id, b.product_id
HAVING COUNT(DISTINCT a.order_id) >= 5  -- at least 5 co-occurrences
ORDER BY co_occurrence_count DESC;
```

---

## Array Aggregation

```sql
-- PostgreSQL:
SELECT
    customer_id,
    ARRAY_AGG(product_id ORDER BY order_date) AS product_sequence,
    STRING_AGG(product_name, ', ' ORDER BY order_date) AS products_bought
FROM orders o
JOIN order_items oi USING (order_id)
JOIN products p USING (product_id)
GROUP BY customer_id;

-- BigQuery:
SELECT
    customer_id,
    ARRAY_AGG(product_id ORDER BY order_date) AS product_sequence
FROM orders
GROUP BY customer_id;

-- Snowflake: ARRAY_AGG
SELECT customer_id, ARRAY_AGG(product_id) WITHIN GROUP (ORDER BY order_date)
FROM orders GROUP BY customer_id;
```

---

## Key Interview Questions

**Q: Walk me through the gap and island problem and how you solve it.**
A: Assign ROW_NUMBER() per user ordered by date. Subtract the row number from the date — within a consecutive island, this difference is constant. GROUP BY this constant to define islands. It's the most elegant pattern for consecutive sequence detection.

**Q: How do you implement SCD Type 2 using a MERGE statement?**
A: When a row exists and key attributes changed: UPDATE the current record (is_current=FALSE, effective_to=yesterday). Insert a new record (is_current=TRUE, effective_from=today). When a new row doesn't exist: INSERT with is_current=TRUE. This maintains full history while marking the current version.

**Q: How do you build a funnel analysis query?**
A: LEFT JOIN each step to the previous step on user_id. Count DISTINCT user_ids at each step. The decreasing counts reveal drop-off rates. For ordered funnels, add the constraint that each step's timestamp must be after the previous step's.

**Q: How do you forward-fill NULLs in SQL?**
A: In databases with IGNORE NULLS support (Snowflake, BigQuery): `LAST_VALUE(col IGNORE NULLS) OVER(PARTITION BY ... ORDER BY ... ROWS BETWEEN UNBOUNDED PRECEDING AND CURRENT ROW)`. In PostgreSQL: use a grouping trick where COUNT(non-null col) OVER creates incrementing group numbers for consecutive null runs, then take MAX within each group.

**Q: How do you compute month-over-month growth in SQL?**
A: Aggregate to monthly totals in a CTE. Then use LAG(revenue) OVER(ORDER BY month) to get the previous month's revenue. Calculate (current - previous) / previous * 100. Use NULLIF to avoid division by zero when previous month is 0.

**Q: What is a date spine and why do you need one?**
A: A date spine is a table or CTE containing every date in a range (no gaps). You LEFT JOIN your aggregated data to the date spine so that dates with no events appear as 0 in reports rather than being missing. Without it, line charts have gaps, running totals are wrong, and period comparisons break.
