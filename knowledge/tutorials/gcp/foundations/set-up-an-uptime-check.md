---
description: Deploy a small public Cloud Run service and set up a Cloud Monitoring uptime check that tests from several regions that it answers.
owner: Claude
status: draft
level: intermediate
topics: [gcp, monitoring]
last_reviewed:
---

# Set up an uptime check

Your metrics can look fine while users can't reach your service. An **uptime check** tests from outside, from several places in the world, that a URL answers. In this tutorial you check a small web service and see what happens when it breaks.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A public Cloud Run service, `hello`, made from Google's sample image
- An uptime check, `hello-check`, that tests it every five minutes from three regions
- The service and the check deleted at the end

Allow about 25 minutes.

## Prerequisites

- [Create an alert](create-an-alert.md)

The sample service stays inside the Cloud Run free tier. Uptime checks have a free monthly allotment that one check stays within.

## Step 1: Deploy a sample service

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud run deploy hello \
  --image=us-docker.pkg.dev/cloudrun/container/hello \
  --region=europe-west1 \
  --allow-unauthenticated

HELLO_URL=$(gcloud run services describe hello --region=europe-west1 --format="value(status.url)")
HELLO_HOST=${HELLO_URL#https://}
curl -s -o /dev/null -w "%{http_code}\n" $HELLO_URL
```

The `curl` command prints `200`. `--allow-unauthenticated` makes the service public, which an uptime check on a plain URL needs. Don't do this with real data.

## Step 2: Create the uptime check

```bash
gcloud monitoring uptime create hello-check \
  --resource-type=uptime-url \
  --resource-labels=host=$HELLO_HOST,project_id=$DEV_PROJECT \
  --protocol=https \
  --path=/ \
  --period=5 \
  --timeout=10 \
  --regions=europe,usa-iowa,asia-pacific \
  --status-codes=200
```

- `--period=5` checks every five minutes. The choices are 1, 5, 10, and 15.
- `--regions` needs at least three. Checking from several places means one network problem doesn't look like an outage.

## Step 3: Watch the results

Open **Monitoring > Uptime checks > hello-check**. After a few minutes, each region shows a green result and the time the request took.

Uptime checks come from known Google addresses. If a service has a firewall, it must allow them; the list is in **Monitoring > Uptime checks > Download IP list**.

## Step 4: Break the service

Make the service private, so the check gets `403 Forbidden`:

```bash
gcloud run services remove-iam-policy-binding hello --region=europe-west1 \
  --member=allUsers --role=roles/run.invoker
```

After one or two periods, the check turns red in every region. In real work, you would add an alert policy on the check, so someone is told. The console offers to create one from the check's page with **Create alert**.

## Step 5: Clean up

```bash
gcloud monitoring uptime list-configs --format="value(name,displayName)"
gcloud monitoring uptime delete CHECK_ID
gcloud run services delete hello --region=europe-west1 --quiet
```

Replace `CHECK_ID` with the ID from the first command, the last part of the name.

## What you learned

- An uptime check tests a service from outside, from at least three regions.
- It catches problems that internal metrics miss, such as access or DNS errors.
- Add an alert to the check, or no one hears about the failure.

## Exercise

Before you clean up, create an alert policy for `hello-check` from its console page, send it to your email channel, and trigger it by breaking the service as in step 4.

## Next steps

- Next stage: [Stage 6: Security basics](README.md#stage-6-security-basics)
- All tutorials for this stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-5-logging-and-monitoring), stage 5

## Sources

- [Uptime checks overview](https://docs.cloud.google.com/monitoring/uptime-checks)
- [Create public uptime checks](https://docs.cloud.google.com/monitoring/uptime-checks/using-uptime-checks)
- [Alerting policies for uptime checks](https://docs.cloud.google.com/monitoring/uptime-checks/uptime-alerting-policies)
- [gcloud monitoring uptime create](https://docs.cloud.google.com/sdk/gcloud/reference/monitoring/uptime/create)
- [Allow public access to a Cloud Run service](https://docs.cloud.google.com/run/docs/authenticating/public)
