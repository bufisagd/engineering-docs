---
description: Build a BigQuery sales fact table twice, unpartitioned and partitioned by order date, require a partition filter, and measure the bytes saved by partition pruning.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance, data-modeling]
last_reviewed:
---

# Partition a table

A **partitioned** table is split into parts by a column, usually a date. A query that filters on that column reads only the parts it needs. In this tutorial you build the sales fact table of a star schema, with and without partitions, and measure the difference.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `shop.fact_sales_plain`: the fact table, not partitioned
- `shop.fact_sales`: the same rows, partitioned by month of order date, requiring a partition filter
- Dry-run numbers for the same report on both

Allow about 30 minutes.

## Prerequisites

- [Estimate query cost](estimate-query-cost.md)

The tables are small; storage and queries cost cents at most.

## Step 1: Design the fact table

A **star schema** has a **fact** table of events with numbers to add up, and **dimension** tables that describe them. For the shop:

- Fact: one row per order item, with keys and measures
- Dimensions: `users` (customer), `products`, and a date dimension

## Step 2: Build it without partitions

```sql
CREATE TABLE shop.fact_sales_plain AS
SELECT
  oi.id            AS order_item_id,
  oi.order_id,
  oi.user_id,
  oi.product_id,
  oi.status,
  DATE(oi.created_at) AS order_date,
  oi.sale_price,
  p.cost
FROM shop.order_items AS oi
JOIN shop.products    AS p ON p.id = oi.product_id;
```

Check the column names against the schema you looked at in [Create datasets](create-datasets.md), and adjust if the public dataset changed.

## Step 3: Build it with partitions

```sql
CREATE TABLE shop.fact_sales
PARTITION BY DATE_TRUNC(order_date, MONTH)
OPTIONS (require_partition_filter = TRUE)
AS SELECT * FROM shop.fact_sales_plain;
```

This table is small, so each **day** would be a tiny partition. Partitions work best when each holds a good amount of data; for small tables, partition by month, or don't partition and only cluster. For large tables, daily partitions are common.

Limits to remember: a table can have 10,000 partitions, and one job can write to 4,000.

## Step 4: Compare the bytes

Dry-run a report on the last three months, on both tables:

```bash
gcloud config configurations activate learn-dev

for t in fact_sales_plain fact_sales; do
  echo "== $t"
  bq query --use_legacy_sql=false --dry_run "
    SELECT order_date, SUM(sale_price) AS revenue
    FROM shop.$t
    WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 3 MONTH)
    GROUP BY order_date"
done
```

The partitioned table reads only three or four months; the plain one reads every year. The saving grows with the history you keep.

## Step 5: See the partition filter rule

```bash
bq query --use_legacy_sql=false --dry_run \
  'SELECT SUM(sale_price) FROM shop.fact_sales'
```

It fails: `require_partition_filter` refuses queries that don't filter on `order_date`. This protects big tables from accidental full scans.

Filters must be on the partition column directly. A filter like `WHERE EXTRACT(YEAR FROM order_date) = 2025` may not prune; `WHERE order_date BETWEEN '2025-01-01' AND '2025-12-31'` does.

## Step 6: Look at the partitions

```sql
SELECT partition_id, total_rows
FROM shop.INFORMATION_SCHEMA.PARTITIONS
WHERE table_name = 'fact_sales'
ORDER BY partition_id DESC
LIMIT 12;
```

Other options:

- **Ingestion-time** partitioning, by load time, when rows have no good date column
- **Integer range** partitioning, such as by customer ID ranges
- **Partition expiration**, which deletes old partitions automatically

## What you learned

- Partitioning splits a table by a column; filters on it read only the matching partitions.
- Choose the partition size to fit the data: monthly for small tables, daily for large ones.
- `require_partition_filter` stops full scans of big tables.

## Exercise

Create the date dimension: a table `shop.dim_date` with one row per day from 2019 to the end of next year, using `GENERATE_DATE_ARRAY`, with columns for year, month, day of week, and a weekend flag. Join it to `shop.fact_sales` to compare weekend and weekday revenue for one year.

## Next steps

- Next tutorial: [Cluster a table](cluster-a-table.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [Introduction to partitioned tables](https://docs.cloud.google.com/bigquery/docs/partitioned-tables)
- [Create partitioned tables](https://docs.cloud.google.com/bigquery/docs/creating-partitioned-tables)
- [Query partitioned tables](https://docs.cloud.google.com/bigquery/docs/querying-partitioned-tables)
- [Quotas and limits: partitioned tables](https://docs.cloud.google.com/bigquery/quotas#partitioned_tables)
