---
description: Deploy a Cloud Run function, triggered by Cloud Storage through Eventarc, that loads each new Parquet file into the matching partition of a BigQuery table, safely for reruns.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, automation]
last_reviewed:
---

# Load files when they arrive

A schedule loads files every few hours, even when none arrived, and makes fresh files wait. An **event-driven** load starts when a file lands in the bucket. In this tutorial you deploy a small function that does that, and keeps loads idempotent.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A service account, `lake-loader`, with only the rights to read the clean bucket and write `taxi.trips`
- A function, `load-trips`, that runs for every new object in the clean bucket
- A new month loaded within a minute of its upload, and a re-upload that doesn't create duplicates

Allow about 40 minutes.

## Prerequisites

- [Schedule a data transfer](schedule-a-data-transfer.md)

The function runs for a few seconds per file and stays inside the free tier. The load jobs are free.

## Step 1: Turn on the APIs and create the service account

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud services enable cloudfunctions.googleapis.com run.googleapis.com eventarc.googleapis.com \
  cloudbuild.googleapis.com artifactregistry.googleapis.com pubsub.googleapis.com

gcloud iam service-accounts create lake-loader --display-name="Loads lake files into BigQuery"
export LOADER=lake-loader@$DEV_PROJECT.iam.gserviceaccount.com
```

## Step 2: Grant the rights it needs

```bash
# Read the clean files
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-clean \
  --member=serviceAccount:$LOADER --role=roles/storage.objectViewer

# Write to the taxi dataset, and run load jobs
bq add-iam-policy-binding --member=serviceAccount:$LOADER \
  --role=roles/bigquery.dataEditor $DEV_PROJECT:taxi
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$LOADER --role=roles/bigquery.jobUser

# Receive events, and be invoked by the trigger
for role in roles/eventarc.eventReceiver roles/run.invoker; do
  gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$LOADER --role=$role
done

# Let Cloud Storage publish events
GCS_AGENT=$(gcloud storage service-agent --project=$DEV_PROJECT)
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$GCS_AGENT --role=roles/pubsub.publisher
```

The last grant lets the Cloud Storage service agent send events to Eventarc, which starts the function.

## Step 3: Write the function

```bash
mkdir -p ~/load-trips && cd ~/load-trips

cat > requirements.txt <<'TXT'
functions-framework==3.*
google-cloud-bigquery==3.*
TXT

cat > main.py <<'PY'
import os
import re

import functions_framework
from google.cloud import bigquery

TABLE = os.environ["TABLE"]  # project.dataset.table
PATTERN = re.compile(r"^taxi/trips/year=(\d{4})/month=(\d{2})/[^/]+\.parquet$")
client = bigquery.Client()


@functions_framework.cloud_event
def load_file(cloud_event):
    bucket = cloud_event.data["bucket"]
    name = cloud_event.data["name"]
    match = PATTERN.match(name)
    if not match:
        print(f"Skipping {name}: not a trips file")
        return

    year, month = match.groups()
    uri = f"gs://{bucket}/taxi/trips/year={year}/month={month}/*.parquet"
    target = f"{TABLE}${year}{month}"
    job_config = bigquery.LoadJobConfig(
        source_format=bigquery.SourceFormat.PARQUET,
        write_disposition=bigquery.WriteDisposition.WRITE_TRUNCATE,
        schema_update_options=[bigquery.SchemaUpdateOption.ALLOW_FIELD_ADDITION],
    )
    job = client.load_table_from_uri(uri, target, job_config=job_config)
    job.result()
    print(f"Loaded {job.output_rows} rows from {uri} into {target}")
PY
```

The function reloads the **whole month folder** into that month's partition, replacing it. So uploading a file twice, or adding a second file for the same month, always gives the right result.

## Step 4: Deploy it

```bash
gcloud functions deploy load-trips \
  --gen2 \
  --runtime=python313 \
  --region=europe-west1 \
  --source=. \
  --entry-point=load_file \
  --trigger-bucket=$DEV_PROJECT-lake-clean \
  --service-account=$LOADER \
  --trigger-service-account=$LOADER \
  --set-env-vars=TABLE=$DEV_PROJECT.taxi.trips
```

The function and the bucket must be in the same region. The first deploy takes a few minutes, while Cloud Build builds the container.

## Step 5: Upload a new month

Convert May the same way as April in [Handle schema changes](handle-schema-changes.md), changing `04` to `05` in the file names and dates, then upload it:

```bash
gcloud storage cp ~/lake-data/trips_2024-05.parquet \
  gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=05/
sleep 60
gcloud functions logs read load-trips --region=europe-west1 --limit=10
```

The log says how many rows were loaded. Check:

```sql
SELECT DATETIME_TRUNC(pickup_at, MONTH) AS month, COUNT(*) FROM taxi.trips GROUP BY month ORDER BY month;
```

## Step 6: Upload it again

```bash
gcloud storage cp ~/lake-data/trips_2024-05.parquet \
  gs://$DEV_PROJECT-lake-clean/taxi/trips/year=2024/month=05/
```

After a minute, run the count again. May has the same number of rows: the partition was replaced, not appended to.

## What you learned

- Eventarc starts a function when an object is created in a bucket.
- Reloading a whole partition makes event-driven loads idempotent, even when events repeat.
- Give the function its own service account with only the rights it needs.

## Exercise

Upload a file to a path the function doesn't expect, such as `taxi/trips/test.parquet`, and find the "Skipping" line in the logs. Then add a check that sends files with an unexpected schema to a `quarantine/` folder instead of loading them.

## Next steps

- Next tutorial: [Run a Spark job without a cluster](run-a-spark-job-serverless.md)
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [Trigger functions from Cloud Storage](https://docs.cloud.google.com/run/docs/triggering/storage-triggers)
- [gcloud functions deploy](https://docs.cloud.google.com/sdk/gcloud/reference/functions/deploy)
- [Load data with the BigQuery client library](https://docs.cloud.google.com/bigquery/docs/loading-data-cloud-storage-parquet#loading_parquet_data_into_a_new_table)
