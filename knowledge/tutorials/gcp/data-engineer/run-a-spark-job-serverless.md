---
description: Run a PySpark job on Google Cloud Serverless for Apache Spark that reads Parquet files from the data lake and writes a daily summary to BigQuery, without creating a cluster.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Run a Spark job without a cluster

Many teams already have Spark code, or need Spark libraries. **Serverless for Apache Spark** runs a Spark job without a cluster to create, size, or delete: you submit a **batch**, and pay while it runs. In this tutorial you run a small PySpark job over the lake.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A service account, `spark-runner`, for Spark batches
- A PySpark job that reads the clean trip files and writes `taxi.zone_daily_spark` in BigQuery
- The batch's logs and Spark UI

Allow about 35 minutes.

## Prerequisites

- [Load files when they arrive](load-files-when-they-arrive.md)
- `learn-subnet` with Private Google Access and the `learn-allow-internal` firewall rule, from the foundations [stage 3 tutorials](../foundations/README.md#stage-3-networking)

A small batch runs for a few minutes and costs well under 1 US dollar.

## Step 1: Know when to use Spark

| Use | When |
|---|---|
| BigQuery SQL | The data is in BigQuery or the lake, and SQL can express the work |
| **Spark** | You have Spark code, need Spark libraries (such as for machine learning or graph work), or process files in ways SQL can't |
| Dataflow (Apache Beam) | You want one pipeline for batch and streaming (the next tutorial) |

Serverless for Apache Spark needs no cluster. **Dataproc** clusters are still useful for long-running or highly customized Spark.

## Step 2: Prepare the network, bucket, and service account

Spark workers talk to each other inside the subnet, and reach Google APIs through Private Google Access. `learn-subnet` already allows both.

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable dataproc.googleapis.com

gcloud storage buckets create gs://$DEV_PROJECT-spark-staging \
  --location=europe-west1 --uniform-bucket-level-access --public-access-prevention

gcloud iam service-accounts create spark-runner --display-name="Runs Spark batches"
export SPARK_SA=spark-runner@$DEV_PROJECT.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$SPARK_SA --role=roles/dataproc.worker
gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$SPARK_SA --role=roles/bigquery.jobUser
bq add-iam-policy-binding --member=serviceAccount:$SPARK_SA --role=roles/bigquery.dataEditor $DEV_PROJECT:taxi
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-clean \
  --member=serviceAccount:$SPARK_SA --role=roles/storage.objectViewer
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-spark-staging \
  --member=serviceAccount:$SPARK_SA --role=roles/storage.objectAdmin
```

## Step 3: Write the job

```bash
mkdir -p ~/spark-job && cd ~/spark-job
cat > zone_daily.py <<'PY'
import sys

from pyspark.sql import SparkSession, functions as F

project, bucket = sys.argv[1], sys.argv[2]
spark = SparkSession.builder.appName("zone-daily").getOrCreate()

# Reads all months; year and month come from the folder names
trips = spark.read.parquet(f"gs://{bucket}/taxi/trips/")

daily = (
    trips.where(F.col("trip_distance") > 0)
    .groupBy(F.to_date("pickup_at").alias("trip_date"), "pickup_zone_id")
    .agg(
        F.count("*").alias("trips"),
        F.round(F.sum("total_amount"), 2).alias("revenue"),
        F.round(F.avg("trip_distance"), 2).alias("avg_distance"),
    )
)

(daily.write.format("bigquery")
    .option("table", f"{project}.taxi.zone_daily_spark")
    .option("writeMethod", "direct")
    .mode("overwrite")
    .save())

print(f"Wrote {daily.count()} rows")
PY
```

The Spark runtime includes the BigQuery connector. `writeMethod=direct` writes through the BigQuery Storage Write API, with no temporary files.

## Step 4: Submit the batch

```bash
gcloud dataproc batches submit pyspark zone_daily.py \
  --region=europe-west1 \
  --subnet=learn-subnet \
  --service-account=$SPARK_SA \
  --deps-bucket=gs://$DEV_PROJECT-spark-staging \
  -- $DEV_PROJECT $DEV_PROJECT-lake-clean
```

Everything after `--` is passed to the script. `gcloud` uploads the script, starts the batch, and streams the driver's output. Without `--version`, the batch uses the default runtime version; pin a version in production so upgrades don't surprise you.

## Step 5: Check the result and the logs

```sql
SELECT trip_date, SUM(trips) AS trips FROM taxi.zone_daily_spark
GROUP BY trip_date ORDER BY trip_date LIMIT 10;
```

```bash
gcloud dataproc batches list --region=europe-west1 --limit=3
```

In the console, open **Dataproc > Serverless > Batches**, choose the batch, and look at its output, its resource use, and the link to the **Spark UI**, which shows each stage of the job.

## What you learned

- Serverless for Apache Spark runs Spark batches without a cluster.
- The batch needs a subnet with Private Google Access and internal traffic allowed, and its own service account.
- The built-in BigQuery connector reads and writes BigQuery tables directly.

## Exercise

Change the job to also write the result as Parquet to the curated bucket, partitioned by `trip_date`, with `.partitionBy("trip_date").parquet(...)`. Grant the service account what it needs, run it, and check the folder layout.

## Next steps

- Next tutorial: [Run a batch Dataflow pipeline](run-a-batch-dataflow-pipeline.md)
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [Serverless for Apache Spark overview](https://docs.cloud.google.com/dataproc-serverless/docs/overview)
- [Run a PySpark batch workload](https://docs.cloud.google.com/dataproc-serverless/docs/quickstarts/spark-batch)
- [Network configuration for Serverless for Apache Spark](https://docs.cloud.google.com/dataproc-serverless/docs/concepts/network)
- [Spark BigQuery connector](https://github.com/GoogleCloudDataproc/spark-bigquery-connector)
