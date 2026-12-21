# PostgreSQL how-to guides

How-to guides for running PostgreSQL, ordered by level. They support the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md).

| Level | Document | About |
|---|---|---|
| Intermediate | [Resolve blocking sessions in PostgreSQL](resolve-blocking-sessions.md) | Find and safely end sessions that block others in PostgreSQL 18, and prevent a repeat. |
| Intermediate | [Control table bloat in PostgreSQL](control-table-bloat.md) | Find out why dead tuples accumulate in PostgreSQL 18, remove the cause, and vacuum the table. |
| Intermediate | [Diagnose WAL growth in PostgreSQL](diagnose-wal-growth.md) | Find out what fills pg_wal or causes frequent checkpoints in PostgreSQL 18. |
| Intermediate | [Size memory and connections in PostgreSQL](size-memory-and-connections.md) | Choose, apply, and verify memory and connection settings for a dedicated PostgreSQL 18 server. |
| Advanced | [Tune autovacuum in PostgreSQL](tune-autovacuum.md) | Make autovacuum run earlier or faster in PostgreSQL 18, for one busy table or the whole server. |
| Advanced | [Reclaim table space in PostgreSQL](reclaim-table-space.md) | Shrink a bloated table or index in PostgreSQL 18 and return the space to the operating system. |
| Advanced | [Tune WAL size and retention in PostgreSQL](tune-wal-size.md) | Set max_wal_size for your workload and limit the WAL that replication slots can retain in PostgreSQL 18. |
| Advanced | [Enable huge pages for PostgreSQL](enable-huge-pages.md) | Reserve and enable Linux huge pages for PostgreSQL 18 shared memory on RHEL. |
| Advanced | [Set up a streaming replication standby in PostgreSQL](set-up-streaming-standby.md) | Build an asynchronous streaming replication standby for PostgreSQL 18 on RHEL, and promote it. |
