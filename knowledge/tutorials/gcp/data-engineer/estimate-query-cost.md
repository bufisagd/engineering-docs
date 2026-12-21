---
description: Estimate BigQuery query cost with a dry run, cap it with maximum bytes billed, avoid common mistakes such as SELECT * with LIMIT, and compare on-demand and capacity pricing.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance]
last_reviewed:
---

# Estimate query cost

With on-demand pricing, BigQuery charges for the bytes a query reads. You can know that number **before** you run the query. In this tutorial you estimate costs, cap them, and learn the habits that keep them low.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Dry-run estimates for several versions of one query
- A query refused because it would read more than a limit you set
- A comparison of on-demand and capacity pricing for your use

Allow about 25 minutes.

## Prerequisites

- [Create datasets](create-datasets.md)

Dry runs are free.

## Step 1: Dry-run a query

```bash
gcloud config configurations activate learn-dev

bq query --use_legacy_sql=false --dry_run \
  'SELECT * FROM shop.order_items'

bq query --use_legacy_sql=false --dry_run \
  'SELECT order_id, sale_price FROM shop.order_items'
```

Each prints how many bytes the query **will** process. The second reads two columns, so it is much smaller. The console shows the same estimate at the top right of the editor, before you click **Run**.

## Step 2: See what doesn't help

```bash
bq query --use_legacy_sql=false --dry_run \
  'SELECT * FROM shop.order_items LIMIT 10'

bq query --use_legacy_sql=false --dry_run \
  "SELECT * FROM shop.order_items WHERE status = 'Complete'"
```

Both estimate the same bytes as `SELECT *` on the whole table. `LIMIT` and a `WHERE` on an ordinary column don't reduce what is read, because BigQuery reads whole columns. Partitioning and clustering do, in the next tutorials.

To look at sample rows for free, use a preview:

```bash
bq head --max_rows=10 shop.order_items
```

## Step 3: Cap a query

Set the most bytes a query may bill. If the query would read more, it fails without cost:

```bash
bq query --use_legacy_sql=false --maximum_bytes_billed=1000000 \
  'SELECT * FROM shop.order_items'
```

The query is refused. In the console, set the same under **More > Query settings > Maximum bytes billed**. Administrators can also set **custom quotas** per project or per user per day.

On-demand queries bill at least 10 MB for each table they read, so tiny tables still cost a little.

## Step 4: Compare the pricing models

| | On-demand | Capacity (editions) |
|---|---|---|
| You pay for | Bytes processed by each query | Slots, per hour, with autoscaling |
| Free tier | First 1 TiB of queries per month | None |
| Predictable cost | No; a bad query can cost a lot | Yes, within the limits you set |
| Good for | Small or irregular use | Steady, heavy use, or a fixed budget |

Editions come in Standard, Enterprise, and Enterprise Plus, with more features at each level. You can mix: put some projects on a reservation and leave others on demand.

Storage has its own choice per dataset: **logical** bytes (uncompressed) or **physical** bytes (compressed). Physical is often cheaper for well-compressed data, but time travel bytes are billed too. After changing the billing model, you must wait 14 days to change it again.

## Step 5: Build the habits

- Select only the columns you need.
- Filter on partition columns, and put clustered columns in filters (tutorials 3 and 4).
- Dry-run new queries on big tables.
- Write intermediate results to a table in `sandbox`, instead of re-running a big query.
- Set `maximum_bytes_billed` in scheduled queries and pipelines.

## What you learned

- A dry run gives the exact bytes a query will read, for free.
- `LIMIT` and ordinary filters don't reduce bytes; selecting fewer columns does.
- On-demand charges per byte; editions charge per slot hour.

## Exercise

Find the current on-demand price per TiB for the `US` multi-region on the pricing page. Calculate what `SELECT * FROM shop.order_items` would cost if the table were 1,000 times bigger, and what the two-column version would cost.

## Next steps

- Next tutorial: [Partition a table](partition-a-table.md)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [Estimate and control costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- [BigQuery pricing](https://cloud.google.com/bigquery/pricing)
- [Introduction to BigQuery editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
- [Storage billing models](https://docs.cloud.google.com/bigquery/docs/datasets-intro#dataset_storage_billing_models)
