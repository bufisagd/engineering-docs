---
description: Turn on IAM database authentication for Cloud SQL for PostgreSQL, and log in as a service account through the Auth Proxy with no password.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, security]
last_reviewed:
---

# Log in with IAM

Database passwords get copied into config files, shared in chats, and never rotated. With **IAM database authentication**, a person or service account logs in with its Google identity and a token that expires after an hour. In this tutorial the client VM's service account logs in with no password at all.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- IAM authentication turned on for `learn-pg`
- A database user for the `pg-client` service account, with the `app_writer` role from stage 1
- A `psql` session as that user, with no password stored anywhere

Allow about 25 minutes.

## Prerequisites

- [Connect with the Auth Proxy](connect-with-the-auth-proxy.md)

No extra cost.

## Step 1: Turn on the flag

IAM login needs the flag `cloudsql.iam_authentication`. Pass all your flags, as you learned in stage 1:

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud sql instances patch learn-pg \
  --database-flags=log_min_duration_statement=500,log_lock_waits=on,max_connections=50,cloudsql.enable_pg_cron=on,cloudsql.iam_authentication=on
```

## Step 2: Grant the IAM role

The service account needs `roles/cloudsql.instanceUser` to log in, in addition to `roles/cloudsql.client` for the proxy:

```bash
export PG_SA=pg-client@$DEV_PROJECT.iam.gserviceaccount.com
gcloud projects add-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$PG_SA --role=roles/cloudsql.instanceUser
```

## Step 3: Create the database user

For a service account, the database user name is its email **without** `.gserviceaccount.com`:

```bash
gcloud sql users create pg-client@$DEV_PROJECT.iam \
  --instance=learn-pg \
  --type=cloud_iam_service_account
gcloud sql users list --instance=learn-pg --format="table(name,type)"
```

The new user can log in, but has no rights in `appdb` yet. Grant the role from stage 1. Connect as `postgres` from the VM, through the proxy service:

```sql
GRANT app_writer TO "pg-client@jdoe-learn-dev-4821.iam";
```

Replace the project ID. The double quotes are needed because the name contains `@` and `.`.

## Step 4: Log in without a password

Change the proxy service on the VM to add `--auto-iam-authn`. The proxy then gets a token for the VM's service account and uses it as the password:

```bash
gcloud compute ssh pg-client --zone=europe-west1-b --tunnel-through-iap
sudo sed -i 's#cloud-sql-proxy --private-ip#cloud-sql-proxy --private-ip --auto-iam-authn#' \
  /etc/systemd/system/cloud-sql-proxy.service
sudo systemctl daemon-reload && sudo systemctl restart cloud-sql-proxy

psql "host=127.0.0.1 user=pg-client@jdoe-learn-dev-4821.iam dbname=appdb"
```

No password prompt. Check who you are and what you may do:

```sql
SELECT current_user;
INSERT INTO app.orders (amount) VALUES (42);
SELECT count(*) FROM app.orders;
```

Both work, through `app_writer`.

## Step 5: Take access away

On your own computer, remove the `instanceUser` role, and try to log in again from the VM after a minute or two:

```bash
gcloud projects remove-iam-policy-binding $DEV_PROJECT \
  --member=serviceAccount:$PG_SA --role=roles/cloudsql.instanceUser
```

The login fails. Access is now managed in one place, IAM, and leaves when the role does. Grant the role back before you continue.

## Step 6: Plan IAM login for people

People log in the same way: create a user with `--type=cloud_iam_user` and their email, and grant them `roles/cloudsql.instanceUser`. From a laptop, they run the proxy with `--auto-iam-authn`, using their own login through Application Default Credentials. With **IAM group authentication** (`--type=cloud_iam_group`), you add a Google group once, and its members can log in.

Keep the `postgres` password in Secret Manager for emergencies only.

## What you learned

- IAM login needs a flag, the `instanceUser` role, and a database user of type `cloud_iam_service_account` or `cloud_iam_user`.
- Database rights are still granted in PostgreSQL, with `GRANT`.
- The proxy's `--auto-iam-authn` removes passwords from programs completely.

## Exercise

Create an IAM database user for your own Google account, grant it `app_reader`, and find the user in `\du`. You can't log in from your laptop, because the instance has no public IP; explain two ways you could.

## Next steps

- Next tutorial: [Require encrypted connections](require-encrypted-connections.md)
- All tutorials for this stage: [Stage 2: Access and security](README.md#stage-2-access-and-security)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-2-access-and-security), stage 2

## Sources

- [IAM database authentication](https://docs.cloud.google.com/sql/docs/postgres/iam-authentication)
- [Add and manage IAM users](https://docs.cloud.google.com/sql/docs/postgres/add-manage-iam-users)
- [Log in using IAM database authentication](https://docs.cloud.google.com/sql/docs/postgres/iam-logins)
