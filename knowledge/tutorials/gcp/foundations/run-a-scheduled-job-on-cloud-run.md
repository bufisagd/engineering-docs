---
description: Run a container as a Cloud Run job that writes a file to Cloud Storage, start it every hour with Cloud Scheduler, and compare its cost with a VM.
owner: Claude
status: draft
level: beginner
topics: [gcp, automation]
last_reviewed:
---

# Run a scheduled job on Cloud Run

The VM from the first tutorial runs all day to do a few seconds of work each hour. In this tutorial you do the same task as a **Cloud Run job**, a container that runs and then stops, started by **Cloud Scheduler**.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A Cloud Run job, `file-job`, that runs as `file-writer` and writes a file to the uploads bucket
- A Cloud Scheduler job, `file-job-hourly`, that starts it every hour
- A service account, `job-invoker`, that may start the job and nothing else

Allow about 35 minutes.

## Prerequisites

- [Control bucket access](control-bucket-access.md)

A job that runs a few seconds an hour stays inside the Cloud Run free tier. Cloud Scheduler includes three free jobs per billing account.

## Step 1: Turn on the APIs

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com

gcloud services enable run.googleapis.com cloudscheduler.googleapis.com
```

## Step 2: Create the job

You don't need to build an image. Use Google's public image that contains the `gcloud` CLI, and give it a shell command:

```bash
gcloud run jobs create file-job \
  --region=europe-west1 \
  --image=gcr.io/google.com/cloudsdktool/google-cloud-cli:slim \
  --service-account=$SA \
  --set-env-vars=BUCKET=gs://$DEV_PROJECT-uploads \
  --command=bash \
  --args='^;^-c;echo "hello from Cloud Run at $(date -u)" | gcloud storage cp - $BUCKET/run/$(date -u +%Y%m%dT%H%M%S).txt' \
  --tasks=1 \
  --max-retries=1
```

- `--service-account` sets the job's identity, as on the VM. No key file.
- `^;^` tells `gcloud` to split the arguments at `;` instead of `,`. So the job runs `bash -c "<command>"`.
- The single quotes keep your own shell from running `$(date)`. It runs inside the container.

## Step 3: Run it once

```bash
gcloud run jobs execute file-job --region=europe-west1 --wait
gcloud storage ls gs://$DEV_PROJECT-uploads/run/
```

The execution finishes in under a minute, and a new file appears. If it fails, read the logs:

```bash
gcloud logging read 'resource.type="cloud_run_job" AND resource.labels.job_name="file-job"' \
  --limit=20 --format="value(textPayload)"
```

## Step 4: Create an identity for the scheduler

Cloud Scheduler starts the job by calling the Cloud Run API. Give it its own service account, allowed to run this one job:

```bash
gcloud iam service-accounts create job-invoker --display-name="Starts file-job"
export INVOKER=job-invoker@$DEV_PROJECT.iam.gserviceaccount.com

gcloud run jobs add-iam-policy-binding file-job \
  --region=europe-west1 \
  --member=serviceAccount:$INVOKER \
  --role=roles/run.invoker
```

The role is granted on the job, not on the project.

## Step 5: Schedule it

```bash
gcloud scheduler jobs create http file-job-hourly \
  --location=europe-west1 \
  --schedule="0 * * * *" \
  --time-zone="Etc/UTC" \
  --uri="https://run.googleapis.com/v2/projects/$DEV_PROJECT/locations/europe-west1/jobs/file-job:run" \
  --http-method=POST \
  --oauth-service-account-email=$INVOKER
```

`0 * * * *` is cron syntax for "at minute 0 of every hour". Test it now instead of waiting:

```bash
gcloud scheduler jobs run file-job-hourly --location=europe-west1
sleep 60
gcloud storage ls gs://$DEV_PROJECT-uploads/run/
```

## Step 6: Compare the VM and the job

| | VM with cron | Cloud Run job |
|---|---|---|
| Runs | All the time | Only while working |
| Cost for this task | About 15 US dollars a month for an `e2-small` | Free tier, or cents |
| You maintain | The operating system and its updates | Only the container image |
| Good for | Long-running work, tools you log in to | Short, repeatable tasks |

Pause the schedule when you don't need it:

```bash
gcloud scheduler jobs pause file-job-hourly --location=europe-west1
```

## When teams use Kubernetes

**GKE** (Google Kubernetes Engine) runs containers on a cluster that Kubernetes manages. Teams choose it when they run many services that need its features, such as custom networking or operators. For one job, Cloud Run is simpler and cheaper. If your team uses GKE, the ideas are the same: a container image, an identity for it (Workload Identity), and a schedule (a Kubernetes CronJob).

## What you learned

- A Cloud Run job runs a container to completion, then stops and costs nothing.
- Cloud Scheduler starts it through the Cloud Run API, as a service account with the Invoker role on that job.
- For short tasks, a job costs far less than a VM that runs all day.

## Exercise

Change the job so it writes to a folder named after the execution, using the environment variable `CLOUD_RUN_EXECUTION` that Cloud Run sets. Use `gcloud run jobs update` with new `--args`, and run it once.

## Next steps

- Next stage: [Stage 5: Logging and monitoring](README.md#stage-5-logging-and-monitoring)
- All tutorials for this stage: [Stage 4: Compute and storage basics](README.md#stage-4-compute-and-storage-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-4-compute-and-storage-basics), stage 4

## Sources

- [Create jobs](https://docs.cloud.google.com/run/docs/create-jobs)
- [Execute jobs on a schedule](https://docs.cloud.google.com/run/docs/execute/jobs-on-schedule)
- [Cloud Scheduler overview](https://docs.cloud.google.com/scheduler/docs/overview)
- [Cloud Run pricing](https://cloud.google.com/run/pricing)
- [GKE overview](https://docs.cloud.google.com/kubernetes-engine/docs/concepts/kubernetes-engine-overview)
