---
description: Connect Looker Studio to a curated BigQuery table, build a dashboard with a scorecard, a time series, a table, and a date filter, define revenue once as a calculated field, and choose between owner's and viewer's credentials.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, security]
last_reviewed:
---

# Build a Looker Studio dashboard

The curated tables from stage 5 are ready for people who don't write SQL. **Looker Studio** is Google's free tool for dashboards on BigQuery. In this tutorial you build a dashboard of taxi revenue, and decide whose access rules it uses.

> **Status: draft.** Based on the Google Cloud and Looker Studio documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Looker Studio data source on `taxi_curated.daily_zone_revenue`
- A calculated field for average fare, defined once in the data source
- A dashboard with a scorecard, a time series, a table, and a date filter
- A dashboard shared with your second account, using the viewer's own credentials

Allow about 40 minutes.

## Prerequisites

- [Build a Dataform pipeline](build-a-dataform-pipeline.md), with `taxi_curated.daily_zone_revenue`
- Your second account, `tester@gmail.com`, from the [foundations path](../foundations/grant-and-remove-roles.md)

Looker Studio is free. The dashboard runs BigQuery queries, billed to the project of the credentials it uses. The table is small.

## Step 1: Know Looker and Looker Studio

| | Looker Studio | Looker |
|---|---|---|
| Cost | Free (Looker Studio Pro is paid) | Paid |
| Metrics defined | In each data source | Once, in a central model (LookML) that every dashboard uses |
| Good for | Team dashboards, quick reports | One definition of "revenue" across a company |

The path asks for a **semantic layer**: one place where "revenue" is defined. Looker does that with LookML. In Looker Studio, the closest you get is a calculated field in a shared data source, which you build in step 3.

## Step 2: Create the data source

1. Open [lookerstudio.google.com](https://lookerstudio.google.com) with your main account.
2. Click **Create > Data source**, and choose **BigQuery**.
3. Choose **My projects > jdoe-learn-dev-4821 > taxi_curated > daily_zone_revenue**. Click **Connect**.

Looker Studio lists the fields. Check their types: `trip_date` is a **Date**, `trips` and `revenue` are **Numbers** with aggregation **Sum**.

## Step 3: Define a metric once

Click **Add a field > Add calculated field**. Name it `Average fare` and enter:

```text
SUM(revenue) / SUM(trips)
```

Set its type to **Currency (USD)**. Every chart that uses this data source now calculates average fare the same way. Dividing two sums is the right way. The average of daily averages would give small zones as much weight as busy ones.

## Step 4: Choose whose credentials to use

At the top of the data source, find **Data credentials**:

- **Owner's credentials**: every viewer sees what **you** can see. Viewers don't need access to BigQuery. Queries are billed to your project.
- **Viewer's credentials**: each viewer sees only what **they** can see in BigQuery. Row-level security and column access rules apply per person.

Choose **Viewer's credentials**. The dashboard then respects the access rules you set in BigQuery, which is what the path's stage 7 asks for. Then click **Create report**.

## Step 5: Build the dashboard

Add these charts with **Add a chart**:

1. A **Scorecard** with metric `revenue`. Add a second scorecard with `Average fare`.
2. A **Time series** with dimension `trip_date` and metric `revenue`.
3. A **Table** with dimension `pickup_zone`, metrics `trips`, `revenue`, and `Average fare`, sorted by `revenue` descending, 10 rows per page.
4. A **Date range control**, set by default to the months you loaded.

Change the date range and watch every chart update. Click **View** to see the dashboard as viewers will.

## Step 6: See the queries

Each chart runs a query in BigQuery. Find them:

```sql
SELECT creation_time, user_email, total_bytes_processed, LEFT(query, 120) AS query
FROM `region-europe-west1`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR)
  AND query LIKE '%daily_zone_revenue%'
ORDER BY creation_time DESC;
```

A dashboard with many viewers and charts runs many queries. The next tutorial makes them faster.

## Step 7: Share it

1. Click **Share**, and add `tester@gmail.com` as a **Viewer**.
2. Open the dashboard as `tester@gmail.com`, in a private browser window. The charts show an error: the tester can't read the table.
3. Grant the tester access to the dataset only:

```bash
bq add-iam-policy-binding --member=user:tester@gmail.com \
  --role=roles/bigquery.dataViewer $DEV_PROJECT:taxi_curated
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/bigquery.jobUser
```

4. Reload the dashboard as the tester. The charts now load, with the tester's access.

## Step 8: Clean up

Keep the dashboard for the next tutorial. When you are done with this stage, remove the tester's access:

```bash
bq remove-iam-policy-binding --member=user:tester@gmail.com \
  --role=roles/bigquery.dataViewer $DEV_PROJECT:taxi_curated
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=user:tester@gmail.com --role=roles/bigquery.jobUser
```

## What you learned

- Looker Studio builds dashboards on BigQuery tables. Looker adds a central semantic model.
- Define a metric once, as a calculated field, and compute ratios from sums.
- Viewer's credentials make a dashboard respect each person's BigQuery access.
- Every chart is a BigQuery query, which you can find in `INFORMATION_SCHEMA.JOBS`.

## Exercise

Add a **row access policy** on `daily_zone_revenue` that lets the tester see only one borough's zones (you may need to add a borough column in Dataform first). Reload the dashboard as each account, and compare the totals.

## Next steps

- Next tutorial: [Speed up dashboards with BI Engine](speed-up-dashboards-with-bi-engine.md)
- All tutorials for this stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-7-serving-data-and-machine-learning), stage 7

## Sources

- [Looker Studio overview](https://docs.cloud.google.com/looker/docs/studio)
- [Connect to BigQuery from Looker Studio](https://docs.cloud.google.com/bigquery/docs/visualize-looker-studio)
- [Data credentials in Looker Studio](https://support.google.com/looker-studio/answer/6371135)
- [Introduction to Looker](https://docs.cloud.google.com/looker/docs/intro)
