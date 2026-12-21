---
description: Create a small Managed Service for Apache Airflow environment (formerly Cloud Composer), write a DAG that loads a month of data, runs the Dataform pipeline, and checks the result, run a backfill, and delete the environment.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, automation]
last_reviewed:
---

# Orchestrate with Airflow

When you have many pipelines that depend on each other, across several systems, you need an orchestrator. **Apache Airflow** is the most widely used one. Google Cloud runs it for you as **Managed Service for Apache Airflow**, which was called **Cloud Composer** until recently. The commands still say `composer`. In this tutorial you write a DAG that ties together what you built in this stage.

> **Status: draft.** Based on the Google Cloud and Apache Airflow documentation, checked in December 2026. The steps have not yet been run end to end.

> **Warning: this tutorial costs money every hour.** An Airflow environment bills for its resources from the moment you create it until you delete it, even when no DAG runs. A small environment can cost more than $10 a day. Check the [pricing page](https://cloud.google.com/composer/pricing) before you start, do the tutorial in one sitting, and delete the environment in step 8.

## What you will have at the end

- A small Airflow 3 environment, `learn-airflow`, in `europe-west1`
- A DAG, `taxi_monthly`, with three tasks: load a month, run Dataform, check the result
- A backfill that runs the DAG for past months
- No environment left running

Allow about 90 minutes, including about 25 minutes of waiting while the environment is created.

## Prerequisites

- [Schedule queries and workflows](schedule-queries-and-workflows.md)
- [Make a Dataform table incremental](make-a-dataform-table-incremental.md), pushed to the default branch
- The clean Parquet files for January to March 2024 in `gs://$DEV_PROJECT-lake-clean/taxi/trips/`, and the `taxi.trips` table, from [Load files into BigQuery](load-files-into-bigquery.md)

## Step 1: Learn the words

| Word | Meaning |
|---|---|
| DAG | A pipeline: tasks and the order they run in, as a Python file |
| Task | One step, made from an **operator**, such as "run this BigQuery job" |
| DAG run | One run of the DAG, for one **logical date** (the period it processes) |
| Schedule | When to start runs, such as `@monthly` or a cron expression |
| Backfill | Runs for past logical dates, to process history |

## Step 2: Create a service account

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable composer.googleapis.com

gcloud iam service-accounts create airflow-runner --display-name="Runs Airflow"
export AF_SA=airflow-runner@$DEV_PROJECT.iam.gserviceaccount.com
export DF_RUNNER=dataform-runner@$DEV_PROJECT.iam.gserviceaccount.com

for role in roles/composer.worker roles/bigquery.jobUser roles/dataform.editor; do
  gcloud projects add-iam-policy-binding $DEV_PROJECT \
    --member=serviceAccount:$AF_SA --role=$role
done
bq add-iam-policy-binding --member=serviceAccount:$AF_SA \
  --role=roles/bigquery.dataEditor $DEV_PROJECT:taxi
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-clean \
  --member=serviceAccount:$AF_SA --role=roles/storage.objectViewer

# Airflow starts Dataform runs that act as dataform-runner
gcloud iam service-accounts add-iam-policy-binding $DF_RUNNER \
  --member=serviceAccount:$AF_SA --role=roles/iam.serviceAccountUser
```

## Step 3: Create the environment

```bash
gcloud composer environments create learn-airflow \
  --location=europe-west1 \
  --image-version=composer-3-airflow-3.3.1-build.9 \
  --environment-size=small \
  --service-account=$AF_SA
```

This takes about 25 minutes. If the image version is no longer offered, list the current ones and pick the newest Airflow 3 version:

```bash
gcloud composer environments list-upgrades learn-airflow --location=europe-west1 2>/dev/null || \
  echo "See the version list: https://docs.cloud.google.com/composer/docs/composer-versions"
```

When it is ready, find the Airflow web UI and the DAGs folder:

```bash
gcloud composer environments describe learn-airflow --location=europe-west1 \
  --format="value(config.airflowUri, config.dagGcsPrefix)"
```

The DAGs folder is a Cloud Storage path. Airflow reads every Python file you put there.

## Step 4: Write the DAG

Save this as `taxi_monthly.py`. Replace `PROJECT_ID` with your dev project ID:

```python
from datetime import datetime

from airflow import DAG
from airflow.providers.google.cloud.operators.bigquery import BigQueryInsertJobOperator
from airflow.providers.google.cloud.operators.dataform import (
    DataformCreateCompilationResultOperator,
    DataformCreateWorkflowInvocationOperator,
)

PROJECT = "PROJECT_ID"
REGION = "europe-west1"
REPO = "learn-dataform"

with DAG(
    dag_id="taxi_monthly",
    start_date=datetime(2024, 1, 1),
    schedule="@monthly",
    catchup=False,
    max_active_runs=1,
    default_args={"retries": 1},
    tags=["learn"],
) as dag:

    # 1. Load the month's file into its partition. Running it twice gives the same result.
    load_month = BigQueryInsertJobOperator(
        task_id="load_month",
        location=REGION,
        configuration={
            "load": {
                "sourceUris": [
                    f"gs://{PROJECT}-lake-clean/taxi/trips/"
                    "year={{ logical_date.strftime('%Y') }}/month={{ logical_date.strftime('%m') }}/*.parquet"
                ],
                "sourceFormat": "PARQUET",
                "destinationTable": {
                    "projectId": PROJECT,
                    "datasetId": "taxi",
                    "tableId": "trips${{ logical_date.strftime('%Y%m') }}",
                },
                "writeDisposition": "WRITE_TRUNCATE",
                "schemaUpdateOptions": ["ALLOW_FIELD_ADDITION"],
            }
        },
    )

    # 2. Compile the Dataform code from the main branch
    compile_dataform = DataformCreateCompilationResultOperator(
        task_id="compile_dataform",
        project_id=PROJECT,
        region=REGION,
        repository_id=REPO,
        compilation_result={"git_commitish": "main"},
    )

    # 3. Run the compiled pipeline, including its assertions
    run_dataform = DataformCreateWorkflowInvocationOperator(
        task_id="run_dataform",
        project_id=PROJECT,
        region=REGION,
        repository_id=REPO,
        workflow_invocation={
            "compilation_result": "{{ task_instance.xcom_pull('compile_dataform')['name'] }}",
            "invocation_config": {
                "service_account": f"dataform-runner@{PROJECT}.iam.gserviceaccount.com"
            },
        },
    )

    # 4. Fail the run if the month has no trips
    check_month = BigQueryInsertJobOperator(
        task_id="check_month",
        location=REGION,
        configuration={
            "query": {
                "useLegacySql": False,
                "query": """
                    SELECT IF(COUNT(*) > 0, 'ok',
                              ERROR('No trips for {{ logical_date.strftime('%Y-%m') }}'))
                    FROM taxi.trips
                    WHERE DATETIME_TRUNC(pickup_at, MONTH)
                          = DATETIME '{{ logical_date.strftime('%Y-%m-01') }}'
                """,
            }
        },
    )

    load_month >> compile_dataform >> run_dataform >> check_month
```

Things to notice:

- `{{ logical_date }}` is a **template**: Airflow fills in the run's logical date. The same DAG processes January in one run and February in the next.
- The `$YYYYMM` partition decorator with `WRITE_TRUNCATE` replaces only that month, so a rerun doesn't duplicate data.
- `catchup=False` stops Airflow from starting runs for every month since `start_date` when you upload the DAG. You run history on purpose, with a backfill, in step 6.
- `>>` sets the order.
- The `sourceUris` path follows the layout from [Organize a data lake bucket](organize-a-data-lake-bucket.md). If yours differs, change it to match.

## Step 5: Upload and run the DAG

```bash
gcloud composer environments storage dags import \
  --environment=learn-airflow --location=europe-west1 \
  --source=taxi_monthly.py
```

After a minute or two, open the Airflow UI (the `airflowUri` from step 3) and find `taxi_monthly`. If it doesn't appear, check **Import errors** at the top of the DAG list.

Trigger a run by hand: click the DAG, then **Trigger**, and choose a logical date in a month you have a file for, such as 2024-03-01. Watch the tasks turn green one after another. Click a task and open **Logs** to see what it did. If a task fails, read the log, fix the cause, and click **Clear** on the task to run it again.

## Step 6: Backfill past months

In the Airflow UI, open `taxi_monthly`, click **Trigger**, and choose **Backfill**. Set the range from 2024-01-01 to 2024-03-01, and start it. Airflow creates one DAG run per month and, with `max_active_runs=1`, runs them one at a time.

You can also start a backfill from the Airflow command line, which Airflow 3 provides as `airflow backfill create --dag-id taxi_monthly --from-date 2024-01-01 --to-date 2024-03-01`. Whether `gcloud composer environments run` accepts this command depends on the environment version; the UI always works.

Then check that each month has rows, and only once:

```sql
SELECT DATETIME_TRUNC(pickup_at, MONTH) AS month, COUNT(*) AS trips
FROM taxi.trips GROUP BY month ORDER BY month;
```

Run the backfill again. The counts don't change: every task is safe to rerun.

## Step 7: Know when Airflow is worth it

Airflow adds a running environment, Python code, and its own upgrades. Use it when you have many pipelines with dependencies between them, across systems, and need backfills and a shared view of runs. For one Dataform pipeline on a schedule, the [previous tutorial](schedule-queries-and-workflows.md)'s workflow configuration is cheaper and simpler.

## Step 8: Delete the environment

**Do not skip this step.**

```bash
gcloud composer environments delete learn-airflow --location=europe-west1 --quiet
```

Deleting takes several minutes. The environment's Cloud Storage bucket, with your DAGs and logs, is **not** deleted. Find it and delete it too:

```bash
gcloud storage buckets list --format="value(name)" | grep -i europe-west1
gcloud storage rm --recursive gs://BUCKET_NAME
```

Replace `BUCKET_NAME` with the bucket whose name contains `learn-airflow`. Keep `taxi_monthly.py` on your machine. Check **Billing > Reports** the next day to confirm that the charges stopped.

## What you learned

- Airflow runs DAGs of tasks on a schedule, one run per logical date.
- Templates such as `{{ logical_date }}` let one DAG process any period.
- Tasks that replace a whole partition are safe to retry and to backfill.
- Managed Service for Apache Airflow (formerly Cloud Composer) runs Airflow for you, and bills while the environment exists.

## Exercise

Before you delete the environment, add a task that runs only on the first run of each quarter, using a `BranchPythonOperator` or `@task.branch`, and rebuilds a quarterly summary table. Backfill a quarter and check which runs executed it.

## Next steps

- Next stage: [Stage 7: Serving data and machine learning](README.md#stage-7-serving-data-and-machine-learning). Stage 6 has no tutorials yet.
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Managed Service for Apache Airflow overview](https://docs.cloud.google.com/composer/docs/composer-3/composer-overview)
- [Create environments](https://docs.cloud.google.com/composer/docs/composer-3/create-environments)
- [Add and update DAGs](https://docs.cloud.google.com/composer/docs/composer-3/manage-dags)
- [Google Cloud BigQuery operators](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/operators/cloud/bigquery.html)
- [Google Cloud Dataform operators](https://airflow.apache.org/docs/apache-airflow-providers-google/stable/operators/cloud/dataform.html)
- [Airflow backfill](https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/backfill.html)
