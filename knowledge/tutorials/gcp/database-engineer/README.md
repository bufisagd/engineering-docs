# Google Cloud for database engineers: tutorials

These tutorials belong to the [Google Cloud for database engineers learning path](../../../../learning-paths/gcp-database-engineer.md), and are grouped by its stages. Tutorials in a stage build on each other. Do them in order, unless the stage says otherwise. When you finish a stage, do its practice task in the learning path, and show the result to your mentor.

The [conventions](../README.md#conventions) apply to all Google Cloud tutorials.

## Stage 1: Your first managed database

Level: beginner.

**Before you start:**

- The [Google Cloud foundations tutorials](../foundations/README.md), or equal experience. You need the dev project, `gcloud`, and Secret Manager.
- `psql` on your computer (`sudo apt-get install -y postgresql-client`), or Cloud Shell, which has it
- Experience with PostgreSQL on your own server. The tutorials compare the two.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a Cloud SQL instance](create-a-cloud-sql-instance.md) | Cloud SQL, Create, Editions | 40 min | Create a small PostgreSQL instance, connect with `psql`, and see what Google runs for you |
| 2 | [Change database flags](change-database-flags.md) | Settings | 25 min | Change PostgreSQL settings with flags, and see which ones restart the instance |
| 3 | [Manage users and roles](manage-users-and-roles.md) | Roles | 30 min | Create users, see what `cloudsqlsuperuser` can't do, and build least-privilege roles |
| 4 | [Install extensions](install-extensions.md) | Extensions | 25 min | List, install, and turn on extensions, including ones that need a flag |

**When you finish:**

- Keep the instance `learn-pg`. Stages 2 to 4 use it.
- Stop it when you are not working on it, as tutorial 1 explains. A running instance costs about 1 US dollar a day.

## Stage 2: Access and security

Level: intermediate.

**Before you start:**

- The [stage 1 tutorials](#stage-1-your-first-managed-database), with the instance `learn-pg` and the roles in `appdb`
- The network from the foundations [stage 3 tutorials](../foundations/README.md#stage-3-networking): `learn-vpc`, Cloud NAT, the private services range and connection, and the DNS zone `learn-internal`

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Give Cloud SQL a private IP](give-cloud-sql-a-private-ip.md) | Connections, Private access | 35 min | Move the instance off the internet, and connect from a VM in the same network |
| 2 | [Connect with the Auth Proxy](connect-with-the-auth-proxy.md) | Auth Proxy | 25 min | Connect through the Cloud SQL Auth Proxy, authorized by IAM, with no IP allowlists |
| 3 | [Log in with IAM](log-in-with-iam.md) | Login | 25 min | Log in as a service account with no password |
| 4 | [Require encrypted connections](require-encrypted-connections.md) | Encryption | 25 min | Refuse unencrypted connections, and verify the server's certificate |
| 5 | [Audit with pgAudit](audit-with-pgaudit.md) | Audit | 30 min | Log every read and write on one table, and find your own query |

**When you finish:**

- Keep the instance and the VM `pg-client`. Stages 3 and 4 use them.
- Stop both when you are not working on them.

## Stage 3: Backup, high availability, and disaster recovery

Level: intermediate.

**Before you start:**

- The [stage 2 tutorials](#stage-2-access-and-security), with `learn-pg` on a private IP and the VM `pg-client`
- A spreadsheet or notebook to record times. Every tutorial asks you to measure how long something took.

This stage creates extra instances: a restore target, a clone, a standby, and two replicas. Each one is deleted at the end of its tutorial. If you stop halfway, delete them, or they keep costing money. `gcloud sql instances list` shows what exists.

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Back up and restore](back-up-and-restore.md) | Backups | 40 min | Take an on-demand backup, restore it to a new instance, and protect backups from deletion |
| 2 | [Recover with point-in-time recovery](recover-with-pitr.md) | Point-in-time recovery (PITR) | 40 min | Drop a table, and get it back from a clone made just before the mistake |
| 3 | [Test a failover](test-a-failover.md) | High availability | 40 min | Turn on high availability, fail over under load, and measure the downtime |
| 4 | [Add a read replica](add-a-read-replica.md) | Read replicas | 35 min | Create a replica, send reads to it, and watch the lag |
| 5 | [Promote a cross-region replica](promote-a-cross-region-replica.md) | Disaster recovery | 40 min | Create a replica in a second region, promote it, and point clients at it |

**When you finish:**

- Only `learn-pg` should be left, back on the `zonal` availability type. Check with `gcloud sql instances list`.

## Stage 4: Monitoring, performance, and upgrades

Level: intermediate.

**Before you start:**

- The [stage 3 tutorials](#stage-3-backup-high-availability-and-disaster-recovery), with `learn-pg` on `db-custom-1-3840`, and `pgbench` on `pg-client`
- The email notification channel from the foundations tutorial [Create an alert](../foundations/create-an-alert.md)

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Monitor Cloud SQL](monitor-cloud-sql.md) | Metrics | 35 min | Read the key metrics, and add alerts for CPU, disk, and connections |
| 2 | [Find slow queries](find-slow-queries.md) | Slow queries | 40 min | Find the most expensive query with Query insights, fix it, and measure again |
| 3 | [Pool connections](pool-connections.md) | Connections | 35 min | Put PgBouncer in front of the instance, and serve 200 clients with 50 connections |
| 4 | [Right-size an instance](right-size-an-instance.md) | Sizing | 25 min | Read sizing recommendations and metrics, and change the machine type |
| 5 | [Set a maintenance window](set-a-maintenance-window.md) | Maintenance | 20 min | Choose when Google updates the instance, and block busy periods |
| 6 | [Upgrade PostgreSQL](upgrade-postgresql.md) | Major upgrades | 45 min | Precheck and upgrade a PostgreSQL 17 instance to 18, and measure the downtime |

**When you finish:**

- You have finished the database engineer tutorials. Delete what you no longer need: `learn-pg` (turn off deletion protection first), `pg-client`, and the secrets. Or stop them, to continue with stages 5 to 7 of the path.
