---
description: Create raw, clean, and curated Cloud Storage buckets for a data lake, upload public taxi data with a Hive-style folder layout, and add lifecycle rules to the raw zone.
owner: Claude
status: draft
level: beginner
topics: [gcp, analytics, storage]
last_reviewed:
---

# Organize a data lake bucket

A **data lake** keeps data as files in object storage, from the raw files as they arrived to cleaned and curated versions. In this tutorial you set up the three zones, load real data into the raw zone, and make old raw data cheaper to keep.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- Three buckets: `$DEV_PROJECT-lake-raw`, `-lake-clean`, and `-lake-curated`, in `europe-west1`
- Three months of yellow taxi trips (about 160 MB of Parquet) and a zone lookup file in the raw zone, in a Hive-style layout
- A lifecycle rule on the raw zone

Allow about 30 minutes.

## Prerequisites

- The [foundations tutorials](../foundations/README.md#stage-7-infrastructure-as-code), or equal experience

About 200 MB of Standard storage costs less than 0.01 US dollars a month.

## Step 1: Learn the zones

| Zone | Also called | Holds | Who writes |
|---|---|---|---|
| **Raw** | Bronze, landing | Files exactly as they arrived. Never changed. | Ingestion jobs only |
| **Clean** | Silver | Typed, deduplicated, in an analytics format such as Parquet | Cleaning jobs |
| **Curated** | Gold | Tables ready for reports, often in BigQuery or Iceberg | Transformation jobs |

Keeping raw data unchanged means you can always rebuild the other zones if a job had a bug.

One bucket per zone lets you set different access, location, and lifecycle rules for each.

## Step 2: Create the buckets

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

for zone in raw clean curated; do
  gcloud storage buckets create gs://$DEV_PROJECT-lake-$zone \
    --location=europe-west1 \
    --uniform-bucket-level-access \
    --public-access-prevention \
    --default-storage-class=STANDARD
done
gcloud storage buckets list --format="value(name)" | grep lake
```

Put the lake in the same region as the BigQuery datasets that will read it, `europe-west1` here. Reading across regions costs money and some features require the same location.

## Step 3: Download the data

```bash
mkdir -p ~/lake-data && cd ~/lake-data
for m in 01 02 03; do
  curl -sSO https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-$m.parquet
done
curl -sSO https://d37ci6vzurychx.cloudfront.net/misc/taxi_zone_lookup.csv
ls -lh
```

Each month has about 3 million trips.

## Step 4: Upload with a Hive-style layout

Name folders `key=value`. BigQuery, Spark, and other engines read these as **partition** columns, and can skip folders a query doesn't need:

```bash
for m in 01 02 03; do
  gcloud storage cp yellow_tripdata_2024-$m.parquet \
    gs://$DEV_PROJECT-lake-raw/taxi/yellow/year=2024/month=$m/
done
gcloud storage cp taxi_zone_lookup.csv gs://$DEV_PROJECT-lake-raw/taxi/zones/

gcloud storage ls --recursive gs://$DEV_PROJECT-lake-raw/taxi/
```

Cloud Storage has no real folders: `taxi/yellow/year=2024/month=01/` is part of each object's name. Buckets with **hierarchical namespace** turned on add real folders, which make renames fast. Consider it for new lakes; it can only be chosen when a bucket is created.

## Step 5: Add lifecycle rules to the raw zone

Raw files are rarely read after the first weeks. Move them to cheaper classes, and delete them when your retention rule allows:

```bash
cat > raw-lifecycle.json <<'JSON'
{
  "rule": [
    {"action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
     "condition": {"age": 30, "matchesStorageClass": ["STANDARD"]}},
    {"action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
     "condition": {"age": 90, "matchesStorageClass": ["NEARLINE"]}},
    {"action": {"type": "Delete"},
     "condition": {"age": 730}}
  ]
}
JSON

gcloud storage buckets update gs://$DEV_PROJECT-lake-raw --lifecycle-file=raw-lifecycle.json
```

The two-year delete is an example. Your company's data retention policy decides the real number. Remember the minimum storage durations from the foundations tutorial [Store files in Cloud Storage](../foundations/store-files-in-cloud-storage.md).

## Step 6: Separate who may write

Give ingestion jobs write access to the raw bucket only, and analysts read access to curated only. For example:

```bash
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-curated \
  --member=group:jdoe-learn-viewers@googlegroups.com --role=roles/storage.objectViewer
```

Use the group from the foundations tutorial [Grant access to a group](../foundations/grant-access-to-a-group.md).

## What you learned

- A lake has raw, clean, and curated zones; raw data is never changed.
- Hive-style folder names (`year=2024/month=01`) become partitions that engines can skip.
- Lifecycle rules make old raw data cheaper, and delete it when retention ends.

## Exercise

Download April 2024 and upload it to the right folder. Then write one `gcloud storage ls` command that lists only the files for February and March.

## Next steps

- Next tutorial: [Convert CSV to Parquet](convert-csv-to-parquet.md)
- All tutorials for this stage: [Stage 1: Storage and the data lake](README.md#stage-1-storage-and-the-data-lake)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-1-storage-and-the-data-lake), stage 1

## Sources

- [Build a data lake on Google Cloud](https://docs.cloud.google.com/architecture/build-a-data-lake-on-gcp)
- [Storage classes](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Hierarchical namespace](https://docs.cloud.google.com/storage/docs/hns-overview)
- [NYC TLC trip record data](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
