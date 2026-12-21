---
description: Export a BigQuery summary table to Bigtable with EXPORT DATA, so an application can read one row in milliseconds, and learn the Enterprise reservation and app profile it needs.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, storage]
last_reviewed:
---

# Serve results to an application

BigQuery answers big questions in seconds. An application, such as a taxi app showing "typical fare from this zone", needs one small answer in milliseconds, thousands of times a second. For that, copy the results to a database built for fast lookups by key. BigQuery can export straight to **Bigtable**. In this tutorial you export zone statistics and read one zone's row.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

> **Warning: this tutorial uses two paid resources that bill by the hour.** Export to Bigtable works only with a BigQuery **Enterprise** or **Enterprise Plus** edition reservation, not with on-demand queries. A Bigtable instance bills for its nodes every hour. Check the [BigQuery pricing](https://cloud.google.com/bigquery/pricing) and [Bigtable pricing](https://cloud.google.com/bigtable/pricing) pages, do the tutorial in one sitting, and delete both in step 8. If you can't use paid capacity, read the tutorial without running it.

## What you will have at the end

- A Bigtable instance, `learn-bt`, with a table `zone_stats`
- A BigQuery Enterprise reservation that runs the export
- One `EXPORT DATA` statement that writes a row per taxi zone to Bigtable
- A lookup of one zone, read by its key
- Nothing left running

Allow about 45 minutes.

## Prerequisites

- `taxi_curated.daily_zone_revenue` from [stage 5](README.md#stage-5-transformation-and-orchestration)

## Step 1: Know the pattern

| Need | Where |
|---|---|
| Scan millions of rows, aggregate, join | BigQuery |
| Read one row by key, in milliseconds, at high volume | Bigtable, or Spanner or Memorystore |

The usual pattern, sometimes called **reverse ETL**: compute in BigQuery on a schedule, export the results keyed by what the application looks up, and let the application read the database.

## Step 2: Create the Bigtable instance and table

The Bigtable cluster must be in the same region as the dataset:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable bigtable.googleapis.com bigtableadmin.googleapis.com bigqueryreservation.googleapis.com

gcloud bigtable instances create learn-bt \
  --display-name="Learn Bigtable" \
  --cluster-config=id=learn-bt-c1,zone=europe-west1-b,nodes=1

gcloud bigtable instances tables create zone_stats \
  --instance=learn-bt --column-families=stats
```

## Step 3: Create an app profile for BigQuery

Exports from BigQuery need an app profile with **single-cluster routing** and **low priority**, so they don't slow down the application's reads:

```bash
gcloud bigtable app-profiles create bq-export \
  --instance=learn-bt \
  --route-to=learn-bt-c1 \
  --priority=PRIORITY_LOW \
  --description="Exports from BigQuery"
```

If your gcloud version doesn't accept `--priority`, create the app profile in the console: **Bigtable > learn-bt > App profiles > Create**, single-cluster routing to `learn-bt-c1`, priority **Low**.

## Step 4: Create a reservation

```bash
bq mk --reservation \
  --location=europe-west1 \
  --edition=ENTERPRISE \
  --slots=0 \
  --autoscale_max_slots=50 \
  learn-export

bq mk --reservation_assignment \
  --reservation_id=$DEV_PROJECT:europe-west1.learn-export \
  --job_type=QUERY \
  --assignee_type=PROJECT \
  --assignee_id=$DEV_PROJECT
```

- A baseline of 0 slots with autoscaling means you pay only for the slots used while queries run, for at least one minute each time.
- While the assignment exists, **all** queries of the dev project in `europe-west1` run on this reservation instead of on demand.

## Step 5: Export to Bigtable

Run this in the BigQuery console, replacing the project ID in the URI:

```sql
EXPORT DATA OPTIONS (
  uri = "https://bigtable.googleapis.com/projects/jdoe-learn-dev-4821/instances/learn-bt/appProfiles/bq-export/tables/zone_stats",
  format = "CLOUD_BIGTABLE"
) AS
SELECT
  CAST(pickup_zone_id AS STRING) AS rowkey,
  STRUCT(
    ANY_VALUE(pickup_zone) AS zone,
    SUM(trips) AS trips,
    ROUND(SUM(revenue) / SUM(trips), 2) AS avg_fare,
    ROUND(AVG(avg_distance), 2) AS avg_distance
  ) AS stats
FROM taxi_curated.daily_zone_revenue
WHERE pickup_zone_id IS NOT NULL
GROUP BY pickup_zone_id;
```

- The column named `rowkey` becomes the Bigtable row key: what the application looks up.
- Each `STRUCT` column becomes a **column family** with the same name, here `stats`, and its fields become columns.
- Running the export again overwrites the cells with new values, so it is safe to schedule.

## Step 6: Read one row

Install the `cbt` tool with `gcloud components install cbt`, or with your package manager's `google-cloud-cli-cbt` package if you installed gcloud that way. Then:

```bash
cbt -project=$DEV_PROJECT -instance=learn-bt count zone_stats
cbt -project=$DEV_PROJECT -instance=learn-bt lookup zone_stats 132
```

Zone 132 is JFK Airport. The lookup prints its columns. An application does the same with a Bigtable client library, and gets the row in a few milliseconds whatever the table's size.

The values are stored as bytes. Numbers are written in a binary encoding by default; see the export documentation to choose the encoding, or to write them as text, through `bigtable_options`.

## Step 7: Keep it fresh

To refresh the table every day, put the `EXPORT DATA` statement in a scheduled query, as in [Schedule queries and workflows](schedule-queries-and-workflows.md). BigQuery can also export **continuously** with a continuous query, for data that must be fresh within seconds. Both need the reservation to stay in place, which is a cost to plan for.

## Step 8: Delete everything

**Do not skip this step.**

```bash
bq rm --reservation_assignment $DEV_PROJECT:europe-west1.ASSIGNMENT_ID
bq rm --reservation --location=europe-west1 $DEV_PROJECT:europe-west1.learn-export
gcloud bigtable instances delete learn-bt --quiet
```

Find `ASSIGNMENT_ID` with `bq ls --reservation_assignment --location=europe-west1`. The reservation can't be deleted while it has assignments. Check **BigQuery > Capacity management** and **Bigtable** in the console: both should be empty. Queries in the dev project run on demand again.

## What you learned

- Applications that need fast lookups read from a database, not from BigQuery.
- `EXPORT DATA` with `format = "CLOUD_BIGTABLE"` writes query results to Bigtable, with `rowkey` as the key and each `STRUCT` as a column family.
- The export needs an Enterprise reservation and a low-priority, single-cluster app profile.

## Exercise

Change the row key to `zone_id#hour` with the trips and average fare for each pickup hour, so the application can look up "zone 132 at 18:00". Think about how many rows this creates, and why Bigtable row keys are designed around the lookups the application makes.

## Next steps

- Next tutorial: [Train a model with BigQuery ML](train-a-model-with-bigquery-ml.md)
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Export data to Bigtable](https://docs.cloud.google.com/bigquery/docs/export-to-bigtable)
- [Introduction to reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Bigtable app profiles](https://docs.cloud.google.com/bigtable/docs/app-profiles)
- [cbt CLI overview](https://docs.cloud.google.com/bigtable/docs/cbt-overview)
