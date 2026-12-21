---
description: Store order items inside orders as an ARRAY of STRUCT in BigQuery, query them with UNNEST, and compare the cost with a join between two tables.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, data-modeling]
last_reviewed:
---

# Use nested and repeated fields

In a classic warehouse, orders and order items are two tables joined by `order_id`. BigQuery can also store the items **inside** each order, as a repeated field. Queries then need no join. In this tutorial you build that table and learn to query it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- `shop.orders_nested`: one row per order, with an `items` column of type `ARRAY<STRUCT<...>>`
- Queries that read the items with `UNNEST`
- A comparison with the join of `orders` and `order_items`

Allow about 30 minutes.

## Prerequisites

- [Cluster a table](cluster-a-table.md)

The table is small; storage and queries cost cents at most.

## Step 1: Learn the types

- A **`STRUCT`** is a record with named fields, like a row inside a column.
- An **`ARRAY`** is a list of values of one type.
- An **`ARRAY<STRUCT>`** is a list of records, such as the items of an order.

## Step 2: Build the nested table

```sql
CREATE TABLE shop.orders_nested
PARTITION BY DATE_TRUNC(order_date, MONTH)
AS
SELECT
  o.order_id,
  o.user_id,
  o.status,
  DATE(o.created_at) AS order_date,
  ARRAY_AGG(STRUCT(
    oi.id         AS order_item_id,
    oi.product_id AS product_id,
    oi.sale_price AS sale_price,
    oi.status     AS item_status
  )) AS items
FROM shop.orders AS o
JOIN shop.order_items AS oi ON oi.order_id = o.order_id
GROUP BY o.order_id, o.user_id, o.status, order_date;
```

Open the table in the console and look at the schema: `items` is a `RECORD` with mode `REPEATED`. Preview a few rows to see the items listed inside each order.

## Step 3: Query inside the arrays

Order totals, without a join:

```sql
SELECT
  order_id,
  ARRAY_LENGTH(items) AS item_count,
  (SELECT SUM(i.sale_price) FROM UNNEST(items) AS i) AS order_total
FROM shop.orders_nested
WHERE order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH)
ORDER BY order_total DESC
LIMIT 10;
```

One row per item, by **unnesting**:

```sql
SELECT o.order_id, i.product_id, i.sale_price
FROM shop.orders_nested AS o, UNNEST(o.items) AS i
WHERE o.order_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 1 MONTH)
  AND i.sale_price > 100;
```

The comma before `UNNEST` is a join between each order and its own items. It is fast, because the items are stored with the order.

## Step 4: Compare with the join

Dry-run the order totals both ways:

```bash
bq query --use_legacy_sql=false --dry_run '
  SELECT order_id, (SELECT SUM(i.sale_price) FROM UNNEST(items) i) AS total
  FROM shop.orders_nested'

bq query --use_legacy_sql=false --dry_run '
  SELECT o.order_id, SUM(oi.sale_price) AS total
  FROM shop.orders o JOIN shop.order_items oi ON oi.order_id = o.order_id
  GROUP BY o.order_id'
```

The bytes are similar here, but the join must move data between slots to match rows, which costs time on large tables. The nested version doesn't.

## Step 5: Know when to nest

| Nest when | Keep separate tables when |
|---|---|
| The child rows belong to one parent, such as order items | The child is shared, such as products or customers |
| You almost always read them together | You often query the children alone |
| The number of children per parent is modest | Children change often, separately from the parent |

Dimensions such as products and customers stay separate tables in a star schema. Nesting is for parts of the fact.

## What you learned

- `ARRAY<STRUCT>` columns store child rows inside a parent row.
- `UNNEST` turns an array back into rows; a correlated subquery over it aggregates per row.
- Nest data that belongs to one parent and is read with it.

## Exercise

Add a nested `shipping` `STRUCT` to `orders_nested` with `shipped_at`, `delivered_at`, and `returned_at` from `shop.orders`. Then find the average days from order to delivery per month.

## Next steps

- Next tutorial: [Create a materialized view](create-a-materialized-view.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [Specify nested and repeated columns](https://docs.cloud.google.com/bigquery/docs/nested-repeated)
- [Work with arrays](https://docs.cloud.google.com/bigquery/docs/arrays)
- [Use nested and repeated fields](https://docs.cloud.google.com/bigquery/docs/best-practices-performance-nested)
