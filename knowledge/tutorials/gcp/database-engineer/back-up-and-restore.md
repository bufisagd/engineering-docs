---
description: Look at automated Cloud SQL backups, take an on-demand backup, restore it to a new instance, and keep backups when an instance is deleted.
owner: Claude
status: draft
level: intermediate
topics: [gcp, postgresql, high-availability]
last_reviewed:
---

# Back up and restore

Cloud SQL takes a backup every day. A backup you have never restored is only a hope. In this tutorial you take a backup, restore it to a new instance, and make sure the backups survive if someone deletes the instance.

> **Status: draft.** Based on the Google Cloud documentation, checked in December 2026. The steps have not yet been run end to end.

## What you will have at the end

- An on-demand backup of `learn-pg`
- A new instance, `learn-pg-restore`, made from it, checked, and deleted
- `learn-pg` set to keep its backups if it is deleted
- The time a restore took, written down

Allow about 40 minutes.

## Prerequisites

- The [stage 2 tutorials](README.md#stage-2-access-and-security)

Backup storage is charged per GB per month; a small database costs cents. The restore instance runs for about half an hour.

## Step 1: Look at the backup settings

```bash
gcloud config configurations activate learn-dev
export DEV_PROJECT=$(gcloud config get-value project)

gcloud sql instances describe learn-pg --format="yaml(settings.backupConfiguration)"
gcloud sql backups list --instance=learn-pg
```

You set these in stage 1: a daily backup window starting at 02:00 UTC, and point-in-time recovery. By default, Cloud SQL keeps the last 7 automated backups.

| Backup type | Taken | Kept |
|---|---|---|
| Automated | Daily, in the backup window | The last N (default 7) |
| On-demand | When you ask | Until you delete it, or the instance is deleted |

Backups are stored in a multi-region near the instance by default, not only in its zone.

## Step 2: Add data you can check

From `pg-client`, connect as `postgres` to the private IP, as in stage 2, and add a marker row:

```sql
CREATE TABLE app.restore_check (taken_at timestamptz DEFAULT now(), note text);
INSERT INTO app.restore_check (note) VALUES ('before backup');
```

## Step 3: Take an on-demand backup

```bash
gcloud sql backups create --instance=learn-pg --description="Before restore test"
gcloud sql backups list --instance=learn-pg --limit=3
```

Note the backup's ID. Take an on-demand backup before every risky change, such as a major upgrade.

Add a second row, which the backup doesn't contain:

```sql
INSERT INTO app.restore_check (note) VALUES ('after backup');
```

## Step 4: Restore to a new instance

Restoring to the **same** instance overwrites all its data. To test, restore to a new one:

```bash
date -u +%T
gcloud sql backups restore BACKUP_ID \
  --backup-instance=learn-pg \
  --restore-instance=learn-pg-restore \
  --edition=enterprise \
  --tier=db-g1-small \
  --region=europe-west1 \
  --network=projects/$DEV_PROJECT/global/networks/learn-vpc \
  --no-assign-ip \
  --no-deletion-protection
date -u +%T
```

Replace `BACKUP_ID`. The two `date` lines give you the start and end time. Write down how long it took.

## Step 5: Check the restored data

```bash
gcloud sql instances describe learn-pg-restore --format="value(ipAddresses[0].ipAddress)"
```

From `pg-client`, connect to that address as `postgres`, with the same password:

```sql
SELECT * FROM app.restore_check;
```

You see `before backup` only. A backup restores the database as it was when the backup was taken. To get to any moment after that, you need point-in-time recovery, which is the next tutorial.

## Step 6: Keep backups when an instance is deleted

By default, deleting an instance deletes its backups too. Change that for `learn-pg`:

```bash
gcloud sql instances patch learn-pg --retain-backups-on-delete
```

You can also ask for a **final backup** when you delete an instance, with `gcloud sql instances delete INSTANCE --final-backup`.

## Step 7: Clean up

```bash
gcloud sql instances delete learn-pg-restore --quiet
```

## What you learned

- Automated backups run daily and are kept for a number of days; on-demand backups stay until you delete them.
- Restore to a new instance to test. Restoring to the same instance overwrites it.
- Set backups to survive instance deletion, and measure how long a restore takes.

## Exercise

Change `learn-pg` to keep 14 automated backups with `--retained-backups-count=14`. Then work out how many days of recovery you have with backups alone, and with point-in-time recovery.

## Next steps

- Next tutorial: [Recover with point-in-time recovery](recover-with-pitr.md)
- All tutorials for this stage: [Stage 3: Backup, high availability, and disaster recovery](README.md#stage-3-backup-high-availability-and-disaster-recovery)
- Learning path: [Google Cloud for database engineers](../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), stage 3

## Sources

- [About Cloud SQL backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backups)
- [Create and manage on-demand and automatic backups](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/backing-up)
- [Restore an instance](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/restoring)
- [Manage backups of a deleted instance](https://docs.cloud.google.com/sql/docs/postgres/backup-recovery/manage-backups-deleted-instance)
