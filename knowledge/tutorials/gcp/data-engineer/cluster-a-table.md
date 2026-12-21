---
description: Cluster a partitioned BigQuery fact table by customer and product, measure the bytes actually read with the jobs history, and learn when clustering helps.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance]
last_reviewed:
---

# Cluster a table

Partitioning splits a table by one column. **Clustering** sorts the data inside each partition by up to four columns, so BigQuery can skip blocks that can't match a filter. In this tutorial you cluster the fact table by customer and product, and measure the effect.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `shop.fact_sales_pc`: partitioned by month and clustered by `user_id` and `product_id`
- The bytes actually read by a customer lookup on the three fact tables
- A rule for choosing clustering columns

Allow about 25 minutes.

## Prerequisites

- [Partition a table](partition-a-table.md)

The table is small; storage and queries cost cents at most.

## Step 1: Create the clustered table

```sql
CREATE TABLE shop.fact_sales_pc
PARTITION BY DATE_TRUNC(order_date, MONTH)
CLUSTER BY user_id, product_id
AS SELECT * FROM shop.fact_sales_plain;
```

The order of the clustering columns matters: data is sorted by `user_id` first, then `product_id`. Filters on the first column help most.

## Step 2: Run a customer lookup on each table

Pick a customer ID that exists:

```sql
SELECT user_id FROM shop.fact_sales_plain LIMIT 1;
```

Run the same lookup on each table. Replace `12345` with the ID:

```sql
SELECT order_date, product_id, sale_price
FROM shop.fact_sales_plain WHERE user_id = 12345;

SELECT order_date, product_id, sale_price
FROM shop.fact_sales WHERE user_id = 12345 AND order_date >= '2019-01-01';

SELECT order_date, product_id, sale_price
FROM shop.fact_sales_pc WHERE user_id = 12345;
```

## Step 3: Compare the bytes actually read

For clustered tables, a dry run shows the **upper** bound, before blocks are skipped. The real number is in the jobs history:

```sql
SELECT
  REGEXP_EXTRACT(query, r'FROM shop\.(\w+)') AS table_name,
  total_bytes_processed,
  total_bytes_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_USER
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 MINUTE)
  AND query LIKE '%user_id = %'
ORDER BY creation_time DESC
LIMIT 3;
```

On a table this small, the clustered table may read about the same as the others: clustering skips whole storage blocks, and a small table has few. Google recommends clustering mainly for tables or partitions over about 64 MB. The effect grows quickly on real fact tables of many GB. Note also the 10 MB minimum in `total_bytes_billed`.

## Step 4: Choose clustering columns

Good clustering columns:

- Appear often in `WHERE` filters, or in `JOIN` and `GROUP BY`
- Have many distinct values, such as customer or product IDs
- Are listed from most to least often filtered

BigQuery re-clusters tables in the background as new data arrives, for free. You can change the clustering columns of an existing table with `bq update --clustering_fields`; new data uses the new order.

## Step 5: Know the recommender

BigQuery also recommends partitioning and clustering for your tables, based on how they are queried, in **BigQuery > Recommendations** in the console. It needs some query history first.

## What you learned

- Clustering sorts data inside partitions so filters can skip blocks.
- Dry runs show an upper bound for clustered tables; check real bytes in the jobs history.
- Cluster by the columns you filter on most, with many distinct values.

## Exercise

Write the five report queries the practice task asks for: revenue by month, top 10 products, top 10 customers, revenue by status, and revenue for one customer over time. Run each on `fact_sales_plain` and `fact_sales_pc`, and put bytes and time in a table.

## Next steps

- Next tutorial: [Use nested and repeated fields](use-nested-and-repeated-fields.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [Introduction to clustered tables](https://docs.cloud.google.com/bigquery/docs/clustered-tables)
- [Create clustered tables](https://docs.cloud.google.com/bigquery/docs/creating-clustered-tables)
- [Manage partition and cluster recommendations](https://docs.cloud.google.com/bigquery/docs/manage-partition-cluster-recommendations)
