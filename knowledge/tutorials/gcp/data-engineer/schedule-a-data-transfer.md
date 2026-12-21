---
description: Load files from Cloud Storage into BigQuery on a schedule with the BigQuery Data Transfer Service, and copy files between buckets or from other clouds with Storage Transfer Service.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, automation]
last_reviewed:
---

# Schedule a data transfer

You don't need to write code for every load. Google has two managed services that move data on a schedule: the **BigQuery Data Transfer Service** loads data into BigQuery from Cloud Storage, other clouds, and SaaS applications; **Storage Transfer Service** copies files into Cloud Storage. In this tutorial you use both.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A transfer configuration that loads clean trip files into `taxi.trips_dts` every day
- A manual run of it, and its run history
- A Storage Transfer Service job that copies the raw zone to a backup bucket

Allow about 25 minutes.

## Prerequisites

- [Handle schema changes](handle-schema-changes.md)

Transfers from Cloud Storage to BigQuery are free; the loads are free. Storage Transfer Service is free between Cloud Storage buckets; you pay for the copied storage.

## Step 1: Know what each service moves

| Service | From | To | Examples |
|---|---|---|---|
| BigQuery Data Transfer Service | Cloud Storage, Amazon S3, Azure, Google Ads, YouTube, Salesforce, other warehouses | BigQuery tables | Daily load of files; nightly copy of marketing data |
| Storage Transfer Service | Amazon S3, Azure, HTTP URL lists, other buckets, on-premises file systems | Cloud Storage | Move a data lake from another cloud; keep a bucket in sync |

## Step 2: Create a BigQuery transfer from Cloud Storage

Create the target table first, with the same schema as `taxi.trips`:

```sql
CREATE TABLE taxi.trips_dts LIKE taxi.trips;
```

Then the transfer:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable bigquerydatatransfer.googleapis.com

bq mk --transfer_config \
  --data_source=google_cloud_storage \
  --target_dataset=taxi \
  --display_name="Daily trips from the lake" \
  --schedule="every 24 hours" \
  --params="{
    \"data_path_template\": \"gs://$DEV_PROJECT-lake-clean/taxi/trips/*/*/*.parquet\",
    \"destination_table_name_template\": \"trips_dts\",
    \"file_format\": \"PARQUET\",
    \"write_disposition\": \"MIRROR\"
  }"
```

- `MIRROR` replaces the table's contents with the files on each run. `APPEND` adds only files that are new since the last run.
- The shortest interval is 15 minutes. Transfers can also be **event-driven**, started when files arrive.

## Step 3: Run it now and check

```bash
bq ls --transfer_config --transfer_location=europe-west1
```

Note the configuration's name, which looks like `projects/123/locations/europe-west1/transferConfigs/abc`. Start a run now instead of waiting a day:

```bash
bq mk --transfer_run --run_time="$(date -u +%Y-%m-%dT%H:%M:%SZ)" TRANSFER_CONFIG_NAME
bq ls --transfer_run TRANSFER_CONFIG_NAME
```

When the run's state is `SUCCEEDED`, count the rows:

```sql
SELECT COUNT(*) FROM taxi.trips_dts;
```

The console shows the same under **BigQuery > Data transfers**, with each run's log.

## Step 4: Copy a bucket with Storage Transfer Service

Copy the raw zone to a backup bucket in another region, as protection against a regional problem or a bad delete:

```bash
gcloud services enable storagetransfer.googleapis.com
gcloud storage buckets create gs://$DEV_PROJECT-lake-raw-backup \
  --location=europe-west4 --uniform-bucket-level-access --public-access-prevention

gcloud transfer jobs create \
  gs://$DEV_PROJECT-lake-raw gs://$DEV_PROJECT-lake-raw-backup \
  --description="Copy raw zone to backup" \
  --schedule-repeats-every=1d

gcloud transfer jobs list --format="table(name,description,status)"
```

The first run starts now. Watch it with `gcloud transfer operations list --job-names=JOB_NAME`. Later runs copy only new and changed files.

To copy from Amazon S3 instead, the source is `s3://BUCKET`, and you give credentials with `--source-creds-file` or, better, a federated identity. The command is otherwise the same.

## Step 5: Clean up

Delete the transfer configuration and the copy job, so they don't keep running:

```bash
bq rm --transfer_config TRANSFER_CONFIG_NAME
gcloud transfer jobs delete JOB_NAME
gcloud storage rm --recursive gs://$DEV_PROJECT-lake-raw-backup
```

## What you learned

- The Data Transfer Service loads into BigQuery on a schedule, from Cloud Storage, other clouds, and SaaS sources.
- Storage Transfer Service copies files into Cloud Storage, once or on a schedule.
- Neither needs code; both keep a run history to check.

## Exercise

Change the BigQuery transfer to `APPEND`, run it twice, and check whether rows were duplicated. Then read the documentation on how `APPEND` decides which files are new, and explain the result.

## Next steps

- Next tutorial: [Load files when they arrive](load-files-when-they-arrive.md)
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [What is BigQuery Data Transfer Service?](https://docs.cloud.google.com/bigquery/docs/dts-introduction)
- [Cloud Storage transfers](https://docs.cloud.google.com/bigquery/docs/cloud-storage-transfer)
- [Storage Transfer Service overview](https://docs.cloud.google.com/storage-transfer/docs/overview)
- [gcloud transfer jobs create](https://docs.cloud.google.com/sdk/gcloud/reference/transfer/jobs/create)
