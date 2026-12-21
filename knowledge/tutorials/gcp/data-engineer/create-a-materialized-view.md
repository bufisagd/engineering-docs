---
description: Create a BigQuery materialized view of daily revenue, see queries on the base table use it automatically, watch it refresh incrementally, and decide when a table is better.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance]
last_reviewed:
---

# Create a materialized view

Dashboards run the same aggregate queries again and again. A **materialized view** stores the result and keeps it up to date as the base table changes. BigQuery can even use it for queries that don't name it. In this tutorial you build one for daily revenue.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A materialized view, `shop.mv_daily_sales`, over `shop.fact_sales_plain`
- A query on the base table that BigQuery answered from the view
- An incremental refresh after new rows arrive

Allow about 25 minutes.

## Prerequisites

- [Use nested and repeated fields](use-nested-and-repeated-fields.md)

Materialized views cost storage, and refreshes cost query processing. Here, both are tiny.

## Step 1: Create the view

```sql
CREATE MATERIALIZED VIEW shop.mv_daily_sales
OPTIONS (enable_refresh = TRUE, refresh_interval_minutes = 60)
AS
SELECT
  order_date,
  status,
  COUNT(*)        AS items,
  SUM(sale_price) AS revenue
FROM shop.fact_sales_plain
GROUP BY order_date, status;
```

BigQuery computes it now, then refreshes it automatically at most every 60 minutes.

## Step 2: Query the base table

Write the query against the **base table**, as a dashboard would:

```sql
SELECT order_date, SUM(sale_price) AS revenue
FROM shop.fact_sales_plain
WHERE status = 'Complete'
GROUP BY order_date
ORDER BY order_date DESC
LIMIT 30;
```

Open **Job information** in the console: it says a materialized view was used, and the bytes processed are smaller than a full scan. This **smart tuning** works because the query can be answered from the view's groups.

Check in the jobs history:

```sql
SELECT creation_time, total_bytes_processed, materialized_view_statistics
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_USER
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 15 MINUTE)
ORDER BY creation_time DESC
LIMIT 3;
```

## Step 3: Add data and see the view stay correct

```sql
INSERT INTO shop.fact_sales_plain
  (order_item_id, order_id, user_id, product_id, status, order_date, sale_price, cost)
VALUES (-1, -1, -1, -1, 'Complete', CURRENT_DATE(), 1000, 500);

SELECT revenue FROM shop.mv_daily_sales
WHERE order_date = CURRENT_DATE() AND status = 'Complete';
```

Even before the next refresh, queries return the right answer: BigQuery combines the stored result with the changes since the last refresh. Refreshes are **incremental**; they process only new data when they can.

```sql
SELECT table_name, last_refresh_time, refresh_watermark
FROM shop.INFORMATION_SCHEMA.MATERIALIZED_VIEWS;
```

Remove the test row:

```sql
DELETE FROM shop.fact_sales_plain WHERE order_item_id = -1;
```

Deletes and updates in the base table can make the next refresh a full one.

## Step 4: Know the limits

Materialized views support aggregations, filters, and some joins, but not everything. For example, no non-deterministic functions such as `CURRENT_DATE()` in the definition, and only certain aggregate functions.

| Use a materialized view when | Use a table built by a scheduled query when |
|---|---|
| The query is a simple aggregate over one large table | The logic is complex, with many joins or window functions |
| Results must always be current | Results once a day are enough |
| You want BigQuery to rewrite queries for you | You want full control over when it runs |

Stage 5 builds such tables with Dataform.

## What you learned

- A materialized view stores an aggregate and keeps it current with incremental refreshes.
- Queries on the base table can be answered from the view automatically.
- For complex logic, a table built on a schedule is often the better choice.

## Exercise

Try to create a materialized view that uses `CURRENT_DATE()` in a filter, and read the error. Then create one over `shop.fact_sales_pc` with revenue per product per month, and check whether a top-10 products query uses it.

## Next steps

- Next tutorial: [Find expensive queries](find-expensive-queries.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [Introduction to materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Create materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-create)
- [Use materialized views](https://docs.cloud.google.com/bigquery/docs/materialized-views-use)
