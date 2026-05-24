# SQL Learning Guide — Complete Reference

A comprehensive SQL reference for Data Engineering interviews. Covers everything from fundamentals to production patterns across PostgreSQL, Snowflake, BigQuery, Redshift, and Databricks/Spark SQL.

---

## How to Use This Guide

- Read sections in order if you're building up from scratch
- Jump directly to any section using the links below
- Each section ends with **Key Interview Questions** — practice these out loud
- SQL examples are copy-paste ready and annotated with cross-dialect notes

---

## Sections

| # | Topic | What's Covered |
|---|---|---|
| [00](00_foundations.md) | **Foundations** | OLTP vs OLAP, row vs column store, star schema, ACID, CAP theorem, query execution order |
| [01](01_core_fundamentals.md) | **Core Fundamentals** | SELECT, WHERE, IN/BETWEEN/LIKE, DISTINCT, ORDER BY, CASE WHEN, NULL basics |
| [02](02_aggregations.md) | **Aggregations** | COUNT/SUM/AVG/MIN/MAX, GROUP BY, HAVING, FILTER, GROUPING SETS, ROLLUP, CUBE |
| [03](03_joins.md) | **Joins** | INNER, LEFT, RIGHT, FULL, SELF, CROSS, LATERAL, semi/anti joins, join explosion |
| [04](04_set_operations.md) | **Set Operations** | UNION vs UNION ALL, INTERSECT, EXCEPT/MINUS, deduplication cost |
| [05](05_subqueries_ctes.md) | **Subqueries & CTEs** | Scalar/correlated subqueries, EXISTS vs IN, recursive CTEs, date spines |
| [06](06_window_functions.md) | **Window Functions** | ROW_NUMBER, RANK, DENSE_RANK, LAG, LEAD, FIRST/LAST_VALUE, frame clauses, QUALIFY |
| [07](07_data_types.md) | **Data Types** | INTEGER, DECIMAL, VARCHAR, BOOLEAN, TIMESTAMP, TIMESTAMPTZ, JSON/JSONB, ARRAY, INTERVAL |
| [08](08_string_functions.md) | **String Functions** | CONCAT, TRIM, REGEXP, SPLIT_PART, STRING_AGG, LISTAGG — cross-dialect cheat sheet |
| [09](09_date_time_functions.md) | **Date & Time Functions** | DATE_TRUNC, EXTRACT, DATEDIFF, timezone handling, UNIX timestamps — cross-dialect |
| [10](10_null_handling.md) | **NULL Handling** | COALESCE, NULLIF, IS DISTINCT FROM, NVL, NULL in aggregations/joins/ORDER BY |
| [11](11_math_functions.md) | **Math Functions** | ABS, CEIL, FLOOR, ROUND, MOD, POWER, SQRT, LOG, RANDOM, SIGN — cross-dialect |
| [12](12_ddl.md) | **DDL** | CREATE/ALTER/DROP TABLE, all constraint types, IDENTITY columns, generated columns |
| [13](13_dml.md) | **DML** | INSERT, UPDATE, DELETE with JOIN, MERGE/UPSERT, ON CONFLICT, idempotent DML |
| [14](14_indexes.md) | **Indexes** | B-tree, bitmap, composite, covering, partial, BRIN, bloom filters, bloat, VACUUM |
| [15](15_query_optimization.md) | **Query Optimization** | EXPLAIN ANALYZE, scan types, join strategies, predicate pushdown, AQE, anti-patterns |
| [16](16_partitioning.md) | **Partitioning** | Range/list/hash, partition pruning, clustering vs partitioning, small files problem |
| [17](17_views_materialized_views.md) | **Views & Materialized Views** | CREATE VIEW, REFRESH CONCURRENTLY, incremental refresh, Snowflake/BigQuery/Redshift MVs |
| [18](18_transactions_concurrency.md) | **Transactions & Concurrency** | ACID, isolation levels, dirty reads, optimistic/pessimistic locking, MVCC, deadlocks |
| [19](19_advanced_patterns.md) | **Advanced SQL Patterns** | Pivot, date spine, SCD2 MERGE, gap-and-island, sessionization, funnel, cohort, churn |
| [20](20_json_semistructured.md) | **JSON & Semi-Structured** | JSONB operators, FLATTEN, UNNEST, STRUCT, Parquet/ORC/Avro, compression codecs |
| [21](21_snowflake_sql.md) | **Snowflake SQL** | VARIANT, Time Travel, cloning, Streams, Tasks, masking, clustering, Stages, Snowpipe |
| [22](22_bigquery_sql.md) | **BigQuery SQL** | Partitioning/clustering, UNNEST, STRUCT, APPROX functions, ML, scripting, INFORMATION_SCHEMA |
| [23](23_redshift_sql.md) | **Redshift SQL** | Distribution styles, sort keys, VACUUM, WLM, Spectrum, COPY/UNLOAD, compression |
| [24](24_databricks_spark_sql.md) | **Databricks & Spark SQL** | Delta Lake, MERGE, Time Travel, ZORDER, AQE, Unity Catalog, Iceberg, Hudi |
| [25](25_data_modeling.md) | **Data Modeling** | Normalization, star/snowflake schema, SCD Types 0–6, Data Vault, Medallion Architecture |
| [26](26_etl_elt_patterns.md) | **ETL / ELT Patterns** | ETL vs ELT, watermark, CDC, idempotency, deduplication, late data, backfill, audit columns |
| [27](27_metadata_system_queries.md) | **Metadata & System Queries** | INFORMATION_SCHEMA, table sizes, index usage, query history, running queries, locks |
| [28](28_production_sql.md) | **Production SQL** | Style guide, naming conventions, dbt, sqlfluff, RBAC, row/column security, data contracts |

---

## Quick Topic Lookup

### Interview Favorites
- **Window functions** → [06](06_window_functions.md) — ROW_NUMBER vs RANK vs DENSE_RANK with identical data
- **SCD Type 2** → [25](25_data_modeling.md) — Full MERGE implementation
- **Idempotent pipelines** → [26](26_etl_elt_patterns.md) — All four patterns
- **EXPLAIN ANALYZE** → [15](15_query_optimization.md) — How to read query plans
- **Isolation levels** → [18](18_transactions_concurrency.md) — Dirty/non-repeatable/phantom reads table
- **Gap and island** → [19](19_advanced_patterns.md) — The date-minus-row-number trick explained
- **ETL vs ELT** → [26](26_etl_elt_patterns.md) — Comparison table + when to use each

### Platform-Specific
- **Snowflake**: Time Travel, Streams, Tasks → [21](21_snowflake_sql.md)
- **BigQuery**: Partitioning, UNNEST, STRUCT → [22](22_bigquery_sql.md)
- **Redshift**: Distribution/sort keys, VACUUM → [23](23_redshift_sql.md)
- **Databricks**: Delta Lake, MERGE, ZORDER → [24](24_databricks_spark_sql.md)

### Cross-Dialect Cheat Sheets
- Date functions → [09](09_date_time_functions.md)
- String functions → [08](08_string_functions.md)
- Math functions → [11](11_math_functions.md)
- NULL functions → [10](10_null_handling.md)

---

## Key Concepts at a Glance

```
Query Execution Order (Logical):
FROM → JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT → ORDER BY → LIMIT

Window Function Anatomy:
function() OVER (PARTITION BY col ORDER BY col ROWS BETWEEN ... AND ...)

Idempotent Pipeline Methods:
1. MERGE (upsert on PK)
2. INSERT OVERWRITE partition
3. INSERT ON CONFLICT DO NOTHING
4. Dedup staging + MERGE

Medallion Architecture:
Raw Sources → Bronze (raw, immutable) → Silver (clean, typed) → Gold (aggregated, business-ready)

SCD Type 2 Pattern:
1. UPDATE old row: is_current=FALSE, effective_to=today-1
2. INSERT new row: is_current=TRUE, effective_from=today, effective_to=9999-12-31

Partition Pruning Killers:
- Functions on partition column: DATE_TRUNC(col) breaks pruning
- CAST on partition column
- OR conditions across partitions
- Subquery result not pushed down
```

---

*All SQL examples tested against PostgreSQL 15, Snowflake, BigQuery, Redshift, and Databricks Runtime 13+.*
