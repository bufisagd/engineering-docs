---
description: Store a password in Google Cloud Secret Manager, grant one service account access to it, read it from a Cloud Run job, and rotate it.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security]
last_reviewed:
---

# Store a secret

Passwords in code or in job settings end up in Git, logs, and screenshots. **Secret Manager** keeps them in one place, with versions, access control, and audit logs. In this tutorial you store a password and let the Cloud Run job from stage 4 read it.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A secret, `db-password`, with two versions
- Only `file-writer` (and you, as Owner) able to read it
- The Cloud Run job `file-job` reading it as an environment variable, without the value ever appearing in the job's settings

Allow about 30 minutes.

## Prerequisites

- [Encrypt with your own key](encrypt-with-your-own-key.md)
- [Run a scheduled job on Cloud Run](../stage-4/run-a-scheduled-job-on-cloud-run.md)

Secret Manager includes a few free active secret versions and access operations each month. This tutorial stays within them.

## Step 1: Create the secret

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
export SA=file-writer@$DEV_PROJECT.iam.gserviceaccount.com
gcloud services enable secretmanager.googleapis.com

printf '%s' "$(openssl rand -base64 18)" | gcloud secrets create db-password \
  --replication-policy=user-managed \
  --locations=europe-west1 \
  --data-file=-
```

- The value comes from standard input (`--data-file=-`), so it is never in your shell history.
- `--locations=europe-west1` keeps the secret in one region. `automatic` replication lets Google choose.
- A **secret** is the name and its settings. Each value is a **version**: 1, 2, 3, and so on.

## Step 2: Read it yourself

```bash
gcloud secrets versions list db-password
gcloud secrets versions access latest --secret=db-password ; echo
```

You can read it because you are Owner. Avoid doing this on a shared screen.

## Step 3: Grant access to one service account

Grant the role on the secret, not the project:

```bash
gcloud secrets add-iam-policy-binding db-password \
  --member=serviceAccount:$SA \
  --role=roles/secretmanager.secretAccessor
```

A role on the project would let `file-writer` read **every** secret in it.

## Step 4: Give the secret to the job

Update the job so Cloud Run puts the secret in an environment variable, `DB_PASSWORD`. The job prints only the length of the value, to prove it can read it without leaking it to the logs:

```bash
gcloud run jobs update file-job \
  --region=europe-west1 \
  --set-secrets=DB_PASSWORD=db-password:latest \
  --args='^;^-c;echo "secret has ${#DB_PASSWORD} characters"; echo "hello from Cloud Run at $(date -u)" | gcloud storage cp - $BUCKET/run/$(date -u +%Y%m%dT%H%M%S).txt'

gcloud run jobs execute file-job --region=europe-west1 --wait
gcloud logging read 'resource.type="cloud_run_job" AND resource.labels.job_name="file-job" AND textPayload:"secret has"' \
  --freshness=1h --limit=1 --format="value(textPayload)"
```

The log says `secret has 24 characters`. Now look at the job's settings:

```bash
gcloud run jobs describe file-job --region=europe-west1 --format=yaml | grep -A3 DB_PASSWORD
```

You see a reference to `db-password`, not the value.

## Step 5: Rotate the secret

Add a new version and run the job again:

```bash
printf '%s' "$(openssl rand -base64 24)" | gcloud secrets versions add db-password --data-file=-
gcloud run jobs execute file-job --region=europe-west1 --wait
```

The log now says `32 characters`: `latest` is read each time an execution starts. Then disable the old version, so nothing can use it:

```bash
gcloud secrets versions disable 1 --secret=db-password
gcloud secrets versions list db-password
```

In real work, change the password in the database first, add the new version, then disable the old one once nothing uses it. To control when a change is picked up, pin a version number instead of `latest`.

## Step 6: Check who read it

Reading secret values is a data access event. With data access logs turned on for `secretmanager.googleapis.com`, each read is logged with the principal. Turn them on as in the stage 5 tutorial [Find who changed what](../stage-5/find-who-changed-what.md), then:

```bash
gcloud logging read 'protoPayload.serviceName="secretmanager.googleapis.com" AND protoPayload.methodName:"AccessSecretVersion"' \
  --freshness=1h --limit=5 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail)"
```

## What you learned

- A secret has versions. Applications read `latest` or a pinned version.
- Grant `secretAccessor` on the secret, to the one service account that needs it.
- Cloud Run injects the value at start time, so it never appears in code or job settings.

## Exercise

Change the job to mount the secret as a file instead of an environment variable, with `--set-secrets=/secrets/db-password=db-password:latest`, and read the file's length in the command. Which way is safer if the program prints its environment when it crashes?

## Next steps

- Next tutorial: [Review security findings](review-security-findings.md)
- All tutorials for this stage: [Stage 6: Security basics](README.md)
- Learning path: [Google Cloud foundations](../../../../../learning-paths/gcp-foundations.md#stage-6-security-basics), stage 6

## Sources

- [Secret Manager overview](https://docs.cloud.google.com/secret-manager/docs/overview)
- [Create a secret](https://docs.cloud.google.com/secret-manager/docs/creating-and-accessing-secrets)
- [Configure secrets for Cloud Run jobs](https://docs.cloud.google.com/run/docs/configuring/jobs/secrets)
- [Secret Manager best practices](https://docs.cloud.google.com/secret-manager/docs/best-practices)
