---
description: Publish a curated BigQuery dataset as a private listing in BigQuery sharing (formerly Analytics Hub), subscribe from a second project to get a read-only linked dataset, query it without a copy, and turn on egress restrictions.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, security]
last_reviewed:
---

# Share a dataset with BigQuery sharing

Another team wants your curated tables. You could copy them every night, and then maintain two copies. **BigQuery sharing**, called **Analytics Hub** until recently, lets them query your data in place instead. You publish a **listing** in an **exchange**, and they **subscribe**, which gives them a read-only **linked dataset** in their own project. In this tutorial you share `taxi_curated` with your prod project.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A private exchange, `learn_exchange`, in `europe-west1`, in the dev project
- A listing of the `taxi_curated` dataset
- A linked dataset, `shared_taxi`, in the prod project, that queries the dev data without a copy
- A listing that stops subscribers from copying or exporting the data

Allow about 35 minutes.

## Prerequisites

- The `taxi_curated` dataset from [stage 5](README.md#stage-5-transformation-and-orchestration)
- Both projects, `jdoe-learn-dev-4821` and `jdoe-learn-prod-4821`, with you as owner

Sharing is free. The subscriber's queries are billed to the subscriber's project. Storage stays billed to the publisher.

## Step 1: Learn the words

| Word | Meaning |
|---|---|
| Publisher | The project that owns the data: dev |
| Exchange | A container for listings, with its own access list |
| Listing | One shared dataset, with a description |
| Subscriber | Someone who subscribes to a listing: the prod project |
| Linked dataset | A read-only pointer to the shared dataset, in the subscriber's project |

## Step 2: Turn on the API

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
export PROD_PROJECT=jdoe-learn-prod-4821
gcloud services enable analyticshub.googleapis.com --project=$DEV_PROJECT
gcloud services enable analyticshub.googleapis.com bigquery.googleapis.com --project=$PROD_PROJECT
```

## Step 3: Create the exchange

1. In the dev project, open **BigQuery > Sharing**. (Older consoles call it **Analytics Hub**.)
2. Click **Create exchange**. Choose region `europe-west1`, the same as the dataset. Name it `learn_exchange`. Leave it **private**. Click **Create**.

The exchange can also be created with the REST API, which suits automation:

```bash
curl -X POST \
  -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  -H "Content-Type: application/json" \
  "https://analyticshub.googleapis.com/v1/projects/$DEV_PROJECT/locations/europe-west1/dataExchanges?dataExchangeId=learn_exchange" \
  -d '{"displayName": "learn_exchange"}'
```

## Step 4: Create the listing

1. Open `learn_exchange`, and click **Create listing**.
2. Choose the source dataset `taxi_curated`.
3. Name it `taxi_curated_daily`. Add a description: what the tables hold, how often they change, and whom to ask.
4. Leave **Restrict data egress** off for now. You turn it on in step 7.
5. Click **Publish**.

## Step 5: Let the prod project subscribe

Subscribers need the role Analytics Hub Subscriber (`roles/analyticshub.subscriber`) on the listing or the exchange. As owner of both projects, you already have it. To share with another team, open the listing, click **Set permissions**, and add their group with that role.

## Step 6: Subscribe and query

1. Switch the console to the **prod** project.
2. Open **BigQuery > Sharing**, click **Search listings**, and find `taxi_curated_daily`. If you don't see it, open the listing in the dev project, copy its link, and open the link while the prod project is selected.
3. Click **Subscribe**. Choose project `jdoe-learn-prod-4821` and name the linked dataset `shared_taxi`. Click **Save**.

Query it from the prod project:

```bash
bq --project_id=$PROD_PROJECT query --use_legacy_sql=false \
  'SELECT pickup_zone, SUM(revenue) AS revenue
   FROM shared_taxi.daily_zone_revenue
   GROUP BY pickup_zone ORDER BY revenue DESC LIMIT 5'
```

Check that nothing was copied. The linked dataset holds no storage in prod:

```bash
bq --project_id=$PROD_PROJECT query --use_legacy_sql=false \
  'SELECT table_schema, SUM(total_logical_bytes) AS bytes
   FROM `region-europe-west1`.INFORMATION_SCHEMA.TABLE_STORAGE
   GROUP BY table_schema'
```

`shared_taxi` is not listed, or shows 0 bytes. Now rerun the Dataform pipeline in dev, or change a row in `daily_zone_revenue`. The prod query sees the change at once.

Try to write to it:

```bash
bq --project_id=$PROD_PROJECT query --use_legacy_sql=false \
  'DELETE FROM shared_taxi.daily_zone_revenue WHERE TRUE'
```

It fails: a linked dataset is read-only.

## Step 7: Restrict egress

Subscribers can still copy the data into their own tables. If the data must not leave your control:

1. In the dev project, open the listing and click **Edit**.
2. Turn on **Restrict data egress**, which blocks copying, exporting, and writing query results to permanent tables. Save.
3. Unsubscribe and subscribe again from prod, so the new rules apply to the linked dataset.

Then try a copy from prod, into a dataset of its own:

```bash
bq --project_id=$PROD_PROJECT --location=europe-west1 mk --dataset copies
bq --project_id=$PROD_PROJECT query --use_legacy_sql=false \
  'CREATE TABLE copies.revenue_copy AS SELECT * FROM shared_taxi.daily_zone_revenue'
```

It fails. Reading still works.

## Step 8: Clean up

1. In the prod project, delete the linked dataset and the test dataset: `bq --project_id=$PROD_PROJECT rm -r -f shared_taxi` and `bq --project_id=$PROD_PROJECT rm -r -f copies`. Deleting the linked dataset removes the subscription, not the data.
2. In the dev project, open **BigQuery > Sharing**, delete the listing, then the exchange.

## What you learned

- BigQuery sharing lets other projects query a dataset in place, through a read-only linked dataset.
- The publisher pays for storage; the subscriber pays for its queries.
- Changes in the source are seen at once, with no copy jobs.
- Egress restrictions stop subscribers from copying or exporting the data.

## Exercise

Create an **authorized view** in a new dataset `taxi_public` that hides `avg_distance`, and list `taxi_public` instead of `taxi_curated`. Subscribe from prod and check which columns the subscriber can see. Think about why the view needs to be authorized on `taxi_curated`.

## Next steps

- Next tutorial: [Serve results to an application](serve-results-to-an-application.md)
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Introduction to BigQuery sharing](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [Manage data exchanges](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-exchanges)
- [Manage listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-listings)
- [View and subscribe to listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-view-subscribe-listings)
