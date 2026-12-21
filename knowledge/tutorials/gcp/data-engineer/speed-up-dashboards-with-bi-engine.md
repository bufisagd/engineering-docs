---
description: Reserve BigQuery BI Engine memory for a dashboard's tables, check in the job statistics which queries it accelerated and why others weren't, and remove the reservation.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, performance]
last_reviewed:
---

# Speed up dashboards with BI Engine

A dashboard with many viewers runs the same kinds of query again and again. **BI Engine** keeps the data those queries need in memory, and answers them faster. You reserve the memory for a region, and BigQuery uses it on its own. In this tutorial you reserve a little memory for the dashboard from the last tutorial.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A 1 GiB BI Engine reservation in `europe-west1`, with `daily_zone_revenue` as a preferred table
- Job statistics that show which queries BI Engine accelerated
- No reservation left

Allow about 25 minutes.

## Prerequisites

- [Build a Looker Studio dashboard](build-a-looker-studio-dashboard.md)
- The role BigQuery Resource Admin (`roles/bigquery.resourceAdmin`) on the project. As project owner, you have it.

Cost: BI Engine bills per GiB of reserved memory, per hour, for as long as the reservation exists. Check the [BigQuery pricing page](https://cloud.google.com/bigquery/pricing#bi_engine_pricing). Remove it in step 6.

## Step 1: Measure the table

The reservation should hold the columns and rows the dashboard reads. Start from the table's size:

```sql
SELECT table_name, ROUND(total_logical_bytes / POW(1024, 2), 1) AS mib
FROM `region-europe-west1`.INFORMATION_SCHEMA.TABLE_STORAGE
WHERE table_schema = 'taxi_curated';
```

`daily_zone_revenue` is a few MiB. The smallest reservation, 1 GiB, is more than enough.

## Step 2: Look at the queries before

Open the dashboard and change the date range a few times. Then look at the queries:

```sql
SELECT creation_time,
       TIMESTAMP_DIFF(end_time, start_time, MILLISECOND) AS ms,
       bi_engine_statistics.bi_engine_mode AS bi_mode
FROM `region-europe-west1`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 MINUTE)
  AND query LIKE '%daily_zone_revenue%'
ORDER BY creation_time DESC;
```

`bi_mode` is empty: BI Engine was not used. Note the times.

## Step 3: Reserve memory

Run this in the BigQuery console. Replace the project ID:

```sql
ALTER BI_CAPACITY `jdoe-learn-dev-4821.region-europe-west1.default`
SET OPTIONS (
  size_gb = 1,
  preferred_tables = ['jdoe-learn-dev-4821.taxi_curated.daily_zone_revenue']
);
```

- There is one BI Engine reservation per project and region, always named `default`.
- `preferred_tables` limits BI Engine to the tables you list, so other queries don't push them out of memory.

The same with the `bq` tool:

```bash
bq --project_id=$DEV_PROJECT update --reservation --location=europe-west1 --bi_reservation_size=1
```

If the `ALTER` statement fails on the location name, try `europe-west1` instead of `region-europe-west1`, as the documentation shows `LOCATION_ID` there.

## Step 4: Look at the queries after

Wait a few minutes, use the dashboard again, and run the query from step 2.

| `bi_mode` | Meaning |
|---|---|
| `FULL` | BI Engine answered the whole query |
| `PARTIAL` | BI Engine answered part of it |
| `DISABLED` | BI Engine did not help; the reason is in `bi_engine_reasons` |

See the reasons for queries that were not accelerated:

```sql
SELECT creation_time, bi_engine_statistics.bi_engine_mode AS bi_mode, r.code, r.message
FROM `region-europe-west1`.INFORMATION_SCHEMA.JOBS_BY_PROJECT,
     UNNEST(bi_engine_statistics.bi_engine_reasons) AS r
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 MINUTE);
```

Common reasons: the table is not in `preferred_tables`, the reservation is too small, or the query uses a feature BI Engine doesn't support.

## Step 5: Know when it helps

- BI Engine helps most for dashboards: many small, repeated queries on the same tables.
- On a table this small, the difference may be small. On tables of tens of GiB with many users, it is large.
- It doesn't replace good tables. Partitioning, clustering, and summary tables still matter.

## Step 6: Remove the reservation

```sql
ALTER BI_CAPACITY `jdoe-learn-dev-4821.region-europe-west1.default`
SET OPTIONS (size_gb = 0);
```

Or:

```bash
bq --project_id=$DEV_PROJECT update --reservation --location=europe-west1 --bi_reservation_size=0
```

In the console, **BigQuery > BI Engine** should show no reservation for `europe-west1`.

## What you learned

- BI Engine keeps data in memory for repeated dashboard queries.
- A reservation is per project and region, and preferred tables decide what it holds.
- `bi_engine_statistics` in `INFORMATION_SCHEMA.JOBS` shows whether each query used it, and why not.

## Exercise

Before removing the reservation, add `taxi.trips` to `preferred_tables`, and run a query that groups all trips by day. Check its `bi_mode` and reasons, and explain the result from the table's size.

## Next steps

- Next tutorial: [Share a dataset with BigQuery sharing](share-a-dataset-with-bigquery-sharing.md)
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Introduction to BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro)
- [Reserve BI Engine capacity](https://docs.cloud.google.com/bigquery/docs/bi-engine-reserve-capacity)
- [Monitor BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-monitor)
