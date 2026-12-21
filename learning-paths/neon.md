---
description: A step-by-step path from a first Neon project to running serverless PostgreSQL in production.
owner: Claude
status: draft
level: intermediate
topics: [neon, postgresql]
last_reviewed:
---

# Neon learning path

Neon is a managed PostgreSQL service that separates compute from storage. A database can stop when nobody uses it, and you can copy it in seconds with a branch. This path teaches you to use these features safely, and to know their limits.

## Who this is for

Database engineers who support teams that build on Neon.

## Prerequisites

- Stages 2 and 3 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- A free Neon account with a test project
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain how Neon stores data, and how this differs from a normal server
- Use branches for development and testing
- Choose the right connection type
- Restore data, control costs, and migrate a database

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-first-steps) | First steps | Beginner |
| [2](#stage-2-how-neon-works) | How Neon works | Intermediate |
| [3](#stage-3-branching) | Branching | Intermediate |
| [4](#stage-4-connections-and-performance) | Connections and performance | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only in your own test project**, with invented data. Some features need a paid plan. Ask before you turn one on.

## Stage 1: First steps

| Topic | What to learn | Resource |
|---|---|---|
| Console | Projects, branches, computes, and databases | [Tour the console](https://neon.com/docs/get-started/signing-up) |
| Connections | Connect with `psql`, always over TLS | [Connect securely](https://neon.com/docs/connect/connect-securely) |
| Roles | `neon_superuser` is not a real superuser | [Manage roles](https://neon.com/docs/manage/roles) |
| Differences | Versions, extensions, and limits | [PostgreSQL compatibility](https://neon.com/docs/reference/compatibility) |

**Practice:** create a project, connect with `psql`, and load sample data. Then try three things you do on your own server.

**You are done when** you can list what Neon does for you, and what you can no longer do.

## Stage 2: How Neon works

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | Safekeepers protect the WAL, and the pageserver turns it into data pages | [Architecture](https://neon.com/docs/introduction/architecture-overview) |
| Scale to zero | An idle database stops, and the next connection waits for it to start | [Scale to zero](https://neon.com/docs/introduction/scale-to-zero), [Connection latency](https://neon.com/docs/connect/connection-latency) |
| Autoscaling | Compute grows and shrinks between limits that you set | [Autoscaling](https://neon.com/docs/introduction/autoscaling) |

**Practice:** let your database go idle, and measure the first query after that. Compare it with the second one.

**You are done when** you can explain the difference, and name one application where it would be a problem.

## Stage 3: Branching

| Topic | What to learn | Resource |
|---|---|---|
| Branches | A copy that shares unchanged data with its parent | [Branching](https://neon.com/docs/introduction/branching) |
| Command line | Create and delete branches from a script | [Neon CLI](https://neon.com/docs/cli) |
| Automation | One branch for each pull request | [Branching with GitHub Actions](https://neon.com/docs/guides/branching-github-actions) |
| Private data | A branch of production contains real customer data. Mask it first. | [Data anonymization](https://neon.com/docs/workflows/data-anonymization) |

**Practice:** create a branch, test a schema change on it, and then apply the change to the main branch. Delete the test branch.

**You are done when** the main branch was never at risk, and you can explain who may create a branch of production, and why.

## Stage 4: Connections and performance

| Topic | What to learn | Resource |
|---|---|---|
| Pooling | When to use the pooled address. `pg_dump`, session settings, and logical replication need a direct one. | [Connection pooling](https://neon.com/docs/connect/connection-pooling) |
| Queries | Find and improve slow queries | [Query performance](https://neon.com/docs/postgresql/query-performance) |
| Read replicas | Extra compute that reads the same storage | [Read replicas](https://neon.com/docs/introduction/read-replicas) |
| Monitoring | Load, connections, and storage | [Monitoring](https://neon.com/docs/introduction/monitoring) |

**Practice:** run `pgbench` with many clients, first on the direct address, then on the pooled one. Improve one slow query.

**You are done when** you can explain both results, and choose a connection type for a web app, a serverless function, and a migration tool.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Checklist | Settings to review before you go live | [Production checklist](https://neon.com/docs/get-started/production-checklist) |
| Restore | Go back to an earlier moment. How far back depends on your history window. | [Instant restore](https://neon.com/docs/postgres/backup-restore/branch-restore), [Backups](https://neon.com/docs/postgres/backup-restore/backups) |
| Availability | What happens when a compute or a zone fails | [High availability](https://neon.com/docs/introduction/high-availability) |
| Access | Limit which addresses can connect | [IP Allow](https://neon.com/docs/introduction/ip-allow) |
| Cost | Compute hours, storage, and forgotten branches | [Cost optimization](https://neon.com/docs/introduction/cost-optimization) |
| Migration | Move an existing database, with more or less downtime | [Migration guides](https://neon.com/docs/import/migrate-intro) |

**Practice:** delete rows on purpose, and restore the branch to just before the mistake. Then migrate a small database from your own PostgreSQL server.

**You are done when** the rows are back, the row counts match, and you can say how far back you could restore.

## Final project

Build a small production-like system, and present it to the team:

- A main branch, and a separate branch for development without real data
- Schema changes tested on a branch before they reach the main branch
- A restore test, and a copy of the data kept outside Neon
- A cost estimate for one month

Your mentor then causes a fault without warning. Find it, fix it, and write down what happened.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a connection, and a list of differences
- [ ] Stage 2: a measured cold start
- [ ] Stage 3: a schema change tested on a branch
- [ ] Stage 4: two connection types compared
- [ ] Stage 5: a restore, and a migration
- [ ] Final project: presented, and the fault resolved

## Next steps

- Compare with [Supabase](supabase.md), which adds login, storage, and a web API
- Continue with stages 5 to 8 of the [PostgreSQL DBA learning path](postgresql-dba.md)
