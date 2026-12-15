# How-to Guides

How-to guides help an engineer complete a specific task.

They are task-oriented: focus on what the reader needs to do, not on teaching every underlying concept.

## Include

- Intended outcome
- Scope and assumptions
- Prerequisites
- Steps in execution order
- Validation
- Risks, limitations, or recovery notes
- Links to deeper explanations and references

## Authoring tips

- Use imperative headings: "Find a process", "Check permissions".
- Include commands that can be copied safely.
- Explain placeholders and expected results.
- Put destructive actions behind explicit warnings and approval requirements.
- Link to a procedure in `operations/` if it is an approved team operational process.

## Table of Contents

| Level | Document | About |
|---|---|---|
| Intermediate | [Resolve blocking sessions in PostgreSQL](postgresql-resolve-blocking-sessions.md) | Find and safely end sessions that block others in PostgreSQL 18, and prevent a repeat. |
| Intermediate | [Control table bloat in PostgreSQL](postgresql-control-table-bloat.md) | Find out why dead tuples accumulate in PostgreSQL 18, remove the cause, and vacuum the table. |
| Intermediate | [Diagnose WAL growth in PostgreSQL](postgresql-diagnose-wal-growth.md) | Find out what fills pg_wal or causes frequent checkpoints in PostgreSQL 18. |
| Intermediate | [Size memory and connections in PostgreSQL](postgresql-size-memory-and-connections.md) | Choose, apply, and verify memory and connection settings for a dedicated PostgreSQL 18 server. |
| Advanced | [Tune autovacuum in PostgreSQL](postgresql-tune-autovacuum.md) | Make autovacuum run earlier or faster in PostgreSQL 18, for one busy table or the whole server. |
| Advanced | [Reclaim table space in PostgreSQL](postgresql-reclaim-table-space.md) | Shrink a bloated table or index in PostgreSQL 18 and return the space to the operating system. |
| Advanced | [Tune WAL size and retention in PostgreSQL](postgresql-tune-wal-size.md) | Set max_wal_size for your workload and limit the WAL that replication slots can retain in PostgreSQL 18. |
| Advanced | [Enable huge pages for PostgreSQL](postgresql-enable-huge-pages.md) | Reserve and enable Linux huge pages for PostgreSQL 18 shared memory on RHEL. |
| Advanced | [Set up a streaming replication standby in PostgreSQL](postgresql-set-up-streaming-standby.md) | Build an asynchronous streaming replication standby for PostgreSQL 18 on RHEL, and promote it. |
