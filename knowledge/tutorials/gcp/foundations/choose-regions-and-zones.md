---
description: List Google Cloud regions and zones, set defaults, and create regional and multi-region buckets to see how location affects a resource.
owner: Claude
status: draft
level: beginner
topics: [gcp, architecture]
last_reviewed:
---

# Choose regions and zones

Almost every resource in Google Cloud lives in a place. In this tutorial you see what places exist, set a default for your work, and create the same kind of resource in a region and in a multi-region to see the difference.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A default region and zone in your `learn-dev` configuration
- An understanding of zonal, regional, multi-region, and global resources
- A short list of what to check when you choose a region

Allow about 20 minutes.

## Prerequisites

- [Turn on APIs](turn-on-apis.md), so that the Compute Engine and Cloud Storage APIs are on

The buckets in this tutorial hold almost nothing and are deleted at the end. Their cost is close to zero.

## Step 1: Learn the words

| Location | Example | A failure here affects |
|---|---|---|
| Zone | `europe-west1-b` | One zone. A region has three or more. |
| Region | `europe-west1` (Belgium) | One region |
| Multi-region | `EU`, `US` | Several regions, used by Cloud Storage and BigQuery |
| Global | A VPC network, an IAM policy | Not tied to a place |

A resource's location decides which failures it survives. A VM in one zone stops if that zone fails. A regional database with high availability keeps working.

## Step 2: List regions and zones

```bash
gcloud compute regions list --format="table(name, description)"
gcloud compute zones list --filter="region:europe-west1" --format="table(name, status)"
```

Each region name is followed by zones with a letter, such as `-b` and `-c`.

## Step 3: Set your defaults

Choose the region nearest to you, or the one your company uses. This tutorial uses `europe-west1`.

```bash
gcloud config set compute/region europe-west1
gcloud config set compute/zone europe-west1-b
gcloud config list
```

Commands that need a region or zone now use these unless you name another. Commands for other products, such as Cloud SQL, still take a `--region` option.

## Step 4: Create a regional and a multi-region bucket

Bucket names are global across all of Google Cloud, so add your project ID:

```bash
export DEV_PROJECT=$(gcloud config get-value project)

gcloud storage buckets create gs://$DEV_PROJECT-regional --location=europe-west1
gcloud storage buckets create gs://$DEV_PROJECT-multi    --location=EU
```

Compare them:

```bash
gcloud storage buckets describe gs://$DEV_PROJECT-regional --format="value(location, location_type)"
gcloud storage buckets describe gs://$DEV_PROJECT-multi    --format="value(location, location_type)"
```

The first is `EUROPE-WEST1 region`. The second is `EU multi-region`: its data is copied across regions in Europe, so it survives the loss of a region, but it costs more per GB than the regional one.

A bucket's location **can't be changed** after it is created. To move data, you copy it to a new bucket.

## Step 5: Check what matters for your choice

Before you choose a region for real work, check these:

| Question | Where to check |
|---|---|
| Is it close to the users and the other systems? | Network latency from your office or other cloud |
| Does the law or a contract say where the data must be? | Your legal or compliance team |
| Is the service you need offered there? | [Products available by location](https://cloud.google.com/about/locations) |
| How much does it cost there? | Each product's pricing page. Prices differ by region. |
| How much carbon does it produce? | Regions marked **Low CO₂** in the console and the [carbon data](https://docs.cloud.google.com/sustainability/region-carbon) |

Look up two regions for the Cloud SQL and BigQuery services, and compare the price of the same machine in each.

## Step 6: Clean up

```bash
gcloud storage buckets delete gs://$DEV_PROJECT-regional gs://$DEV_PROJECT-multi
```

Keep the default region and zone in your configuration.

## What you learned

- Resources are zonal, regional, multi-region, or global, and the location decides which failures they survive.
- Defaults in your configuration save typing, but other products may still ask for a region.
- Some locations can't be changed later, so choose them on purpose.
- Distance, law, service availability, price, and carbon all affect the choice.

## Exercise

Find out whether BigQuery datasets can be created in `europe-west1`, in `EU`, or both. Then explain why a query can't join a table in `EU` with a table in `US`.

## Next steps

- Next tutorial: [Set a budget alert](set-a-budget-alert.md)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Geography and regions](https://docs.cloud.google.com/docs/geography-and-regions)
- [Regions and zones](https://docs.cloud.google.com/compute/docs/regions-zones)
- [Bucket locations](https://docs.cloud.google.com/storage/docs/locations)
- [Carbon-free energy for Google Cloud regions](https://docs.cloud.google.com/sustainability/region-carbon)
