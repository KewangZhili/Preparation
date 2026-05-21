# 15 — OLAP / Data Warehouses

> Goal: understand the difference between transactional (OLTP) and analytical (OLAP) workloads, and the tools for each.

---

## 1. OLTP vs OLAP

| | OLTP | OLAP |
|---|---|---|
| Workload | Many small reads/writes | Few huge reads / aggregations |
| Latency | Milliseconds | Seconds to minutes acceptable |
| Storage | Row-oriented | Column-oriented |
| Examples | Postgres, MySQL, DynamoDB | Snowflake, BigQuery, Redshift, Clickhouse |
| Query style | SELECT WHERE PK = ?; UPDATE | SELECT aggregations GROUP BY ... over millions of rows |

Modern architecture has both:
```
OLTP DB (Postgres) → CDC / ETL → OLAP warehouse (Snowflake / BQ)
```

---

## 2. Why columnar storage

For "average sales per region last quarter", you scan the `sales_amount` column across millions of rows but ignore other columns.

- **Row store**: each row is contiguous; scanning one column reads all columns.
- **Column store**: each column is contiguous; scan only the needed columns.

Plus columnar compresses excellently (similar values cluster together).

For analytics, this is 10–100× faster than row store.

---

## 3. The modern stack

- **Snowflake** / **BigQuery** / **Redshift** — managed cloud warehouses.
- **Databricks / Spark** — for transformations on huge data.
- **dbt** — SQL-based data transformations / modeling.
- **Airflow / Dagster** — orchestration (scheduling pipelines).
- **Fivetran / Airbyte** — ELT (extract + load).

Pattern (the "modern data stack"):
```
Sources (Postgres, Stripe, GA, etc.) → Fivetran/Airbyte → Snowflake → dbt → BI tool (Looker, Tableau, Mode)
```

---

## 4. Star schema (dimensional modeling)

For analytics tables:
- **Fact table** — measurements (sales, clicks, page views). Big.
- **Dimension tables** — descriptive (user, product, time). Small.

```
fact_sales(date_id, product_id, user_id, amount)
dim_date(date_id, date, week, month, year)
dim_product(product_id, name, category)
dim_user(user_id, name, country)
```

Queries: `SELECT category, SUM(amount) FROM fact_sales JOIN dim_product ... GROUP BY category`.

Star schema is the canonical analytical model. dbt-built warehouses look like this.

---

## 5. Real-time analytics

Traditional warehouses are batch (load every hour / day). For real-time:

- **Apache Druid** — sub-second analytics over streaming data.
- **ClickHouse** — column store, very fast.
- **Apache Pinot** — similar to Druid.
- **Materialize / Rockset** — streaming SQL.

Used for: real-time dashboards, anomaly detection, ad-tech (clicks per minute).

---

## 6. When you need a warehouse

- Business intelligence / dashboards.
- ML training data.
- Multi-source analysis (combine sales + marketing + product data).
- Compliance reporting.

For < 100 GB of data with simple aggregations, Postgres can do analytics fine. Beyond that, a warehouse becomes worth the investment.

---

## 7. Aspects to know

- [x] OLTP vs OLAP distinction
- [x] Columnar vs row storage
- [x] Modern data stack components
- [x] Star schema
- [x] dbt for transformations
- [x] Real-time analytics tools (Druid, ClickHouse, Pinot)
- [x] When to add a warehouse

---

**Next:** [16-replication-partitioning](../16-replication-partitioning/)
