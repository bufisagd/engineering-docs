---
description: Run BigQuery SQL on a schedule three ways, with a scheduled query, a Dataform workflow configuration, and a Cloud Workflows workflow started by Cloud Scheduler, and learn when to use each.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, automation]
last_reviewed:
---

# Schedule queries and workflows

A transformation that you run by hand is not a pipeline yet. Google Cloud has several ways to run SQL on a schedule, from a single query to a chain of steps. In this tutorial you try three of them, from the simplest up.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A **scheduled query** that rebuilds a summary table every day
- A Dataform **release configuration** and **workflow configuration** that run your Dataform pipeline every day
- A **Workflows** workflow that runs two queries in order, started every day by Cloud Scheduler

Allow about 45 minutes.

## Prerequisites

- [Build a Dataform pipeline](build-a-dataform-pipeline.md), pushed to the default branch
- The `taxi` and `taxi_curated` datasets in `europe-west1`

Cost: each run is a small query. Workflows and Cloud Scheduler have free tiers (Cloud Scheduler: 3 jobs per billing account) that cover this tutorial. Pause or delete the schedules at the end.

## Step 1: Choose the tool

| Tool | Runs | Use it for |
|---|---|---|
| Scheduled query | One SQL script | A single summary table, a nightly cleanup |
| Dataform workflow configuration | A Dataform pipeline, in dependency order, with tests | Your SQL transformations |
| Workflows | Steps that call Google Cloud APIs, with conditions and retries | Light orchestration across services |
| Airflow (next tutorial) | DAGs of tasks across many systems, with backfills | Many pipelines, complex dependencies |

## Step 2: Create a scheduled query

Set up the project and a service account for schedules:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable bigquerydatatransfer.googleapis.com workflows.googleapis.com \
  workflowexecutions.googleapis.com cloudscheduler.googleapis.com

gcloud iam service-accounts create sql-scheduler --display-name="Runs scheduled SQL"
export SCHED_SA=sql-scheduler@$DEV_PROJECT.iam.gserviceaccount.com
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$SCHED_SA --role=roles/bigquery.jobUser
bq add-iam-policy-binding --member=serviceAccount:$SCHED_SA \
  --role=roles/bigquery.dataViewer $DEV_PROJECT:taxi
bq add-iam-policy-binding --member=serviceAccount:$SCHED_SA \
  --role=roles/bigquery.dataEditor $DEV_PROJECT:taxi_curated

# You need to act as the service account to create schedules that use it
gcloud iam service-accounts add-iam-policy-binding $SCHED_SA \
  --member=user:$(gcloud config get-value account) --role=roles/iam.serviceAccountUser
```

Create the scheduled query. It replaces `taxi_curated.monthly_revenue` every day:

```bash
bq mk --transfer_config \
  --location=europe-west1 \
  --data_source=scheduled_query \
  --display_name="monthly revenue" \
  --target_dataset=taxi_curated \
  --service_account_name=$SCHED_SA \
  --schedule="every day 05:00" \
  --params='{
    "query": "SELECT DATE_TRUNC(DATE(pickup_at), MONTH) AS month, COUNT(*) AS trips, ROUND(SUM(total_amount), 2) AS revenue FROM taxi.trips GROUP BY month",
    "destination_table_name_template": "monthly_revenue",
    "write_disposition": "WRITE_TRUNCATE"
  }'
```

- Times in `--schedule` are in UTC.
- For a query that writes with DML (`MERGE`, `INSERT`), leave out `--target_dataset` and the last two parameters: the query itself says where to write.

Run it now instead of waiting. Find the configuration's name, then start a run:

```bash
bq ls --transfer_config --transfer_location=europe-west1
bq mk --transfer_run --run_time="$(date -u +%Y-%m-%dT%H:%M:%SZ)" CONFIG_NAME
```

Replace `CONFIG_NAME` with the `name` from the list, which looks like `projects/123/locations/europe-west1/transferConfigs/abc`. After a minute, check:

```sql
SELECT * FROM taxi_curated.monthly_revenue ORDER BY month;
```

In the console, **BigQuery > Scheduled queries** shows each run, and its error if it failed.

## Step 3: Schedule the Dataform pipeline

Dataform schedules in two parts:

- A **release configuration** compiles the code from a Git branch on a schedule.
- A **workflow configuration** runs the newest compiled code on a schedule.

1. Open **BigQuery > Dataform > learn-dataform > Releases & scheduling**.
2. Click **Create production release**. Name it `production`, with Git commitish `main` (or your default branch) and a frequency of `0 4 * * *` (every day at 04:00). Click **Create**.
3. Under **Workflow configurations**, click **Create**. Name it `daily`, choose release `production`, frequency `30 4 * * *`, and service account `dataform-runner`. Select **All actions**. Click **Create**.
4. Open the workflow configuration and click **Execute now** to try it.

The run appears under **Workflow execution logs**, with each table, assertion, and its result. Changes pushed to the branch are picked up at the next compilation.

## Step 4: Write a workflow

A workflow is a YAML file of steps. This one rebuilds a table, then checks it, and fails if the check finds a problem. Save it as `daily-checks.yaml`:

```yaml
main:
  params: [args]
  steps:
    - init:
        assign:
          - project: ${sys.get_env("GOOGLE_CLOUD_PROJECT_ID")}
    - rebuild_monthly_revenue:
        call: googleapis.bigquery.v2.jobs.query
        args:
          projectId: ${project}
          body:
            useLegacySql: false
            location: europe-west1
            query: >
              CREATE OR REPLACE TABLE taxi_curated.monthly_revenue AS
              SELECT DATE_TRUNC(DATE(pickup_at), MONTH) AS month,
                     COUNT(*) AS trips, ROUND(SUM(total_amount), 2) AS revenue
              FROM taxi.trips GROUP BY month
    - count_bad_months:
        call: googleapis.bigquery.v2.jobs.query
        args:
          projectId: ${project}
          body:
            useLegacySql: false
            location: europe-west1
            query: SELECT COUNT(*) FROM taxi_curated.monthly_revenue WHERE revenue <= 0
        result: check
    - decide:
        switch:
          - condition: ${int(check.rows[0].f[0].v) > 0}
            raise: "Found months with no revenue"
    - done:
        return: "monthly_revenue rebuilt and checked"
```

- `googleapis.bigquery.v2.jobs.query` is a **connector**: it calls the BigQuery API and returns the result. It suits short queries. For long ones, use `googleapis.bigquery.v2.jobs.insert`, which waits for the job to finish.
- Values come back in the API's format: rows in `rows`, each with cells in `f`, each value in `v`, as a string.
- A `raise` fails the execution, so you can alert on it.

## Step 5: Deploy and run the workflow

```bash
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$SCHED_SA --role=roles/logging.logWriter

gcloud workflows deploy daily-checks \
  --location=europe-west1 \
  --source=daily-checks.yaml \
  --service-account=$SCHED_SA

gcloud workflows run daily-checks --location=europe-west1
```

The command waits, then prints the execution with `state: SUCCEEDED` and the result. Change the check to `WHERE revenue > 0`, deploy again, and run it: the state is now `FAILED`, with your message. Change it back.

## Step 6: Start it every day

Cloud Scheduler calls the Workflows API on a schedule:

```bash
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$SCHED_SA --role=roles/workflows.invoker

gcloud scheduler jobs create http daily-checks \
  --location=europe-west1 \
  --schedule="0 6 * * *" \
  --time-zone="Europe/Brussels" \
  --uri="https://workflowexecutions.googleapis.com/v1/projects/$DEV_PROJECT/locations/europe-west1/workflows/daily-checks/executions" \
  --http-method=POST \
  --message-body='{}' \
  --oauth-service-account-email=$SCHED_SA

gcloud scheduler jobs run daily-checks --location=europe-west1
gcloud workflows executions list daily-checks --location=europe-west1 --limit=3
```

## Step 7: Clean up

```bash
gcloud scheduler jobs delete daily-checks --location=europe-west1 --quiet
gcloud workflows delete daily-checks --location=europe-west1 --quiet
bq rm --transfer_config CONFIG_NAME
```

In Dataform, open the workflow configuration `daily` and delete it, or keep it if you want the pipeline to run every day. Keep the `sql-scheduler` service account for later tutorials, or delete it.

## What you learned

- A scheduled query runs one SQL script on a schedule; it is the simplest option.
- Dataform release and workflow configurations compile and run a whole pipeline on a schedule.
- Workflows chains API calls with conditions, and Cloud Scheduler starts it.
- Each schedule runs as a service account with only the roles it needs.

## Exercise

Add a step to the workflow, before the rebuild, that starts the Dataform workflow configuration `daily` through the Dataform API, using an `http.post` step with `auth: {type: OAuth2}`. Grant the service account the roles it needs, and find them in the Dataform documentation.

## Next steps

- Next tutorial: [Orchestrate with Airflow](orchestrate-with-airflow.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Scheduling queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries)
- [Schedule Dataform executions with workflow configurations](https://docs.cloud.google.com/dataform/docs/workflow-configurations)
- [Workflows overview](https://docs.cloud.google.com/workflows/docs/overview)
- [BigQuery API connector](https://docs.cloud.google.com/workflows/docs/reference/googleapis/bigquery/Overview)
- [Schedule a workflow using Cloud Scheduler](https://docs.cloud.google.com/workflows/docs/schedule-workflow)
