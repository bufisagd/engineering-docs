---
description: Write an Apache Beam pipeline in Python that reads a CSV file from Cloud Storage, cleans it, and writes a BigQuery table, run it locally, then run it on Dataflow with private workers.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics]
last_reviewed:
---

# Run a batch Dataflow pipeline

**Apache Beam** is a way to write data pipelines that run the same for batch and streaming. **Dataflow** runs Beam pipelines on Google Cloud, adding and removing workers as needed. In this tutorial you write a small batch pipeline, run it on your computer, then on Dataflow.

> **Status: draft.** Based on the Google Cloud documentation and the Apache Beam documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Beam pipeline, `zones.py`, that loads the taxi zone lookup CSV into `taxi.zones_beam`
- A local run with the Direct runner
- The same pipeline run on Dataflow, with workers in `learn-subnet` and no public IPs

Allow about 40 minutes.

## Prerequisites

- [Run a Spark job without a cluster](run-a-spark-job-serverless.md)
- Python 3.11 or later

A Dataflow job this small runs for a few minutes on one or two workers and costs well under 1 US dollar.

## Step 1: Learn the Beam ideas

- A **pipeline** is a graph of steps.
- A **PCollection** is a data set flowing through it, which may be bounded (batch) or unbounded (streaming).
- A **transform** is a step, such as reading, mapping, grouping, or writing.
- A **runner** executes the pipeline: the Direct runner on your computer, or Dataflow in the cloud.

## Step 2: Set up Beam

```bash
python3 -m venv ~/beam-venv
~/beam-venv/bin/pip install 'apache-beam[gcp]'
~/beam-venv/bin/python -c "import apache_beam; print(apache_beam.__version__)"
```

## Step 3: Write the pipeline

```bash
mkdir -p ~/beam-job && cd ~/beam-job
cat > zones.py <<'PY'
import csv

import apache_beam as beam
from apache_beam.options.pipeline_options import PipelineOptions


class ZoneOptions(PipelineOptions):
    @classmethod
    def _add_argparse_args(cls, parser):
        parser.add_argument("--input", required=True)
        parser.add_argument("--table", required=True)


def parse(line):
    location_id, borough, zone, service_zone = next(csv.reader([line]))
    return {
        "location_id": int(location_id),
        "borough": borough.strip() or None,
        "zone": zone.strip() or None,
        "service_zone": service_zone.strip() or None,
    }


def run():
    options = PipelineOptions()
    args = options.view_as(ZoneOptions)
    with beam.Pipeline(options=options) as p:
        (
            p
            | "Read" >> beam.io.ReadFromText(args.input, skip_header_lines=1)
            | "Parse" >> beam.Map(parse)
            | "Drop unknown" >> beam.Filter(lambda r: r["borough"] not in (None, "Unknown"))
            | "Write" >> beam.io.WriteToBigQuery(
                args.table,
                schema="location_id:INTEGER,borough:STRING,zone:STRING,service_zone:STRING",
                write_disposition=beam.io.BigQueryDisposition.WRITE_TRUNCATE,
                create_disposition=beam.io.BigQueryDisposition.CREATE_IF_NEEDED,
            )
        )


if __name__ == "__main__":
    run()
PY
```

`WRITE_TRUNCATE` replaces the table on every run, so reruns are safe.

## Step 4: Run it locally

The BigQuery write needs a bucket for temporary files:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud storage buckets create gs://$DEV_PROJECT-dataflow-temp \
  --location=europe-west1 --uniform-bucket-level-access --public-access-prevention

~/beam-venv/bin/python zones.py \
  --runner=DirectRunner \
  --project=$DEV_PROJECT \
  --temp_location=gs://$DEV_PROJECT-dataflow-temp/tmp \
  --input=gs://$DEV_PROJECT-lake-raw/taxi/zones/taxi_zone_lookup.csv \
  --table=$DEV_PROJECT:taxi.zones_beam
```

```sql
SELECT borough, COUNT(*) AS zones FROM taxi.zones_beam GROUP BY borough ORDER BY zones DESC;
```

Running locally is fast for small inputs and lets you debug before you pay for workers.

## Step 5: Prepare Dataflow

```bash
gcloud services enable dataflow.googleapis.com

gcloud iam service-accounts create dataflow-worker --display-name="Dataflow workers"
export DF_SA=dataflow-worker@$DEV_PROJECT.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$DF_SA --role=roles/dataflow.worker
gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$DF_SA --role=roles/bigquery.jobUser
bq add-iam-policy-binding --member=serviceAccount:$DF_SA --role=roles/bigquery.dataEditor $DEV_PROJECT:taxi
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-lake-raw \
  --member=serviceAccount:$DF_SA --role=roles/storage.objectViewer
gcloud storage buckets add-iam-policy-binding gs://$DEV_PROJECT-dataflow-temp \
  --member=serviceAccount:$DF_SA --role=roles/storage.objectAdmin
```

Workers communicate on TCP ports inside the subnet, which `learn-allow-internal` allows.

## Step 6: Run it on Dataflow

```bash
~/beam-venv/bin/python zones.py \
  --runner=DataflowRunner \
  --project=$DEV_PROJECT \
  --region=europe-west1 \
  --temp_location=gs://$DEV_PROJECT-dataflow-temp/tmp \
  --subnetwork=regions/europe-west1/subnetworks/learn-subnet \
  --no_use_public_ips \
  --service_account_email=$DF_SA \
  --max_num_workers=2 \
  --input=gs://$DEV_PROJECT-lake-raw/taxi/zones/taxi_zone_lookup.csv \
  --table=$DEV_PROJECT:taxi.zones_beam
```

- `--no_use_public_ips` keeps workers private; they reach Google APIs through Private Google Access.
- `--max_num_workers` caps autoscaling, and so the cost.

Open **Dataflow > Jobs** in the console. You see the pipeline graph, with each step's elements and time, and the workers starting and stopping. The job takes a few minutes, most of it starting workers.

## What you learned

- A Beam pipeline is a graph of transforms over PCollections, run by a runner.
- Test with the Direct runner; run at scale on Dataflow.
- Dataflow workers need a service account, a temp bucket, and a subnet with internal traffic allowed.

## Exercise

Add a step that counts zones per borough with `beam.combiners.Count.PerKey()` and writes the counts to a second table, `taxi.zone_counts_beam`. Run it locally, then on Dataflow, and compare the job graph.

## Next steps

- Next stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration). Stage 4 of the learning path, streaming and change data capture, has no tutorials yet.
- All tutorials for this stage: [Stage 3: Batch ingestion](README.md#stage-3-batch-ingestion)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-3-batch-ingestion), stage 3

## Sources

- [Dataflow overview](https://docs.cloud.google.com/dataflow/docs/overview)
- [Create a Dataflow pipeline using Python](https://docs.cloud.google.com/dataflow/docs/quickstarts/create-pipeline-python)
- [Dataflow pipeline options](https://docs.cloud.google.com/dataflow/docs/reference/pipeline-options)
- [Apache Beam programming guide](https://beam.apache.org/documentation/programming-guide/)
