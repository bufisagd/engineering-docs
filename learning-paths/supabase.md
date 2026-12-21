---
description: A step-by-step path from a first Supabase project to running Supabase safely in production.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql]
last_reviewed:
---

# Supabase learning path

Supabase is a platform built around a PostgreSQL database. It adds a web API, user login, file storage, and live updates. This path teaches you to run the database behind it, and to keep the data safe when apps connect to it directly.

## Who this is for

Database engineers who support teams that build on Supabase.

## Prerequisites

- Stages 2 and 3 of the [PostgreSQL DBA learning path](postgresql-dba.md), or equal experience
- Docker and Git on your computer
- A free Supabase account with a test project
- A mentor who reviews your work at the end of each stage

## What you will be able to do

- Explain what each part of Supabase does
- Protect data with grants and row level security (RLS)
- Change a database schema through tested migrations
- Find slow queries and connection problems
- Back up, restore, upgrade, and migrate a project

## The stages

| Stage | Focus | Level |
|---|---|---|
| [1](#stage-1-platform-basics) | Platform basics | Beginner |
| [2](#stage-2-data-api-and-row-level-security) | Data API and row level security | Intermediate |
| [3](#stage-3-local-development-and-migrations) | Local development and migrations | Intermediate |
| [4](#stage-4-connections-and-performance) | Connections and performance | Intermediate |
| [5](#stage-5-running-in-production) | Running in production | Advanced |

> **Practice only in your own test project**, with invented data. Some features need a paid plan. Ask before you turn one on.

## Stage 1: Platform basics

| Topic | What to learn | Resource |
|---|---|---|
| Architecture | The services around PostgreSQL, and how a request reaches the database | [Architecture](https://supabase.com/docs/guides/getting-started/architecture) |
| Database | Tables, schemas, and the SQL Editor | [Tables and data](https://supabase.com/docs/guides/database/tables) |
| Roles | What `anon`, `authenticated`, and `service_role` are for | [Postgres roles](https://supabase.com/docs/guides/database/postgres/roles) |
| Limits | What you cannot do without a superuser | [Superuser access](https://supabase.com/docs/guides/database/postgres/roles-superuser) |
| Other services | What Auth, Storage, Realtime, and Edge Functions do. An overview is enough. | [Auth](https://supabase.com/docs/guides/auth), [Storage](https://supabase.com/docs/guides/storage), [Realtime](https://supabase.com/docs/guides/realtime), [Edge Functions](https://supabase.com/docs/guides/functions) |

**Tutorials:** [Stage 1 tutorials](../knowledge/tutorials/supabase/README.md#stage-1-platform-basics) teach each topic step by step.

**Practice:** create two related tables, add data, and connect with `psql`. Run `SHOW server_version;`, because your project may not run the PostgreSQL version that our other documents describe.

**You are done when** you can draw the path of a request from a web page to a table, and name the database role it uses.

## Stage 2: Data API and row level security

This is the most important stage. Apps can reach the database directly through the Data API, so the database itself must decide who sees what.

| Topic | What to learn | Resource |
|---|---|---|
| Data API | How tables become web endpoints, and how to limit what is exposed | [Data REST API](https://supabase.com/docs/guides/api), [Securing your API](https://supabase.com/docs/guides/api/securing-your-api) |
| API keys | Publishable keys (safe in an app) versus secret keys (servers only) | [API keys](https://supabase.com/docs/guides/getting-started/api-keys) |
| Row level security | Grants decide which tables a role can use. Policies decide which rows. | [Row level security](https://supabase.com/docs/guides/database/postgres/row-level-security) |
| Advisors | Let Supabase point out missing RLS and other risks | [Advisors](https://supabase.com/docs/guides/observability/advisors) |

Remember two common mistakes:

- A secret key bypasses RLS. Never put one in a web page, a mobile app, or Git.
- A view bypasses the RLS of its tables by default.

**Tutorials:** [Stage 2 tutorials](../knowledge/tutorials/supabase/README.md#stage-2-data-api-and-row-level-security) teach each topic step by step.

**Practice:** create a `notes` table where each user can read and change only their own notes. Try to read another user's notes.

**You are done when** the attempt returns no rows, and the security advisor shows no unexplained warnings.

## Stage 3: Local development and migrations

| Topic | What to learn | Resource |
|---|---|---|
| Local setup | Run Supabase on your computer with the CLI | [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started) |
| Migrations | Keep every schema change as a file in Git | [Local database migrations](https://supabase.com/docs/guides/local-development/database-migrations) |
| Testing | Test policies automatically | [Testing overview](https://supabase.com/docs/guides/local-development/testing/overview) |
| Environments | Move a change from development to production | [Managing environments](https://supabase.com/docs/guides/deployment/managing-environments), [Branching](https://supabase.com/docs/guides/deployment/branching) |

**Tutorials:** [Stage 3 tutorials](../knowledge/tutorials/supabase/README.md#stage-3-local-development-and-migrations) teach each topic step by step.

**Practice:** rebuild the `notes` table and its policies as migrations. Add a test that proves one user cannot read another user's notes.

**You are done when** you can reset your local database, rebuild it from Git, and see the tests pass.

## Stage 4: Connections and performance

| Topic | What to learn | Resource |
|---|---|---|
| Connection types | When to use a direct connection, session mode, or transaction mode | [Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres) |
| Connection limits | How poolers and services share the available connections | [Connection management](https://supabase.com/docs/guides/database/connection-management) |
| Slow queries | Read plans, add indexes, and check the cost of RLS policies | [Query optimization](https://supabase.com/docs/guides/database/query-optimization) |
| Inspection | Find bloat, locks, and unused indexes | [Inspect the database](https://supabase.com/docs/guides/observability/inspect) |
| Monitoring | Logs and metrics | [Logs](https://supabase.com/docs/guides/observability/logs), [Metrics API](https://supabase.com/docs/guides/observability/metrics) |
| Extensions | Which are available, and how to enable them | [Extensions](https://supabase.com/docs/guides/database/extensions) |

**Tutorials:** [Stage 4 tutorials](../knowledge/tutorials/supabase/README.md#stage-4-connections-and-performance) teach each topic step by step.

**Practice:** load 100,000 notes, and measure a query that goes through an RLS policy. Add an index on the column that the policy uses, and measure again.

**You are done when** you can show both plans, and say which connection type suits a web server, a serverless function, and `pg_dump`.

## Stage 5: Running in production

| Topic | What to learn | Resource |
|---|---|---|
| Responsibility | What Supabase looks after, and what stays with us | [Shared responsibility model](https://supabase.com/docs/guides/deployment/shared-responsibility-model) |
| Production checklist | Security, performance, and availability checks | [Production checklist](https://supabase.com/docs/guides/deployment/going-into-prod) |
| Access | Team roles, network restrictions, and required SSL | [Access control](https://supabase.com/docs/guides/platform/access-control), [Network restrictions](https://supabase.com/docs/guides/platform/network-restrictions), [SSL enforcement](https://supabase.com/docs/guides/platform/ssl-enforcement) |
| Backup | Daily backups, point-in-time recovery (PITR), and what each plan includes | [Database backups](https://supabase.com/docs/guides/platform/backups) |
| Scaling | Compute size, disk, and read replicas | [Compute and disk](https://supabase.com/docs/guides/platform/compute-and-disk), [Read replicas](https://supabase.com/docs/guides/platform/read-replicas) |
| Upgrades | Planning the downtime, and checking extensions first | [Upgrading](https://supabase.com/docs/guides/platform/upgrading) |
| Migration | Move an existing PostgreSQL database to Supabase | [Migrate from Postgres](https://supabase.com/kb/guides/migrate-from-postgres) |

Two limits surprise many people:

- Network restrictions protect PostgreSQL connections, but not the web APIs. RLS is still needed.
- A database backup does not contain the files in Storage, only the information about them.

**Practice:** export your project with the CLI, and restore it into a new project with the [backup and restore guide](https://supabase.com/docs/guides/platform/migrating-within-supabase/backup-restore). Compare the row counts, and check that the policies still work.

**You are done when** you have restored a project without help, and can say how much data you could lose with each backup option.

## Final project

Prepare a small app database for production, and present it to the team:

- Schema, policies, and tests in Git, deployed through migrations
- RLS on every exposed table
- A completed production checklist, with a reason for each item you skipped
- A restore test, with the time it took

Your mentor then tries to read data they should not see, using only the publishable key and a normal user account.

## Evidence of completion

Keep your work in a Git repository, **without passwords or keys**. Copy this checklist there, and let your mentor tick each item:

- [ ] Stage 1: a drawing of the request path
- [ ] Stage 2: one user cannot read another user's rows
- [ ] Stage 3: a database rebuilt from Git, with passing tests
- [ ] Stage 4: a query measured before and after
- [ ] Stage 5: a project restored and checked
- [ ] Final project: presented, and the access test passed

## Next steps

- Learn how to run Supabase yourself: [Self-hosting](https://supabase.com/docs/guides/self-hosting)
- Use embeddings and vector search: [AI and vectors](https://supabase.com/docs/guides/ai)
- Compare with [Neon](neon.md)
- Continue with stages 5 to 8 of the [PostgreSQL DBA learning path](postgresql-dba.md)
