---
description: Create a Cloud KMS key with automatic rotation, use it as the customer-managed encryption key (CMEK) of a Cloud Storage bucket, and see what happens when the key is disabled.
owner: Claude
status: draft
level: intermediate
topics: [gcp, security, storage]
last_reviewed:
---

# Encrypt with your own key

Google Cloud encrypts all data at rest by default, with keys Google manages. Some rules require that **you** control the key. In this tutorial you create a key in **Cloud KMS** (Key Management Service) and use it as a **customer-managed encryption key** (CMEK) for a bucket.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- A key ring, `learn-keys`, and a key, `bucket-key`, in `europe-west1`, rotated every 90 days
- A bucket, `gs://$DEV_PROJECT-cmek`, whose new objects are encrypted with that key
- Proof that disabling the key makes the data unreadable

Allow about 30 minutes.

## Prerequisites

- The [stage 5 tutorials](README.md#stage-5-logging-and-monitoring)

A software key costs about 0.06 US dollars per active key version per month, plus a tiny charge per operation.

## Step 1: Understand default encryption and CMEK

| | Default encryption | CMEK |
|---|---|---|
| Who manages the key | Google | You, in Cloud KMS |
| Setup | None | Create a key, grant a service agent access, set it on the resource |
| You can rotate, disable, or destroy it | No | Yes |
| Audit logs of key use | No | Yes |
| Risk | None for you | Disable or destroy the key and the data is gone |

Both use strong encryption. CMEK adds **control**: you decide when data can be read, and you can prove it.

## Step 2: Create a key ring and a key

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)
gcloud services enable cloudkms.googleapis.com

gcloud kms keyrings create learn-keys --location=europe-west1

gcloud kms keys create bucket-key \
  --keyring=learn-keys \
  --location=europe-west1 \
  --purpose=encryption \
  --rotation-period=90d \
  --next-rotation-time=$(date -u -d "+90 days" +%Y-%m-%dT%H:%M:%SZ)

export KEY=projects/$DEV_PROJECT/locations/europe-west1/keyRings/learn-keys/cryptoKeys/bucket-key
```

- A key must be in the same location as the data it protects.
- Key rings and keys can't be deleted, so choose names with care. Only key **versions** can be destroyed.
- On macOS, replace the `date` command with `date -u -v+90d +%Y-%m-%dT%H:%M:%SZ`.

## Step 3: Let Cloud Storage use the key

Cloud Storage uses the key through its **service agent**. Grant it access to the key:

```bash
gcloud storage service-agent --project=$DEV_PROJECT --authorize-cmek=$KEY
```

This grants the role Cloud KMS CryptoKey Encrypter/Decrypter to the service agent on this key only.

## Step 4: Create a bucket with the key

```bash
gcloud storage buckets create gs://$DEV_PROJECT-cmek \
  --location=europe-west1 \
  --uniform-bucket-level-access \
  --public-access-prevention \
  --default-encryption-key=$KEY

echo "secret data" | gcloud storage cp - gs://$DEV_PROJECT-cmek/data.txt
gcloud storage objects describe gs://$DEV_PROJECT-cmek/data.txt --format="value(kms_key)"
```

The object's `kms_key` names your key and its version.

## Step 5: Disable the key version

```bash
gcloud kms keys versions list --key=bucket-key --keyring=learn-keys --location=europe-west1
gcloud kms keys versions disable 1 --key=bucket-key --keyring=learn-keys --location=europe-west1

gcloud storage cat gs://$DEV_PROJECT-cmek/data.txt
```

Reading fails, even for you as Owner. This is the control CMEK gives you, and the risk: anyone who can disable the key can stop every service that uses it.

Turn it back on:

```bash
gcloud kms keys versions enable 1 --key=bucket-key --keyring=learn-keys --location=europe-west1
gcloud storage cat gs://$DEV_PROJECT-cmek/data.txt
```

It can take a few minutes for the change to reach Cloud Storage.

## Step 6: See the key use in audit logs

Cloud KMS logs every admin action. With data access logs turned on for `cloudkms.googleapis.com`, as you did for Cloud Storage in stage 5, it also logs each encrypt and decrypt.

```bash
gcloud logging read 'protoPayload.serviceName="cloudkms.googleapis.com"' --freshness=1h --limit=5 \
  --format="table(timestamp,protoPayload.authenticationInfo.principalEmail,protoPayload.methodName)"
```

## What you learned

- All data is encrypted at rest by default. CMEK lets you rotate, disable, and audit the key.
- A service uses your key through its service agent, which needs a role on the key.
- Disabling or destroying a key makes the data unreadable. Protect the key's IAM as carefully as the data.

## Exercise

Destroying a key version is scheduled, not immediate. Find out how long the default wait is, and how to restore a version during that time. Don't destroy version 1: the bucket's object needs it.

## Next steps

- Next tutorial: [Store a secret](store-a-secret.md)
- All tutorials for this stage: [Stage 6: Security basics](README.md#stage-6-security-basics)
- Learning path: [Google Cloud foundations](../../../../learning-paths/gcp-foundations.md#stage-6-security-basics), stage 6

## Sources

- [Default encryption at rest](https://docs.cloud.google.com/docs/security/encryption/default-encryption)
- [Create a key](https://docs.cloud.google.com/kms/docs/create-key)
- [Use customer-managed encryption keys with Cloud Storage](https://docs.cloud.google.com/storage/docs/encryption/using-customer-managed-keys)
- [Destroy and restore key versions](https://docs.cloud.google.com/kms/docs/destroy-restore)
- [Cloud KMS pricing](https://cloud.google.com/kms/pricing)
