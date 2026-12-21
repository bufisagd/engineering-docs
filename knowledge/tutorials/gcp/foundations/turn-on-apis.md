---
description: See which APIs are turned on in a Google Cloud project, turn one on and off, and read the error you get when an API is off.
owner: Claude
status: draft
level: beginner
topics: [gcp, configuration]
last_reviewed:
---

# Turn on APIs

In Google Cloud, every service is reached through an API, and each API must be turned on in a project before you can use it. In this tutorial you see which APIs are on, meet the error you get when one is off, and turn APIs on and off.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- The Compute Engine API turned on in your dev project, ready for the next tutorials
- The ability to recognize and fix an "API not enabled" error

Allow about 15 minutes.

## Prerequisites

- [Create projects](create-projects.md), with the `learn-dev` configuration active

Turning on an API is free. You pay only for what you use through it.

## Step 1: See which APIs are on

```bash
gcloud config list
gcloud services list --enabled
```

The first command confirms you are in the dev project. The second lists the APIs that are already on. A new project has a few on by default, such as Cloud Logging and BigQuery.

Each API has a **service name** that ends in `googleapis.com`, such as `bigquery.googleapis.com`.

## Step 2: Meet the error

Try to list the zones of Compute Engine, whose API is not on yet:

```bash
gcloud compute zones list
```

`gcloud` stops and says that the API `compute.googleapis.com` has not been used in the project before or is disabled, and asks whether to turn it on. Answer **N** for now.

Programs and Terraform get the same problem as an error message with the code `SERVICE_DISABLED` or `403`, and a link to turn the API on. When you see it, the fix is the next step, not a change in permissions.

## Step 3: Find and turn on an API

Search the available APIs by name:

```bash
gcloud services list --available --filter="name:compute" --format="table(name, title)"
```

Turn on Compute Engine:

```bash
gcloud services enable compute.googleapis.com
```

It takes up to a minute. Try again:

```bash
gcloud compute zones list --limit=5
```

Now you see zones. Some APIs turn on others they depend on. Run `gcloud services list --enabled` again and compare it with step 1.

## Step 4: Turn on several at once

You will need these in later stages. Turn them on together:

```bash
gcloud services enable storage.googleapis.com billingbudgets.googleapis.com cloudresourcemanager.googleapis.com
```

## Step 5: Turn an API off

Turn on an API you don't need, then turn it off again:

```bash
gcloud services enable translate.googleapis.com
gcloud services disable translate.googleapis.com
```

> **Warning:** turning off an API stops everything in the project that uses it. If resources depend on it, `gcloud` refuses unless you add `--force`. Don't use `--force` in a project that others use.

## Step 6: Look at an API in the console

In the console, go to **APIs & Services > Enabled APIs & services**. Open **Compute Engine API**.

- **Metrics** show requests and errors over time.
- **Quotas & system limits** show how much you may use, such as the number of CPUs per region. Many "quota exceeded" errors are fixed by asking for a higher quota here.

## What you learned

- Every service has an API that must be on in each project that uses it.
- An "API not enabled" error is fixed by turning the API on, not by changing permissions.
- Turning an API off stops everything that uses it.
- Quotas are set per API and per project.

## Exercise

Find the service name of the Cloud SQL Admin API with `gcloud services list --available`, and turn it on in the **prod** project without switching your active configuration. Hint: almost every command accepts `--project`.

## Next steps

- Next tutorial: [Choose regions and zones](choose-regions-and-zones.md)
- All tutorials for this stage: [Stage 1: Projects and cost](README.md#stage-1-projects-and-cost)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-1-projects-and-cost), stage 1

## Sources

- [Enabling and disabling services](https://docs.cloud.google.com/service-usage/docs/enable-disable)
- [Getting started with APIs](https://docs.cloud.google.com/apis/docs/getting-started)
- [View and manage quotas](https://docs.cloud.google.com/docs/quotas/view-manage)
