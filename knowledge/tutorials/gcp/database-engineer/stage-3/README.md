# Google Cloud for database engineers, stage 3: Backup, high availability, and disaster recovery

These tutorials teach the topics of [stage 3 of the Google Cloud for database engineers learning path](../../../../../learning-paths/gcp-database-engineer.md#stage-3-backup-high-availability-and-disaster-recovery), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 2 tutorials](../stage-2/README.md), with `learn-pg` on a private IP and the VM `pg-client`
- A spreadsheet or notebook to record times. Every tutorial asks you to measure how long something took.

This stage creates extra instances: a restore target, a clone, a standby, and two replicas. Each one is deleted at the end of its tutorial. If you stop halfway, delete them, or they keep costing money. `gcloud sql instances list` shows what exists.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Back up and restore](back-up-and-restore.md) | Backups | 40 min | Take an on-demand backup, restore it to a new instance, and protect backups from deletion |
| 2 | [Recover with point-in-time recovery](recover-with-pitr.md) | Point-in-time recovery (PITR) | 40 min | Drop a table, and get it back from a clone made just before the mistake |
| 3 | [Test a failover](test-a-failover.md) | High availability | 40 min | Turn on high availability, fail over under load, and measure the downtime |
| 4 | [Add a read replica](add-a-read-replica.md) | Read replicas | 35 min | Create a replica, send reads to it, and watch the lag |
| 5 | [Promote a cross-region replica](promote-a-cross-region-replica.md) | Disaster recovery | 40 min | Create a replica in a second region, promote it, and point clients at it |

## When you finish

- Only `learn-pg` should be left, back on the `zonal` availability type. Check with `gcloud sql instances list`.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
