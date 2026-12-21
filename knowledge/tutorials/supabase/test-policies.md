---
description: Write pgTAP tests for row level security policies in a Supabase project, run them with the CLI, and prove that they catch a bad policy.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, security, automation]
last_reviewed:
---

# Test policies automatically

A policy that worked last month can be broken by one new line. In this tutorial you write tests with **pgTAP**, a testing extension for PostgreSQL. Then you break a policy to check that the tests notice.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): steps 1 to 4. The GitHub workflow has not been run.

## What you will have at the end

- A test file with nine tests for the `notes` table
- Proof that the tests fail when a policy is wrong

Allow about 35 minutes.

## Prerequisites

- [Write migrations](write-migrations.md), with the local project running

No cost.

## Step 1: Create the test file

```bash
cd notes-app
supabase test new notes_rls
```

Replace the content of `supabase/tests/notes_rls_test.sql`:

```sql
begin;
select plan(9);

-- Test data. The rollback at the end removes it.
insert into auth.users (id, email) values
  ('aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'owner@example.com'),
  ('bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb', 'other@example.com');

-- 1. Signed out: no grant, so an error
set local role anon;
select throws_ok(
  $$select * from public.notes$$, '42501', null, 'anon cannot read notes');

-- 2. The owner: everything works
set local role authenticated;
set local request.jwt.claims = '{"sub":"aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa","role":"authenticated"}';
select results_eq(
  $$insert into public.notes (body) values ('owner note') returning body$$,
  array['owner note'], 'the owner adds a note');
select results_eq(
  $$select body from public.notes$$,
  array['owner note'], 'the owner reads only their own note');

-- 3. Another user: sees nothing, changes nothing
set local request.jwt.claims = '{"sub":"bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb","role":"authenticated"}';
select is_empty(
  $$select * from public.notes$$, 'another user reads nothing');
select is_empty(
  $$update public.notes set body = 'stolen' returning id$$, 'another user updates nothing');
select is_empty(
  $$delete from public.notes returning id$$, 'another user deletes nothing');
select throws_ok(
  $$insert into public.notes (user_id, body)
    values ('aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa', 'forged')$$,
  '42501', null, 'another user cannot add a note for the owner');

-- 4. The owner again: the note is untouched, and cannot be given away
set local request.jwt.claims = '{"sub":"aaaaaaaa-aaaa-aaaa-aaaa-aaaaaaaaaaaa","role":"authenticated"}';
select results_eq(
  $$select body from public.notes$$,
  array['owner note'], 'the note of the owner is unchanged');
select throws_ok(
  $$update public.notes set user_id = 'bbbbbbbb-bbbb-bbbb-bbbb-bbbbbbbbbbbb'$$,
  '42501', null, 'the owner cannot give a note away');

select * from finish();
rollback;
```

- `plan(9)` says how many tests to expect, so a script that stops early counts as a failure.
- `set local role` and `request.jwt.claims` play a user, as in stage 2.
- Everything runs in one transaction, and `rollback` removes the test data.

## Step 2: Choose the right check

A refused request looks different, depending on what refused it:

| Refused by | What happens | Test with |
|---|---|---|
| A missing grant | Error `42501` | `throws_ok` |
| `with check` | Error `42501` | `throws_ok` |
| `using` | No error, no rows | `is_empty`, and a check that the row is unchanged |

## Step 3: Run the tests

```bash
supabase test db
```

```text
supabase/tests/notes_rls_test.sql .. ok
All tests successful.
Files=1, Tests=9
Result: PASS
```

## Step 4: Test the tests

A test that can't fail is worth nothing. Add the bad policy from the previous tutorial, and run the tests again:

```bash
psql "$LOCAL_DB" -c 'create policy "Oops" on public.notes for select to authenticated using (true)'
supabase test db
```

```text
# Failed test 3: "the owner reads only their own note"
# Failed test 4: "another user reads nothing"
# Failed test 8: "the note of the owner is unchanged"
# Looks like you failed 3 tests of 9
Result: FAIL
```

Rebuild, and check that the tests pass again:

```bash
supabase db reset
supabase test db
```

## Step 5: Run them for every change

Commit the tests:

```bash
git add supabase
git commit -m "Test note policies"
```

If the repository is on GitHub, this workflow runs the tests for each pull request. Save it as `.github/workflows/db-tests.yml`:

```yaml
name: Database tests
on: pull_request
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: supabase/setup-cli@v1
      - run: supabase start
      - run: supabase test db
```

`supabase start` builds the database from your migrations, so this also proves that they work on an empty database. Pin the CLI version when you use this for real work.

## What you learned

- `supabase test db` runs the SQL files in `supabase/tests` with pgTAP.
- Test what must **not** work, as the wrong user and as nobody.
- Break the policy once, to see the tests fail.

## Exercise

Write a test that fails if any table in `public` has RLS turned off. Use `is_empty` with a query on `pg_class`. Prove that it can fail.

## Next steps

- Next tutorial: [Deploy changes to a hosted project](deploy-changes.md)
- All tutorials for this stage: [Stage 3: Local development and migrations](README.md#stage-3-local-development-and-migrations)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-3-local-development-and-migrations), stage 3

## Sources

- [Test RLS policies with pgTAP](https://supabase.com/docs/guides/database/postgres/testing-row-level-security)
- [Testing overview](https://supabase.com/docs/guides/local-development/testing/overview)
- [pgTAP](https://pgtap.org/documentation.html)
