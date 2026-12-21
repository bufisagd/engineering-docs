---
description: Rebuild a protected notes table as a Supabase migration in Git, add seed data, rebuild the database from files, and detect changes made outside Git.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, migration]
last_reviewed:
---

# Write migrations

In stage 2 you typed SQL into a live database. Nobody can review that, and nobody can repeat it. A **migration** is a file with one schema change. In this tutorial you rebuild the `notes` table from files.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all steps.

## What you will have at the end

- A migration that creates `notes`, with its grants and policies
- Test data that loads by itself
- A way to find changes that someone made by hand

Allow about 35 minutes.

## Prerequisites

- [Run Supabase on your computer](run-supabase-locally.md), with the local project running

No cost.

## Step 1: Create the migration

```bash
cd notes-app
supabase migration new create_notes </dev/null
```

This creates an empty file, `supabase/migrations/<timestamp>_create_notes.sql`. The timestamp sets the order. The command can also read SQL from its input, so `</dev/null` tells it that there is none. Without it, the command waits forever in a script.

Put the whole change into the file. The table, RLS, the grants, and the policies belong together, so that the table never exists without protection:

```sql
create table public.notes (
  id bigint generated always as identity primary key,
  user_id uuid not null default auth.uid() references auth.users (id) on delete cascade,
  body text not null,
  created_at timestamptz not null default now()
);

alter table public.notes enable row level security;

revoke all on table public.notes from anon, authenticated;
grant select, insert, update, delete on table public.notes to authenticated;

create policy "Users read own notes" on public.notes
  for select to authenticated
  using ((select auth.uid()) = user_id);

create policy "Users insert own notes" on public.notes
  for insert to authenticated
  with check ((select auth.uid()) = user_id);

create policy "Users update own notes" on public.notes
  for update to authenticated
  using ((select auth.uid()) = user_id)
  with check ((select auth.uid()) = user_id);

create policy "Users delete own notes" on public.notes
  for delete to authenticated
  using ((select auth.uid()) = user_id);
```

## Step 2: Add test data

Create `supabase/seed.sql`. It runs after the migrations, on your local database only:

```sql
insert into auth.users (id, email) values
  ('11111111-1111-1111-1111-111111111111', 'alice@example.com'),
  ('22222222-2222-2222-2222-222222222222', 'bob@example.com');

insert into public.notes (user_id, body) values
  ('11111111-1111-1111-1111-111111111111', 'Alice: buy milk'),
  ('22222222-2222-2222-2222-222222222222', 'Bob: call the bank');
```

These users have no password, so they can't sign in. They exist only to own rows. Never copy real user data into this file.

## Step 3: Rebuild the database

> `supabase db reset` **deletes the local database** and builds it again. Never add `--remote` to it, unless you want to delete the hosted data.

```bash
supabase db reset
```

```text
Resetting local database...
Applying migration 20261221035901_create_notes.sql...
Seeding data from supabase/seed.sql...
Finished supabase db reset.
```

Check the result:

```bash
psql "$LOCAL_DB" -c "select id, body from public.notes" -c "\dp public.notes"
supabase migration list
```

Supabase records each applied migration in the table `supabase_migrations.schema_migrations`.

## Step 4: Commit

```bash
git add supabase
git commit -m "Create notes table with policies"
```

## Step 5: Find a change made by hand

Someone adds a policy directly in the database, to "quickly fix" a problem:

```bash
psql "$LOCAL_DB" -c 'create policy "Oops" on public.notes for select to authenticated using (true)'
```

Compare the database with the migrations:

```bash
supabase db diff
```

```sql
CREATE POLICY "Oops" ON "public"."notes"
  FOR SELECT
  TO "authenticated"
  USING (true);
```

The diff shows exactly what isn't in Git. This policy lets every user read every note, because PostgreSQL allows a row if **any** policy allows it.

Here the change is wrong, so rebuild the database to remove it:

```bash
supabase db reset
```

If the change is right, `supabase db diff -f add_my_change` writes it to a new migration. Always read a generated file before you commit it.

## Rules for migrations

- **Never edit a migration that has left your computer.** Write a new one.
- To undo a change, write a new migration that undoes it. There is no automatic "down" step.
- One migration, one purpose.

## What you learned

- A migration holds a schema change as a file, with its RLS, grants, and policies.
- `supabase db reset` proves that Git can rebuild the database.
- `supabase db diff` finds changes that are not in Git.

## Exercise

Write a second migration that adds a column `updated_at timestamptz`. Reset, check the table, and then write a third migration that removes it again. Which of the three files may you still edit after a push?

## Next steps

- Next tutorial: [Test policies automatically](test-policies.md)
- All tutorials for this stage: [Stage 3: Local development and migrations](README.md#stage-3-local-development-and-migrations)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-3-local-development-and-migrations), stage 3

## Sources

- [Local database migrations](https://supabase.com/docs/guides/local-development/database-migrations)
- [Diff engines](https://supabase.com/docs/guides/local-development/diff-engines)
