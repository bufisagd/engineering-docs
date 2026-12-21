---
description: Make three common security mistakes in a Supabase test project, see a view bypass row level security, and find and fix them with the security advisor.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, security]
last_reviewed:
---

# Check your work with the advisors

The **advisors** compare your database with a list of known mistakes. In this tutorial you make three mistakes on purpose, including a view that leaks every note, and let the security advisor find them.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all SQL, with the same checks run from the CLI. The dashboard steps have not been run.

## What you will have at the end

- A view that leaked, and now doesn't
- A security advisor without unexplained warnings

Allow about 25 minutes.

## Prerequisites

- [Protect rows with policies](protect-rows-with-rls.md), with the shell functions `sign_in` and `api` and the variable `BOB`

No cost.

## Step 1: Make three mistakes

```sql
-- 1. A view over a protected table
create view public.note_list as select id, body from public.notes;
grant select on public.note_list to authenticated;

-- 2. A table without RLS
create table public.audit_log (id bigint, what text);
grant select on public.audit_log to anon;

-- 3. A function without a fixed search_path
create function public.count_notes() returns bigint
language sql security definer
as $$ select count(*) from public.notes $$;
```

## Step 2: See the view leak

Read the view as Bob:

```bash
api "$BOB" GET note_list
```

```json
[{"id":1,"body":"Alice: buy milk"},
 {"id":2,"body":"Bob: call the bank"}]
```

Bob reads Alice's note, although every policy from the previous tutorial is still there. A view uses the rights of its **owner**, by default. The owner is `postgres`, and `postgres` bypasses RLS.

## Step 3: Run the security advisor

In the dashboard, open **Advisors > Security Advisor**, and refresh it. Find these three:

| Finding | Level | Object |
|---|---|---|
| Security Definer View | Error | `public.note_list` |
| RLS Disabled in Public | Error | `public.audit_log` |
| Function Search Path Mutable | Warning | `public.count_notes` |

Your project may show others too. Each finding links to an explanation and a fix.

## Step 4: Fix them

```sql
-- 1. Use the rights of the person who asks, not of the owner
alter view public.note_list set (security_invoker = true);

-- 2. Turn RLS on, and take the grant away
alter table public.audit_log enable row level security;
revoke all on table public.audit_log from anon, authenticated;

-- 3. Fix the search path, and write full names in the function
create or replace function public.count_notes() returns bigint
language sql security definer set search_path = ''
as $$ select count(*) from public.notes $$;
```

A `security definer` function runs with the rights of its owner. Without a fixed `search_path`, a caller could make it use a different table with the same name.

Read the view as Bob again. He sees only his own note:

```json
[{"id":2,"body":"Bob: call the bank"}]
```

## Step 5: Run the advisor again

The three findings are gone. You may see a new one at the lowest level: RLS is on for `audit_log`, but there is no policy. That is intended here, since no app should read this table. This is what "no **unexplained** warnings" means: read each finding, then fix it or write down why it is fine.

Open the **Performance Advisor** too. It reports, at the lowest level, that the foreign key `notes.user_id` has no index. You fix that in stage 4.

## Clean up

```sql
drop view public.note_list;
drop table public.audit_log;
drop function public.count_notes();
```

## What you learned

- A view bypasses the RLS of its tables, unless you create it with `security_invoker = true`.
- The advisors find known mistakes. They can't know whether your policies are right, so you still need tests.
- Explain or fix every finding.

## Exercise

Create the view again, with `security_invoker` from the start: `create view ... with (security_invoker = true) as ...`. Check it as Bob and with the advisor, then drop it.

## Next steps

- Next stage: [Stage 3: Local development and migrations](README.md#stage-3-local-development-and-migrations)
- All tutorials for this stage: [Stage 2: Data API and row level security](README.md#stage-2-data-api-and-row-level-security)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-2-data-api-and-row-level-security), stage 2

## Sources

- [Advisors](https://supabase.com/docs/guides/observability/advisors)
- [Views and RLS](https://supabase.com/docs/guides/database/postgres/row-level-security#views-and-rls)
