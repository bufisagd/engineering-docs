---
description: Label Google Cloud resources, export billing data to BigQuery, and query cost by project and by label.
owner: Claude
status: draft
level: beginner
topics: [gcp, monitoring, analytics]
last_reviewed:
---

# Track costs with labels

A budget tells you **that** you are spending. Labels and the billing export tell you **who** and **what** is spending. In this tutorial you label resources, send your billing data to BigQuery, and ask it questions with SQL.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Labels on a project and a bucket
- The standard billing export, writing into a BigQuery dataset
- Two queries that show cost per project and per team

Allow about 30 minutes, plus a wait of up to a day for the first billing data.

## Prerequisites

- [Create projects](create-projects.md), with labels set on both projects
- [Set a budget alert](set-a-budget-alert.md)
- The Billing Account Administrator role

The export itself is free. You pay for BigQuery storage and queries, which for this tutorial stay within the free tier.

## Step 1: Learn the label rules

A label is a `key=value` pair on a resource, such as `team=data` or `env=prod`.

- Keys and values use lowercase letters, digits, `-`, and `_`, and are at most 63 characters.
- A resource can have up to 64 labels.
- Agree on a small set of keys for the whole team, such as `team`, `env`, and `app`. Labels that differ in spelling (`Team`, `team-name`) can't be added up.

## Step 2: Label resources

Your projects already have labels from when you created them:

```bash
gcloud projects describe $DEV_PROJECT --format="value(labels)"
```

Most resources accept labels when you create them and with an `update` command later. Create a bucket and label it:

```bash
gcloud storage buckets create gs://$DEV_PROJECT-labels-demo --location=europe-west1
gcloud storage buckets update gs://$DEV_PROJECT-labels-demo --update-labels=team=learning,app=demo
gcloud storage buckets describe gs://$DEV_PROJECT-labels-demo --format="value(labels)"
```

To change a project's labels after creation, use the console (**IAM & Admin > Labels**) or the alpha command `gcloud alpha projects update PROJECT_ID --update-labels=...`. Alpha commands can change without notice, so don't use them in scripts.

## Step 3: Create a dataset for the export

Keep billing data in one place. In real use, this is a project of its own that only finance and platform staff can read. For practice, use the dev project:

```bash
bq --location=EU mk --dataset $DEV_PROJECT:billing_export
```

## Step 4: Turn on the billing export

The export is set up in the console, not with `gcloud`.

1. Go to **Billing > Billing export > BigQuery export**.
2. Under **Standard usage cost**, choose **Edit settings**.
3. Choose the dev project and the `billing_export` dataset, and save.

Google creates a table named like `gcp_billing_export_v1_0X0X0X_0X0X0X_0X0X0X`. Data starts to arrive within a few hours to a day, and it doesn't include all of your earlier costs. Turn the export on early in any real project: you can't get the missing history back later.

## Step 5: Query cost per project

When data has arrived, find the exact table name:

```bash
bq ls $DEV_PROJECT:billing_export
```

Then run, replacing the table name:

```sql
SELECT project.id                    AS project,
       ROUND(SUM(cost), 2)           AS cost,
       ROUND(SUM(IFNULL((SELECT SUM(c.amount) FROM UNNEST(credits) AS c), 0)), 2) AS credits,
       currency
FROM `jdoe-learn-dev-4821.billing_export.gcp_billing_export_v1_0X0X0X_0X0X0X_0X0X0X`
WHERE usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY project, currency
ORDER BY cost DESC;
```

You can run it with `bq query --use_legacy_sql=false '...'` or in the BigQuery console. On a trial account, `credits` is negative and almost cancels `cost`: that is the free credit at work.

## Step 6: Query cost per team

Each row has two label columns: `labels` for the resource's own labels, and `project.labels` for the project's labels. Both are lists of key and value pairs, so you open them with `UNNEST`:

```sql
SELECT l.value             AS team,
       service.description AS service,
       ROUND(SUM(cost), 2) AS cost
FROM `jdoe-learn-dev-4821.billing_export.gcp_billing_export_v1_0X0X0X_0X0X0X_0X0X0X`,
     UNNEST(project.labels) AS l
WHERE l.key = 'team'
  AND usage_start_time >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
GROUP BY team, service
ORDER BY cost DESC;
```

Costs from resources without the label are missing from this result. Comparing its total with the query in step 5 shows how much of your spending is unlabeled.

## Step 7: See the same in the console

Go to **Billing > Reports**. Group by **Project**, then by **Label** and choose `team`. The console is good for a quick look; the export is good for your own reports, alerts, and history beyond what the console shows.

## Step 8: Clean up

Delete the demo bucket, but keep the export running:

```bash
gcloud storage buckets delete gs://$DEV_PROJECT-labels-demo
```

## What you learned

- Labels let you split costs by team, environment, or application, if everyone uses the same keys.
- The billing export sends detailed cost data to BigQuery, starting from when you turn it on.
- Resource labels and project labels are separate columns.
- Unlabeled resources show up as cost you can't assign.

## Exercise

Write a query that shows your cost per day for the last 14 days, and save it as a view in the `billing_export` dataset. In stage 5 you will learn to alert on it.

## Next steps

- Next stage: [Stage 2: Identity and access](README.md#stage-2-identity-and-access)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Creating and managing labels](https://docs.cloud.google.com/resource-manager/docs/creating-managing-labels)
- [Export Cloud Billing data to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- [Structure of the standard usage cost export](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery-tables/standard-usage)
- [Cloud Billing reports](https://docs.cloud.google.com/billing/docs/how-to/reports)
