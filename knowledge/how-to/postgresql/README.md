# PostgreSQL how-to guides

How-to guides for running PostgreSQL, grouped by the stages of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md). A document that is useful in several stages is listed in the first one that needs it.

## Stage 1: Linux and installation

| Level | Document | About |
|---|---|---|
| Beginner | [Log in with an SSH key](log-in-with-an-ssh-key.md) | Log in to a Linux server with an SSH key instead of a password, and check that it works before you turn passwords off. |
| Beginner | [Schedule a script with cron](schedule-a-script-with-cron.md) | Run a script at fixed times with cron on RHEL, with a log, no overlapping runs, and a way to notice failures. |
| Beginner | [Find what uses disk space](find-what-uses-disk-space.md) | Find out what fills a disk on a PostgreSQL 18 server, and free space without damaging the database. |

## Stage 2: PostgreSQL basics

| Level | Document | About |
|---|---|---|
| Beginner | [Create a read-only role](create-a-read-only-role.md) | Give a person or a tool read-only access to one schema in PostgreSQL 18, including tables that are created later. |
| Beginner | [Allow a client to connect](allow-a-client-to-connect.md) | Add a rule to pg_hba.conf in PostgreSQL 18 so that one role can connect from one address, and check it before it takes effect. |
| Beginner | [Back up and restore one database](back-up-and-restore-one-database.md) | Back up one PostgreSQL 18 database with pg_dump, restore it, and rescue single tables. |

## Stage 3: How PostgreSQL works

| Level | Document | About |
|---|---|---|
| Intermediate | [Resolve blocking sessions](resolve-blocking-sessions.md) | Find and safely end sessions that block others in PostgreSQL 18, and prevent a repeat. |
| Intermediate | [Check routine maintenance](check-routine-maintenance.md) | Check every week whether statistics, vacuum, transaction IDs, and indexes on a PostgreSQL 18 server are in good condition. |

## Stage 4: Security

| Level | Document | About |
|---|---|---|
| Intermediate | [Harden a server](harden-a-server.md) | Find and close unnecessary access on a PostgreSQL 18 server: superusers, broad pg_hba.conf rules, public privileges, logging, and updates. |
| Intermediate | [Require encrypted connections](require-encrypted-connections.md) | Move the clients of a PostgreSQL 18 server to TLS without an outage, refuse plain connections, and renew the certificate. |
| Intermediate | [Replace MD5 passwords](replace-md5-passwords.md) | Move the roles of a PostgreSQL 18 server from MD5 to SCRAM passwords without locking anyone out. |

## Stage 5: Performance and troubleshooting

| Level | Document | About |
|---|---|---|
| Intermediate | [Size memory and connections](size-memory-and-connections.md) | Choose, apply, and verify memory and connection settings for a dedicated PostgreSQL 18 server. |
| Intermediate | [Control table bloat](control-table-bloat.md) | Find out why dead tuples accumulate in PostgreSQL 18, remove the cause, and vacuum the table. |
| Advanced | [Tune autovacuum](tune-autovacuum.md) | Make autovacuum run earlier or faster in PostgreSQL 18, for one busy table or the whole server. |
| Advanced | [Reclaim table space](reclaim-table-space.md) | Shrink a bloated table or index in PostgreSQL 18 and return the space to the operating system. |
| Advanced | [Enable huge pages](enable-huge-pages.md) | Reserve and enable Linux huge pages for PostgreSQL 18 shared memory on RHEL. |

## Stage 7: Backup and high availability

| Level | Document | About |
|---|---|---|
| Intermediate | [Diagnose WAL growth](diagnose-wal-growth.md) | Find out what fills pg_wal or causes frequent checkpoints in PostgreSQL 18. |
| Advanced | [Tune WAL size and retention](tune-wal-size.md) | Set max_wal_size for your workload and limit the WAL that replication slots can retain in PostgreSQL 18. |
| Advanced | [Set up a streaming replication standby](set-up-streaming-standby.md) | Build an asynchronous streaming replication standby for PostgreSQL 18 on RHEL, and promote it. |
