---
description: Inspect the roles that Supabase creates in PostgreSQL 17, and try the superuser tasks that are not available on the platform.
owner: Claude
status: draft
level: beginner
topics: [supabase, postgresql, security]
last_reviewed:
---

# Explore roles and limits

Every Supabase project starts with the same set of database roles. In this tutorial you find out what each one may do, and where your own `postgres` role stops, because on Supabase it isn't a superuser.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all SQL. A hosted project may show small differences.

## What you will have at the end

- An overview of the built-in roles
- A list of superuser tasks that fail, and what to do instead

Allow about 25 minutes.

## Prerequisites

- [Follow a request to the database](follow-a-request.md)

No cost.

## Step 1: List the roles

```bash
source ~/.supabase-learn.env
psql "$DB_URL"
```

```sql
select rolname, rolsuper, rolbypassrls, rolcanlogin
from pg_roles
where rolname in ('postgres', 'anon', 'authenticated', 'service_role',
                  'authenticator', 'supabase_admin')
order by rolname;
```

```text
    rolname     | rolsuper | rolbypassrls | rolcanlogin
----------------+----------+--------------+-------------
 anon           | f        | f            | f
 authenticated  | f        | f            | f
 authenticator  | f        | f            | t
 postgres       | f        | t            | t
 service_role   | f        | t            | f
 supabase_admin | t        | t            | t
(6 rows)
```

| Role | Used for |
|---|---|
| `anon` | API requests without a signed-in user |
| `authenticated` | API requests with a signed-in user |
| `service_role` | API requests with a secret key. Bypasses RLS. |
| `authenticator` | The login that PostgREST uses |
| `postgres` | You: `psql`, the SQL Editor, and migrations. Bypasses RLS. |
| `supabase_admin` | Supabase itself. The only superuser here, and not for you. |

## Step 2: See how a request changes role

```sql
select g.rolname as can_become
from pg_auth_members m
join pg_roles r on r.oid = m.member
join pg_roles g on g.oid = m.roleid
where r.rolname = 'authenticator';
```

The answer is `anon`, `authenticated`, and `service_role`. These three are the only roles an API request can use, unless you add your own.

## Step 3: Try superuser tasks

Run each line and note the error:

```sql
alter role postgres superuser;
copy public.books from program 'echo';
select pg_read_file('postgresql.conf');
alter system set work_mem = '8MB';
alter table auth.users add column nickname text;
create extension file_fdw;
```

All six fail. What you do instead:

| On your own server | On Supabase |
|---|---|
| Edit `postgresql.conf`, or `alter system` | `alter role ... set` or `alter database ... set` for many settings. The CLI for some others. |
| Edit `pg_hba.conf` | Network restrictions and SSL enforcement in the dashboard |
| Read files on the server | `\copy` in `psql`, which uses files on your computer |
| Add columns to `auth.users` | Your own table in `public` that refers to `auth.users (id)` |
| Install any extension | Choose from the extensions that Supabase offers |

## Step 4: Do what you are allowed to do

Changing a setting for a role works:

```sql
alter role postgres set work_mem = '8MB';
alter role postgres reset work_mem;
```

So does creating a role for a tool that only reads. Choose your own password:

```sql
create role report_reader login password 'choose-a-long-password';
grant usage on schema public to report_reader;
grant select on table public.books to report_reader;
```

Test it without a second login:

```sql
grant report_reader to postgres;
set role report_reader;
select count(*) from public.books;
reset role;
```

The count is `0`, although there are three books. RLS applies to `report_reader` too, and the policies allow only `anon` and `authenticated`. Add a policy if the tool should see the rows.

Clean up:

```sql
revoke select on table public.books from report_reader;
revoke usage on schema public from report_reader;
drop role report_reader;
```

## What you learned

- `anon`, `authenticated`, and `service_role` are the roles behind API requests.
- `postgres` is powerful but not a superuser. Supabase manages the server, and the `auth` and `storage` schemas.
- RLS applies to every role without `BYPASSRLS`, including the roles you create.

## Exercise

Which two roles in the list above must never be reachable from a web page, and why? Check `rolbypassrls`.

## Next steps

- Next tutorial: [Try the other services](try-the-other-services.md)
- All tutorials for this stage: [Stage 1: Platform basics](README.md#stage-1-platform-basics)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-1-platform-basics), stage 1

## Sources

- [Postgres roles](https://supabase.com/docs/guides/database/postgres/roles)
- [Superuser access](https://supabase.com/docs/guides/database/postgres/roles-superuser)
