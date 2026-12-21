---
description: Create a free Supabase project, connect to its PostgreSQL 17 database with psql, and create two related tables with row level security turned on.
owner: Claude
status: draft
level: beginner
topics: [supabase, postgresql]
last_reviewed:
---

# Create a project and tables

A Supabase **project** is one PostgreSQL database with services around it. In this tutorial you create a project, connect to it like any other PostgreSQL server, and create two related tables.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): the SQL. The dashboard steps follow the Supabase documentation and have not been run.

## What you will have at the end

- A free Supabase project for practice
- A file with your connection details, outside Git
- Two tables, `authors` and `books`, with data

Allow about 30 minutes.

## Prerequisites

- A Supabase account, `psql`, `curl`, and `jq`

The Free plan is enough. It allows two active projects, and pauses a project that has little activity for about a week. You can resume a paused project from the dashboard.

## Step 1: Create the project

1. Open the [dashboard](https://supabase.com/dashboard) and choose **New project**.
2. Name it `learn-supabase`, and pick a region near you.
3. Generate a database password and store it in your password manager. The dashboard doesn't show it again.
4. Create the project, and wait until it is ready.

If the form asks about the Data API or automatic access for new tables, keep the defaults. Stage 2 explains both.

The address of your project is `https://<project-ref>.supabase.co`. The **project ref** is the 20-letter ID that you also see in the dashboard URL.

## Step 2: Save your connection details

Click **Connect** at the top of the dashboard, and copy the **Session pooler** string. This connection works on every network. Stage 4 explains the alternatives.

Create a file outside any Git repository:

```bash
touch ~/.supabase-learn.env
chmod 600 ~/.supabase-learn.env
```

Open it in an editor and fill in your own values:

```bash
export SUPABASE_URL='https://<project-ref>.supabase.co'
export DB_URL='postgresql://postgres.<project-ref>:<password>@<pooler-host>:5432/postgres?sslmode=require'
```

If the password contains characters such as `&`, `#`, or `?`, [percent-encode](https://en.wikipedia.org/wiki/Percent-encoding) them. `sslmode=require` refuses an unencrypted connection.

## Step 3: Connect with psql

```bash
source ~/.supabase-learn.env
psql "$DB_URL"
```

```sql
SHOW server_version;
\dn
```

The version is 17 or later. It may not be the version that our other documents describe. `\dn` lists the schemas. The important ones are:

| Schema | Contents |
|---|---|
| `public` | Your tables. The web API exposes this schema. |
| `auth` | Users and sessions, managed by the Auth service |
| `storage` | Information about uploaded files, managed by the Storage service |
| `extensions` | PostgreSQL extensions |

## Step 4: Create two tables

```sql
create table public.authors (
  id bigint generated always as identity primary key,
  name text not null
);

create table public.books (
  id bigint generated always as identity primary key,
  author_id bigint not null references public.authors (id),
  title text not null,
  published int
);

alter table public.authors enable row level security;
alter table public.books enable row level security;
```

The last two lines matter. The web API can reach tables in `public`, and tables created with SQL start **without** row level security (RLS). With RLS on and no policies, the API returns no rows, so your data is safe until you decide who may read it.

## Step 5: Add data and query it

```sql
insert into public.authors (name) values ('Ursula K. Le Guin'), ('Italo Calvino');

insert into public.books (author_id, title, published) values
  (1, 'The Dispossessed', 1974),
  (1, 'The Left Hand of Darkness', 1969),
  (2, 'Invisible Cities', 1972);

select a.name, b.title
from public.books b
join public.authors a on a.id = b.author_id
order by b.published;
```

```text
       name        |           title
-------------------+---------------------------
 Ursula K. Le Guin | The Left Hand of Darkness
 Italo Calvino     | Invisible Cities
 Ursula K. Le Guin | The Dispossessed
(3 rows)
```

You see the rows although RLS is on, because you are connected as `postgres`, which bypasses RLS.

## Step 6: Find the tables in the dashboard

Open **Table Editor** and select `books`. Then open **SQL Editor** and run the same query. The dashboard is another client of the same database.

## What you learned

- A Supabase project is a real PostgreSQL database that you can use with `psql`.
- Tables in `public` can be reached from the web. Turn RLS on for every table, as you create it.
- `postgres` bypasses RLS, so a query in `psql` or the SQL Editor doesn't show what an app would see.

## Exercise

Add a `reviews` table that refers to `books`, with a rating from 1 to 5 that a check constraint enforces. Turn RLS on. Which `psql` command shows whether RLS is on for a table?

## Next steps

- Next tutorial: [Follow a request to the database](follow-a-request.md)
- All tutorials for this stage: [Stage 1: Platform basics](README.md#stage-1-platform-basics)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-1-platform-basics), stage 1

## Sources

- [Tables and data](https://supabase.com/docs/guides/database/tables)
- [Connect to your database](https://supabase.com/docs/guides/database/connecting-to-postgres)
- [Free project pausing](https://supabase.com/docs/guides/platform/free-project-pausing)
