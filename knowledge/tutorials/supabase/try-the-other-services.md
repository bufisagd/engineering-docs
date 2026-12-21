---
description: Create a user with Supabase Auth and upload a file to Supabase Storage, find both in the PostgreSQL database, and learn what Realtime and Edge Functions do.
owner: Claude
status: draft
level: beginner
topics: [supabase, postgresql, architecture]
last_reviewed:
---

# Try the other services

Supabase adds four services to the database: Auth, Storage, Realtime, and Edge Functions. As a database engineer you need an overview, and above all you need to know what each one keeps in your database.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): users, files, and SQL. The dashboard steps follow the Supabase documentation and have not been run.

## What you will have at the end

- Two test users, `alice` and `bob`, which stage 2 uses
- A private bucket with one file
- A clear idea of what each service stores in PostgreSQL

Allow about 30 minutes.

## Prerequisites

- [Explore roles and limits](explore-roles-and-limits.md)

No cost.

## Step 1: Get a secret key

In **Settings > API Keys**, copy a **secret key** (`sb_secret_...`). Create one if there is none. Add it to `~/.supabase-learn.env`:

```bash
export SECRET_KEY='sb_secret_...'
```

> A secret key bypasses RLS and can read all your data. Never put it in a web page, a mobile app, or Git.

## Step 2: Auth: create two users

**Auth** manages users and logins. Create two confirmed users with its admin API:

```bash
source ~/.supabase-learn.env
for name in alice bob; do
  curl -s -X POST "$SUPABASE_URL/auth/v1/admin/users" \
    -H "apikey: $SECRET_KEY" -H "Content-Type: application/json" \
    -d "{\"email\": \"$name@example.com\", \"password\": \"learn-$name-2026\", \"email_confirm\": true}" \
    | jq '{id, email}'
done
```

`email_confirm` marks the address as confirmed, so no email is sent. These are weak passwords for invented users in a test project. Now look in the database:

```bash
psql "$DB_URL" -c "select id, email, email_confirmed_at is not null as confirmed from auth.users"
```

Users are rows in `auth.users`. Your own tables can refer to their `id`.

## Step 3: Storage: upload a file

**Storage** keeps files in **buckets**. Create a private one and upload a file:

```bash
curl -s -X POST "$SUPABASE_URL/storage/v1/bucket" \
  -H "apikey: $SECRET_KEY" -H "Content-Type: application/json" \
  -d '{"id": "learn", "name": "learn", "public": false}'

echo "hello storage" > hello.txt
curl -s -X POST "$SUPABASE_URL/storage/v1/object/learn/hello.txt" \
  -H "apikey: $SECRET_KEY" -H "Content-Type: text/plain" --data-binary @hello.txt
```

Read it back, with each key:

```bash
curl -s "$SUPABASE_URL/storage/v1/object/authenticated/learn/hello.txt" -H "apikey: $SECRET_KEY"
curl -s "$SUPABASE_URL/storage/v1/object/authenticated/learn/hello.txt" -H "apikey: $PUBLISHABLE_KEY"; echo
```

The first returns `hello storage`. The second returns `Object not found`: Storage uses RLS policies on `storage.objects`, and you wrote none.

```bash
psql "$DB_URL" -c "select bucket_id, name, metadata->>'size' as size from storage.objects"
```

The database holds the name, size, and owner. **The file itself is not in the database**, so a database backup doesn't contain it.

## Step 4: Realtime: look at the publication

**Realtime** sends database changes to connected apps. It reads them from a logical replication publication:

```sql
select pubname from pg_publication;
select * from pg_publication_tables where pubname = 'supabase_realtime';
```

The publication `supabase_realtime` exists, but contains no tables, so Realtime sends no changes. A team turns it on for one table with `alter publication supabase_realtime add table ...`. Realtime checks RLS before it sends an insert or update. It can't do that for deletes.

## Step 5: Edge Functions: know what they are

**Edge Functions** are small TypeScript programs that Supabase runs close to the user. They keep nothing in your database, but they connect to it. Many short connections at once is a typical problem, which stage 4 covers.

## Clean up

Delete the bucket in **Storage** in the dashboard, and the local file:

```bash
rm hello.txt
```

Keep the two users.

## What you learned

- Auth keeps users in the `auth` schema, and Storage keeps file details in the `storage` schema.
- Files are outside the database, and need their own backup.
- Realtime uses logical replication. Edge Functions are clients of your database.

## Exercise

Imagine that you delete the user `bob`. What should happen to his rows in your own tables? Write down the foreign key option you would choose. You will see one answer in stage 2.

## Next steps

- Next stage: [Stage 2: Data API and row level security](README.md#stage-2-data-api-and-row-level-security)
- All tutorials for this stage: [Stage 1: Platform basics](README.md#stage-1-platform-basics)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-1-platform-basics), stage 1

## Sources

- [Auth](https://supabase.com/docs/guides/auth)
- [Storage quickstart](https://supabase.com/docs/guides/storage/quickstart), [Storage access control](https://supabase.com/docs/guides/storage/security/access-control)
- [Postgres Changes](https://supabase.com/docs/guides/realtime/postgres-changes)
- [Edge Functions](https://supabase.com/docs/guides/functions)
