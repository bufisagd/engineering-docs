---
description: Use BigQuery INFORMATION_SCHEMA.JOBS views to rank queries and users by bytes billed and slot time, label jobs by team, and find the tables that cost the most to store.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, monitoring]
last_reviewed:
---

# Find expensive queries

When the BigQuery bill jumps, you need to know which queries, which people, and which tables caused it. The **`INFORMATION_SCHEMA.JOBS`** views keep 180 days of job history. In this tutorial you turn that history into a cost report.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A ranking of the most expensive queries in the project over the last 7 days
- Cost per user and per label
- The tables that cost the most to store

Allow about 25 minutes.

## Prerequisites

- [Create a materialized view](create-a-materialized-view.md)

Querying the `INFORMATION_SCHEMA` views is billed like other queries; these are tiny.

## Step 1: Know the views

| View | Shows |
|---|---|
| `JOBS_BY_USER` | Your own jobs |
| `JOBS_BY_PROJECT` (or `JOBS`) | All jobs in the project. Needs a role such as BigQuery Resource Viewer. |
| `JOBS_BY_ORGANIZATION` | All jobs in the organization |

Each view is **regional**: `region-us` sees jobs that ran in `US`, `region-europe-west1` those in `europe-west1`. Check every region you use.

## Step 2: Rank queries by bytes billed

```sql
SELECT
  user_email,
  job_id,
  ROUND(total_bytes_billed / POW(1024, 3), 2) AS gib_billed,
  ROUND(total_slot_ms / 1000 / 60, 1)         AS slot_minutes,
  LEFT(query, 100)                            AS query_start
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
  AND state = 'DONE'
ORDER BY total_bytes_billed DESC
LIMIT 10;
```

- With on-demand pricing, **bytes billed** drive the cost.
- With capacity pricing, **slot time** does.

To estimate on-demand cost, multiply TiB billed (`total_bytes_billed / POW(1024, 4)`) by the price per TiB for the region, and subtract the free tier.

## Step 3: Find repeated queries

One cheap query run 10,000 times a day can cost more than one big query. Group by the query's normalized hash:

```sql
SELECT
  query_info.query_hashes.normalized_literals AS query_hash,
  COUNT(*)                                    AS runs,
  ROUND(SUM(total_bytes_billed) / POW(1024, 3), 2) AS gib_billed,
  ANY_VALUE(LEFT(query, 100))                 AS example
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
GROUP BY query_hash
ORDER BY gib_billed DESC
LIMIT 10;
```

## Step 4: Cost by user and by label

```sql
SELECT user_email, COUNT(*) AS jobs,
       ROUND(SUM(total_bytes_billed) / POW(1024, 3), 2) AS gib_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY user_email
ORDER BY gib_billed DESC;
```

Pipelines should **label** their jobs, so you can see cost by team or pipeline:

```bash
bq query --use_legacy_sql=false --label=team:data --label=pipeline:daily-report \
  'SELECT COUNT(*) FROM shop.fact_sales_pc'
```

```sql
SELECT l.value AS team, ROUND(SUM(total_bytes_billed) / POW(1024, 3), 2) AS gib_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS, UNNEST(labels) AS l
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  AND l.key = 'team'
GROUP BY team;
```

## Step 5: Find the costly tables to store

```sql
SELECT
  table_schema,
  table_name,
  ROUND(active_logical_bytes / POW(1024, 3), 2)    AS active_gib,
  ROUND(long_term_logical_bytes / POW(1024, 3), 2) AS long_term_gib,
  ROUND(time_travel_physical_bytes / POW(1024, 3), 2) AS time_travel_gib
FROM `region-us`.INFORMATION_SCHEMA.TABLE_STORAGE
ORDER BY active_logical_bytes DESC
LIMIT 10;
```

Tables not changed for 90 days move to **long-term** storage automatically, at about half the price.

## What you learned

- `INFORMATION_SCHEMA.JOBS` keeps 180 days of jobs per region, with bytes and slot time.
- Group by query hash to catch cheap queries run very often.
- Labels show cost per team or pipeline; `TABLE_STORAGE` shows storage cost per table.

## Exercise

Save the query from step 2 as a view in `sandbox` and build a one-page Looker Studio report on it, or schedule it to write a daily table. Who would you show it to, and how often?

## Next steps

- Next stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- All tutorials for this stage: [Stage 2: BigQuery as the warehouse](README.md#stage-2-bigquery-as-the-warehouse)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-2-bigquery-as-the-warehouse), stage 2

## Sources

- [JOBS view](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs)
- [TABLE_STORAGE view](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage)
- [Add labels to jobs](https://docs.cloud.google.com/bigquery/docs/adding-labels#job-label)
- [Estimate and control costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
