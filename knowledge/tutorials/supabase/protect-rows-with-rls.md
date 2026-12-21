---
description: Create a notes table in Supabase where row level security policies let each user read and change only their own rows, and attack it as another user.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, security]
last_reviewed:
---

# Protect rows with policies

Grants decide which tables a role can use. **Policies** decide which rows. In this tutorial you build a `notes` table where each user sees only their own notes, and then attack it as another user.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all SQL and requests. They have not been run on a hosted project.

## What you will have at the end

- A `notes` table with four policies
- Proof that Bob can't read, change, delete, or forge Alice's notes

Allow about 45 minutes.

## Prerequisites

- [Use API keys and user tokens](use-api-keys.md)

No cost.

## Step 1: Create the table

```bash
source ~/.supabase-learn.env
psql "$DB_URL"
```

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
```

- `default auth.uid()` fills in the signed-in user, so the app doesn't have to send it.
- `on delete cascade` removes a user's notes when the user is deleted.
- `anon` gets nothing. People who aren't signed in have no notes.

## Step 2: Write one policy for each operation

```sql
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

| Part | Question it answers |
|---|---|
| `to authenticated` | For which role is this policy? |
| `using` | Which existing rows can be seen or changed? |
| `with check` | What may a new or changed row look like? |

Write `(select auth.uid())` and not only `auth.uid()`. The result is the same, but PostgreSQL calls the function once and not for every row. Stage 4 measures the difference.

## Step 3: Use it as Alice and Bob

In your shell, define `sign_in` from the previous tutorial again if you opened a new terminal. Then add a helper:

```bash
ALICE=$(sign_in alice)
BOB=$(sign_in bob)

api() {  # usage: api <token> <method> <path> [json]
  curl -s -X "$2" "$SUPABASE_URL/rest/v1/$3" \
    -H "apikey: $PUBLISHABLE_KEY" -H "Authorization: Bearer $1" \
    -H "Content-Type: application/json" -H "Prefer: return=representation" \
    ${4:+-d "$4"}; echo
}

api "$ALICE" POST notes '{"body": "Alice: buy milk"}'
api "$BOB" POST notes '{"body": "Bob: call the bank"}'
api "$ALICE" GET 'notes?select=id,body'
api "$BOB" GET 'notes?select=id,body'
```

Each user gets only their own note, although both sent the same request. Save Alice's IDs for the attack:

```bash
NOTE=$(api "$ALICE" GET 'notes?select=id' | jq '.[0].id')
ALICE_ID=$(api "$ALICE" GET 'notes?select=user_id' | jq -r '.[0].user_id')
```

## Step 4: Attack as Bob

```bash
api "$BOB" GET    "notes?id=eq.$NOTE"                               # read
api "$BOB" PATCH  "notes?id=eq.$NOTE" '{"body": "hacked"}'          # change
api "$BOB" DELETE "notes?id=eq.$NOTE"                               # delete
api "$BOB" POST   notes "{\"body\": \"forged\", \"user_id\": \"$ALICE_ID\"}"   # forge
```

The first three return `[]`. The last returns:

```json
{"code":"42501","details":null,"hint":null,"message":"new row violates row-level security policy for table \"notes\""}
```

Notice the difference. `using` hides rows, so a forbidden read or change **finds nothing and gives no error**. `with check` refuses a row, with an error. An empty answer alone therefore proves little. Check that the note is unchanged:

```bash
api "$ALICE" GET 'notes?select=id,body'
```

Now send a request with only the publishable key:

```bash
curl -s "$SUPABASE_URL/rest/v1/notes" -H "apikey: $PUBLISHABLE_KEY"
```

This fails with `permission denied for table notes`, because `anon` has no grant.

## Step 5: Test a policy in SQL

You can play a user in `psql`, without the API:

```sql
begin;
set local role authenticated;
select set_config('request.jwt.claims',
  json_build_object('sub', '<alice-id>', 'role', 'authenticated')::text, true);
select id, body from public.notes;
rollback;
```

Replace `<alice-id>` with the value of `$ALICE_ID`. You see only Alice's note. This is the fastest way to debug a policy, and the base for the automatic tests in stage 3.

## What you learned

- RLS needs three things: RLS turned on, a grant, and a policy for each operation.
- `using` hides rows without an error. `with check` refuses rows with an error.
- Test as another user. A test as `postgres` proves nothing, because `postgres` bypasses RLS.

## Exercise

Add a column `is_public boolean not null default false`, and a policy that lets every signed-in user read public notes. Can Bob now read a public note of Alice? Can he change it? Remove the column and the policy afterwards.

## Next steps

- Next tutorial: [Check your work with the advisors](check-with-advisors.md)
- All tutorials for this stage: [Stage 2: Data API and row level security](README.md#stage-2-data-api-and-row-level-security)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-2-data-api-and-row-level-security), stage 2

## Sources

- [Row level security](https://supabase.com/docs/guides/database/postgres/row-level-security)
- [PostgreSQL: CREATE POLICY](https://www.postgresql.org/docs/current/sql-createpolicy.html)
