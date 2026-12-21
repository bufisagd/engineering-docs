# Supabase tutorials

These tutorials teach the beginner and intermediate stages of the [Supabase learning path](../../../learning-paths/supabase.md), one topic at a time. Each tutorial covers one topic from that stage's table in the learning path.

Stage 5, "Running in production", is advanced and has no tutorials. You learn it through the practice task and the final project in the path.

## Conventions

- Tutorials build on each other. Do them in order.
- When you finish a stage, do its practice task in the learning path, and show the result to your mentor.
- Use a test project of your own, with invented data only.
- Everything works on the Free plan, unless a tutorial says otherwise.
- Stages 1 and 2 use a hosted project. Stage 3 starts a local copy, and stage 4 uses both.
- Connection details are in `~/.supabase-learn.env`, outside Git. Never commit a password or a secret key.
- Commands are written for a Linux or macOS shell, and Supabase CLI version 3.
- Every tutorial is a draft until someone has run it end to end. Its first lines say what was checked.

## Stage 1: Platform basics

Level: beginner.

**Before you start:**

- Stages 2 and 3 of the [PostgreSQL DBA learning path](../../../learning-paths/postgresql-dba.md), or equal experience
- A free Supabase account
- `psql`, `curl`, and `jq` on your computer

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a project and tables](create-a-project-and-tables.md) | Database | 30 min | Create a project, two related tables, and a `psql` connection |
| 2 | [Follow a request to the database](follow-a-request.md) | Architecture | 30 min | Send a web request to a table, and see which database role it uses |
| 3 | [Explore roles and limits](explore-roles-and-limits.md) | Roles, Limits | 25 min | Inspect the built-in roles, and find out what `postgres` can't do |
| 4 | [Try the other services](try-the-other-services.md) | Other services | 30 min | Create a user and upload a file, and find both in the database |

**When you finish:**

- Do the stage's practice task in the learning path: draw the path of a request from a web page to a table, and show it to your mentor.
- Keep the project. [Stage 2](#stage-2-data-api-and-row-level-security) uses it.

## Stage 2: Data API and row level security

Level: intermediate.

**Before you start:**

- The [stage 1 tutorials](#stage-1-platform-basics), with the project, the users `alice` and `bob`, and the file `~/.supabase-learn.env`

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Control what the Data API exposes](control-the-data-api.md) | Data API | 30 min | Leak a table on purpose, close it, and stop new tables from being exposed |
| 2 | [Use API keys and user tokens](use-api-keys.md) | API keys | 25 min | Compare the publishable key, the secret key, and a user's token |
| 3 | [Protect rows with policies](protect-rows-with-rls.md) | Row level security | 45 min | Give each user their own notes, and try to break in as another user |
| 4 | [Check your work with the advisors](check-with-advisors.md) | Advisors | 25 min | Make three common mistakes, and let the security advisor find them |

**When you finish:**

- Do the stage's practice task in the learning path, and show your mentor that Bob can't read Alice's notes.
- Keep the project. [Stage 3](#stage-3-local-development-and-migrations) rebuilds the `notes` table from Git.

## Stage 3: Local development and migrations

Level: intermediate.

**Before you start:**

- The [stage 2 tutorials](#stage-2-data-api-and-row-level-security)
- Git, and Docker or Podman, on your computer
- About 7 GB of memory for Docker, and several GB of free disk space

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Run Supabase on your computer](run-supabase-locally.md) | Local setup | 35 min | Install the CLI, and start a complete Supabase on your computer |
| 2 | [Write migrations](write-migrations.md) | Migrations | 35 min | Rebuild the `notes` table as a migration, with test data |
| 3 | [Test policies automatically](test-policies.md) | Testing | 35 min | Write nine tests that prove one user can't read another user's notes |
| 4 | [Deploy changes to a hosted project](deploy-changes.md) | Environments | 35 min | Push your migrations to the hosted project, and check for differences |

**When you finish:**

- Do the stage's practice task in the learning path: reset your local database, rebuild it from Git, and show the passing tests to your mentor.
- Keep the `notes-app` folder. [Stage 4](#stage-4-connections-and-performance) uses it.

## Stage 4: Connections and performance

Level: intermediate.

**Before you start:**

- The [stage 3 tutorials](#stage-3-local-development-and-migrations), with the `notes-app` project running locally, and linked to the hosted project
- `pgbench`, which comes with the PostgreSQL server packages

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Choose a connection type](choose-a-connection.md) | Connection types | 35 min | Compare direct, session, and transaction connections, and see a setting leak |
| 2 | [Watch the connection limits](watch-connection-limits.md) | Connection limits | 30 min | Serve 60 clients with a handful of database connections, and find out who uses the rest |
| 3 | [Speed up queries with RLS](speed-up-rls-queries.md) | Slow queries | 40 min | Measure a policy on 100,000 rows, and make the query about 100 times faster |
| 4 | [Inspect the database](inspect-the-database.md) | Inspection | 35 min | Find bloat, a blocking session, and slow queries with the CLI |
| 5 | [Monitor with logs and metrics](monitor-with-logs-and-metrics.md) | Monitoring | 35 min | Follow an error through the logs, and read the metrics endpoint |
| 6 | [Use extensions](use-extensions.md) | Extensions | 30 min | Speed up a text search with `pg_trgm`, and let `index_advisor` suggest an index |

**When you finish:**

- Do the stage's practice task in the learning path. Show your mentor both plans, and say which connection type suits a web server, a serverless function, and `pg_dump`.
- Continue with [stage 5 of the learning path](../../../learning-paths/supabase.md#stage-5-running-in-production). It has no tutorials: you learn it through its practice task and the final project.
- Finished with Supabase for now? Run `supabase stop`, and pause or delete the hosted project in **Settings > General**.
