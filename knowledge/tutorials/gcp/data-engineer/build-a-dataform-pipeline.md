---
description: Create a Dataform repository with a custom service account, declare BigQuery sources, write SQLX tables with dependencies and assertions, run the pipeline, and see a failing test stop it.
owner: Claude
status: draft
level: intermediate
topics: [gcp, analytics, automation]
last_reviewed:
---

# Build a Dataform pipeline

**Dataform** turns SQL transformations into a project: each table is a file, dependencies are written in the code, tests run after each table, and everything is kept in Git. In this tutorial you rebuild the last tutorial's tables as a Dataform pipeline.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A service account, `dataform-runner`, that runs the pipeline
- A Dataform repository, `learn-dataform`, in `europe-west1`, with a development workspace
- Two SQLX tables, `trips_clean` and `daily_zone_revenue`, with assertions
- A run that succeeded, and a run stopped by a failing assertion

Allow about 45 minutes.

## Prerequisites

- [Transform with SQL in BigQuery](transform-with-sql-in-bigquery.md)

Dataform itself is free. You pay for the BigQuery queries it runs.

## Step 1: Create the service account and datasets

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable dataform.googleapis.com

bq --location=europe-west1 mk --dataset $DEV_PROJECT:taxi_assertions

gcloud iam service-accounts create dataform-runner --display-name="Runs Dataform workflows"
export DF_RUNNER=dataform-runner@$DEV_PROJECT.iam.gserviceaccount.com

gcloud projects add-iam-policy-binding $DEV_PROJECT --member=serviceAccount:$DF_RUNNER --role=roles/bigquery.jobUser
bq add-iam-policy-binding --member=serviceAccount:$DF_RUNNER --role=roles/bigquery.dataViewer $DEV_PROJECT:taxi
for ds in taxi_curated taxi_assertions; do
  bq add-iam-policy-binding --member=serviceAccount:$DF_RUNNER --role=roles/bigquery.dataEditor $DEV_PROJECT:$ds
done
```

The Dataform **service agent** acts as `dataform-runner`. It needs two roles on it:

```bash
PROJECT_NUMBER=$(gcloud projects describe $DEV_PROJECT --format="value(projectNumber)")
DF_AGENT=service-$PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com

for role in roles/iam.serviceAccountTokenCreator roles/iam.serviceAccountUser; do
  gcloud iam service-accounts add-iam-policy-binding $DF_RUNNER \
    --member=serviceAccount:$DF_AGENT --role=$role
done
```

If the service agent doesn't exist yet, create the repository in step 2 first, then come back to this command.

## Step 2: Create the repository and workspace

In the console, open **BigQuery > Dataform**, and:

1. Click **Create repository**. Name it `learn-dataform`, choose region `europe-west1`, and choose `dataform-runner` as the service account.
2. Open the repository, click **Create development workspace**, and name it `dev`.
3. Open the workspace and click **Initialize workspace**.

A repository is a Git repository. A **workspace** is your own branch to edit in. You can connect the repository to GitHub or GitLab later, in its settings.

## Step 3: Set the defaults

Open `workflow_settings.yaml` and replace its contents. Use your project ID, and the latest stable Dataform core version from the Dataform releases page:

```yaml
defaultProject: jdoe-learn-dev-4821
defaultLocation: europe-west1
defaultDataset: taxi_curated
defaultAssertionDataset: taxi_assertions
dataformCoreVersion: 3.2.1
```

## Step 4: Declare the sources

Delete the example files in `definitions/`. Create `definitions/sources.js`:

```js
declare({ schema: "taxi", name: "trips" });
declare({ schema: "taxi", name: "zones_beam" });
```

A **declaration** tells Dataform about a table it doesn't build, so other files can refer to it.

## Step 5: Write the tables

Create `definitions/trips_clean.sqlx`:

```sql
config {
  type: "table",
  description: "Deduplicated trips with a key and pickup zone names",
  bigquery: {
    partitionBy: "DATETIME_TRUNC(pickup_at, MONTH)",
    clusterBy: ["pickup_zone_id"]
  },
  assertions: {
    uniqueKey: ["trip_key"],
    nonNull: ["trip_key", "pickup_at", "total_amount"]
  }
}

WITH keyed AS (
  SELECT
    FARM_FINGERPRINT(CONCAT(
      CAST(t.vendor_id AS STRING), '|', CAST(t.pickup_at AS STRING), '|',
      CAST(t.dropoff_at AS STRING), '|', CAST(t.pickup_zone_id AS STRING), '|',
      CAST(t.dropoff_zone_id AS STRING), '|', CAST(t.total_amount AS STRING))) AS trip_key,
    t.vendor_id, t.pickup_at, t.dropoff_at, t.passenger_count, t.trip_distance,
    t.pickup_zone_id, t.dropoff_zone_id, t.payment_type,
    t.fare_amount, t.tip_amount, t.total_amount,
    z.borough AS pickup_borough,
    z.zone    AS pickup_zone
  FROM ${ref("trips")} AS t
  LEFT JOIN ${ref("zones_beam")} AS z ON z.location_id = t.pickup_zone_id
  WHERE t.trip_distance > 0
    AND t.total_amount >= 0
    AND t.dropoff_at > t.pickup_at
)
SELECT * FROM keyed
WHERE TRUE
QUALIFY ROW_NUMBER() OVER (PARTITION BY trip_key ORDER BY pickup_at) = 1
```

Create `definitions/daily_zone_revenue.sqlx`:

```sql
config {
  type: "table",
  description: "Trips and revenue per day and pickup zone",
  dependOnDependencyAssertions: true,
  bigquery: { partitionBy: "trip_date" },
  assertions: { rowConditions: ["trips > 0", "revenue >= 0"] }
}

SELECT
  DATE(pickup_at) AS trip_date,
  pickup_zone_id,
  ANY_VALUE(pickup_zone) AS pickup_zone,
  COUNT(*) AS trips,
  SUM(total_amount) AS revenue,
  ROUND(AVG(trip_distance), 2) AS avg_distance
FROM ${ref("trips_clean")}
GROUP BY trip_date, pickup_zone_id
```

- `${ref("...")}` refers to another table, and creates the dependency.
- `assertions` become queries that must return no rows. `uniqueKey` and `nonNull` are built in.
- `dependOnDependencyAssertions: true` means this table waits for the assertions of the tables it reads, and doesn't run if one fails.

## Step 6: Compile and run

Open **Compiled graph**: you see the two sources, the two tables, and the assertions, connected in order. Fix any compile errors shown in the editor.

Click **Start execution > All actions**, and run. Open **Executions** to follow it: each table, then its assertions. When it finishes, check:

```sql
SELECT COUNT(*) FROM taxi_curated.daily_zone_revenue;
```

## Step 7: Break a test

Add `"pickup_zone"` to the `nonNull` list in `trips_clean.sqlx`. Some zone IDs have no name in `zones_beam`, because the Beam pipeline dropped the "Unknown" zones. Run all actions again.

The `trips_clean` assertion fails, and `daily_zone_revenue` is **not** run. A broken test stops the pipeline, instead of publishing bad data. Remove `"pickup_zone"` again.

## Step 8: Commit

Click **Commit changes**, write a message, and commit. Then **Push to default branch**. The repository now holds the pipeline's code, and its history.

## What you learned

- Dataform keeps SQL tables as files, with dependencies from `ref()`.
- Assertions test each table after it is built; with `dependOnDependencyAssertions`, a failure stops what depends on it.
- A custom service account runs the workflows, and the Dataform service agent needs rights to act as it.

## Exercise

Add a table `monthly_borough_revenue.sqlx` that reads `daily_zone_revenue` and `zones_beam`, with an assertion that no borough is null. Check the compiled graph before you run it.

## Next steps

- Next tutorial: [Make a Dataform table incremental](make-a-dataform-table-incremental.md)
- All tutorials for this stage: [Stage 5: Transformation and orchestration](README.md#stage-5-transformation-and-orchestration)
- Learning path: [Google Cloud for data engineers](../../../../learning-paths/gcp-data-engineer.md#stage-5-transformation-and-orchestration), stage 5

## Sources

- [Dataform overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Grant Dataform the required access](https://docs.cloud.google.com/dataform/docs/access-control)
- [Create tables](https://docs.cloud.google.com/dataform/docs/create-tables)
- [Test data quality with assertions](https://docs.cloud.google.com/dataform/docs/assertions)
- [Declare a data source](https://docs.cloud.google.com/dataform/docs/declare-source)
