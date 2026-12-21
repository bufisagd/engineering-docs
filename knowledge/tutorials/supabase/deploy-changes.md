---
description: Link a Supabase project folder to a hosted project, preview and push migrations with the CLI, check for differences, and choose between branches and separate projects.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, migration]
last_reviewed:
---

# Deploy changes to a hosted project

Your schema is in Git and tested. Now it goes to the hosted project, with the same files that built the local one. In this tutorial you push a migration, check the result, and learn how teams separate test and production.

> **Status: draft.** Based on the Supabase documentation, checked in December 2026. Only the dry run was tried, on a local database with CLI 3.7.0. The steps have not been run on a hosted project.

## What you will have at the end

- The hosted project linked to your repository
- The `notes` table on the hosted project, created by a migration

Allow about 35 minutes.

## Prerequisites

- [Test policies automatically](test-policies.md)

No cost. Branching, described at the end, needs a paid plan.

## Step 1: Log in and link

```bash
cd notes-app
supabase login
supabase link --project-ref <project-ref>
```

`login` opens a browser. `link` tells the CLI which project `--remote` means. **Check the project name in the output.** Most accidents happen because someone was linked to the wrong project.

## Step 2: Remove what you made by hand

In stage 2 you created `notes` directly in the hosted project. The migration would fail, because the table exists. This is a test project, so drop the table:

```bash
source ~/.supabase-learn.env
psql "$DB_URL" -c "drop table public.notes"
```

> **Never do this with real data.** For an existing project, run `supabase db pull --remote` first. It writes the current schema to a migration, and marks it as already applied. You then build on top of it.

## Step 3: Preview and push

```bash
supabase db push --dry-run --remote
```

```text
DRY RUN: migrations will *not* be pushed to the database.
Would push these migrations:
 • 20261221035901_create_notes.sql
```

Read the list. Then push:

```bash
supabase db push --remote
supabase migration list --remote
```

The list shows the same migration on both sides. The file `seed.sql` isn't pushed, so your test users stay on your computer.

## Step 4: Check the hosted project

```bash
supabase db diff --remote
supabase issues --remote --type security
```

`db diff` compares your migrations with the hosted database. It shows the tables from stage 1, such as `books`, and your changed default privileges, because they aren't in Git. `notes` should not appear.

`supabase issues` runs the advisors from the command line.

Then sign in as Alice and add a note, as in stage 2. The policies work as before, but now you can rebuild them from Git.

## Step 5: Know the ways to separate environments

| Way | How it works | Good for |
|---|---|---|
| Local only | Everyone has their own copy | Development and tests |
| A second project | A `staging` project gets every migration before production | Most teams. It needs a second project. |
| Branching | Supabase creates a temporary project for each pull request | Teams on a paid plan that review many changes |

A preview branch starts with your schema, but **without your data**, and you pay for its compute time while it exists.

For production, let a pipeline push the migrations, not a person. The pipeline runs `supabase link` and `supabase db push --yes --remote`, with an access token and the database password stored as secrets. See [Managing environments](https://supabase.com/docs/guides/deployment/managing-environments) for complete GitHub workflows.

## Step 6: Plan the way back

There is no undo for `db push`. Before you push to production:

1. Test on a copy, with a similar amount of data. A change that takes a millisecond on 2 rows can lock a table of 100 million.
2. Write the migration that would undo the change, if one is possible.
3. Know your latest backup. A dropped column can't be brought back by a migration.

## What you learned

- `supabase link` chooses the project, and `--remote` uses it.
- Always run `db push --dry-run --remote` first.
- Test data stays local. Each environment gets the same migrations.

## Exercise

Add a harmless comment to the table with a new migration (`comment on table public.notes is '...'`). Take it all the way: reset, test, commit, dry run, push. How long did it take?

## Next steps

- Next stage: [Stage 4: Connections and performance](README.md#stage-4-connections-and-performance)
- All tutorials for this stage: [Stage 3: Local development and migrations](README.md#stage-3-local-development-and-migrations)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-3-local-development-and-migrations), stage 3

## Sources

- [Managing environments](https://supabase.com/docs/guides/deployment/managing-environments)
- [Branching](https://supabase.com/docs/guides/deployment/branching)
- [Local development workflow](https://supabase.com/docs/guides/local-development/cli-workflows)
