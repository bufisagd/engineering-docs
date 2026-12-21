---
description: Install the Supabase CLI (version 3), create a project folder in Git, and run the complete Supabase stack on your own computer.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, installation]
last_reviewed:
---

# Run Supabase on your computer

The Supabase CLI runs the whole platform on your computer: PostgreSQL, the APIs, and the dashboard. You can break this copy and rebuild it in seconds. In this tutorial you install it and look around.

> **Status: draft.** Checked in December 2026 with CLI 3.7.0 on Ubuntu, but without Docker. The steps for Docker, and for installing the CLI, follow the Supabase documentation and have not been run.

## What you will have at the end

- The Supabase CLI, version 3
- A Git repository, `notes-app`, with a local Supabase project
- A local database that you can reach with `psql`

Allow about 35 minutes.

## Prerequisites

- Docker or Podman, running
- Git

No cost. The first start downloads several GB.

## Step 1: Install the CLI

On Linux, download the package for your system from the [releases page](https://github.com/supabase/cli/releases), and install it:

```bash
sudo rpm -i supabase_*_linux_amd64.rpm     # RHEL, Rocky Linux, Fedora
sudo dpkg -i supabase_*_linux_amd64.deb    # Debian, Ubuntu
```

On macOS, run `brew install supabase/tap/supabase`. Then check the version:

```bash
supabase --version
```

These tutorials need version 3. In version 3, database commands work on your **local** database, unless you add `--remote`. Older guides may show commands that behave differently.

## Step 2: Create the project

```bash
mkdir notes-app
cd notes-app
git init
supabase init
```

This creates a `supabase` folder:

| Path | Purpose |
|---|---|
| `supabase/config.jsonc` | Settings for the local project. Safe to commit. |
| `supabase/migrations/` | Your schema changes, one file for each change |
| `supabase/seed.sql` | Test data for the local database. You create it later. |
| `supabase/tests/` | Database tests. You create them later. |

In `supabase/config.jsonc`, find `auto_expose_new_tables`. Remove the `//` in front of it, and set it to `false`:

```json
"auto_expose_new_tables": false,
```

New tables now start closed, as in the hosted project after stage 2.

## Step 3: Start it

```bash
supabase start
```

The first start takes several minutes. At the end the CLI prints the addresses and keys. The important ones are:

| Service | Default address |
|---|---|
| Studio (the dashboard) | `http://127.0.0.1:54323` |
| API | `http://127.0.0.1:54321` |
| Database | `postgresql://postgres:postgres@127.0.0.1:54322/postgres` |

Show them again at any time with `supabase status`. These keys and the password `postgres` are only for your computer. **Never open these ports to a network**: the local copy isn't protected.

## Step 4: Connect

```bash
export LOCAL_DB='postgresql://postgres:postgres@127.0.0.1:54322/postgres'
psql "$LOCAL_DB" -c "show server_version" -c "\dt public.*"
```

The database is new and has no tables. Compare the major version with your hosted project from stage 1. If they differ, set `major_version` in `supabase/config.jsonc` to the hosted version, and start again. Tests on another version prove less.

Open Studio in a browser. It looks like the hosted dashboard, but there is no login and no billing.

## Step 5: Stop and start

```bash
supabase stop
supabase start
```

Your data is still there: `stop` keeps it.

## Step 6: Commit

```bash
git add .
git commit -m "Add local Supabase project"
```

## What you learned

- `supabase init` creates files, and `supabase start` runs the platform from them.
- In CLI version 3, commands use the local database unless you add `--remote`.
- Keep the local PostgreSQL version equal to the hosted one.

## Exercise

Run the `whoami` request from stage 1 against your local API. It fails. Why? What would you need, so that every local copy has this function?

## Next steps

- Next tutorial: [Write migrations](write-migrations.md)
- All tutorials for this stage: [Stage 3: Local development and migrations](README.md#stage-3-local-development-and-migrations)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-3-local-development-and-migrations), stage 3

## Sources

- [Supabase CLI](https://supabase.com/docs/guides/local-development/cli/getting-started)
- [Local development workflow](https://supabase.com/docs/guides/local-development/cli-workflows)
