---
description: Learn how BigQuery separates storage and compute, create datasets with a location, default table expiration, labels, and access, and copy a public dataset into your own.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Create datasets

In BigQuery, a **dataset** is where tables live. Its location, expiration, and access settings apply to everything inside it, so getting them right at the start saves trouble later. In this tutorial you create two datasets and fill one with data from a public dataset.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A dataset, `shop`, in the `US` multi-region, with copies of four tables from `thelook_ecommerce`
- A dataset, `sandbox`, whose tables delete themselves after 7 days
- Read access to `shop` for a group, at the dataset level

Allow about 30 minutes.

## Prerequisites

- The [stage 1 tutorials](README.md#stage-1-storage-and-the-data-lake)

The copies are small, under 100 MB. Storage costs cents a month; the queries stay in the free tier.

## Step 1: Learn how BigQuery is built

- **Storage** and **compute** are separate. Data is stored in columns, compressed, and replicated. You pay for storage by the GB per month.
- Queries run on **slots**, units of CPU and memory that Google assigns. With **on-demand** pricing, you pay per byte a query reads, and Google chooses the slots. With **capacity** pricing (editions), you pay for slots by the hour, and queries are free.
- There are no indexes or servers to manage. Cost and speed depend mostly on **how much data a query reads**, which the next tutorials teach you to reduce.

## Step 2: Create the datasets

A dataset's location can't be changed later. Choose it to match the data you join with and the rules your data must follow.

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

bq --location=US mk --dataset \
  --description="Online shop warehouse" \
  --label=team:data \
  $DEV_PROJECT:shop

bq --location=US mk --dataset \
  --description="Scratch tables, deleted after 7 days" \
  --default_table_expiration=604800 \
  $DEV_PROJECT:sandbox

bq show --format=prettyjson $DEV_PROJECT:sandbox | grep -E '"location"|defaultTableExpirationMs'
```

`604800` seconds is 7 days. Every new table in `sandbox` gets that expiration, so forgotten test tables don't cost money forever.

## Step 3: Look at the source data

```bash
bq ls bigquery-public-data:thelook_ecommerce
bq show --schema --format=prettyjson bigquery-public-data:thelook_ecommerce.order_items | head -40
```

Note the columns of `orders`, `order_items`, `users`, and `products`. The next tutorials use them.

## Step 4: Copy the tables

Copy the four tables into `shop`, so your work doesn't depend on a public dataset that changes:

```sql
CREATE TABLE shop.orders      AS SELECT * FROM `bigquery-public-data.thelook_ecommerce.orders`;
CREATE TABLE shop.order_items AS SELECT * FROM `bigquery-public-data.thelook_ecommerce.order_items`;
CREATE TABLE shop.users       AS SELECT * FROM `bigquery-public-data.thelook_ecommerce.users`;
CREATE TABLE shop.products    AS SELECT * FROM `bigquery-public-data.thelook_ecommerce.products`;
```

Run them in the console, or with `bq query --use_legacy_sql=false`. Then check the sizes:

```sql
SELECT table_name, total_rows, ROUND(total_logical_bytes / POW(1024, 2), 1) AS mb
FROM `region-us`.INFORMATION_SCHEMA.TABLE_STORAGE
WHERE table_schema = 'shop';
```

## Step 5: Control access per dataset

Grant read access to everything in `shop` to a group:

```bash
bq add-iam-policy-binding \
  --member=group:jdoe-learn-viewers@googlegroups.com \
  --role=roles/bigquery.dataViewer \
  $DEV_PROJECT:shop
```

To run queries, people also need `roles/bigquery.jobUser` on a project, which is where their query jobs run and are billed. Reading data and paying for queries are separate permissions.

## Step 6: Know the safety nets

- **Time travel**: you can query or restore a table as it was up to 7 days ago (the default window), with `FOR SYSTEM_TIME AS OF`.
- **Fail-safe**: after the time travel window, Google keeps deleted data for 7 more days, recoverable through support.

Try time travel:

```sql
SELECT COUNT(*) FROM shop.users FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 5 MINUTE);
```

## What you learned

- Storage and compute are separate; cost and speed depend on the bytes a query reads.
- A dataset fixes the location and can set default expiration, labels, and access for its tables.
- Reading data and running jobs are separate roles.

## Exercise

Create a table in `sandbox`, and check its expiration time with `bq show`. Then delete a row from `shop.users` by mistake, and restore the table with time travel into `sandbox.users_restored`.

## Next steps

- Next tutorial: [Estimate query cost](estimate-query-cost.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [BigQuery overview](https://docs.cloud.google.com/bigquery/docs/introduction)
- [Introduction to datasets](https://docs.cloud.google.com/bigquery/docs/datasets-intro)
- [Create datasets](https://docs.cloud.google.com/bigquery/docs/datasets)
- [Data retention with time travel and fail-safe](https://docs.cloud.google.com/bigquery/docs/time-travel)
