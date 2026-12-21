---
description: See how a table without row level security leaks through the Supabase Data API, revoke its grants, and stop new tables from being exposed automatically.
owner: Claude
status: draft
level: intermediate
topics: [supabase, postgresql, security]
last_reviewed:
---

# Control what the Data API exposes

A table in the `public` schema can be one web request away from the whole world. In this tutorial you leak a table with invented data, close the leak, and change the defaults so that new tables start closed.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all SQL and requests. They have not been run on a hosted project.

## What you will have at the end

- A leak that you made, saw, and closed
- Default privileges that expose nothing without an explicit grant

Allow about 30 minutes.

## Prerequisites

- The [stage 1 tutorials](README.md#stage-1-platform-basics)

No cost.

## Step 1: Check the default privileges

```bash
source ~/.supabase-learn.env
psql "$DB_URL"
```

```sql
select
  case d.defaclobjtype when 'r' then 'tables' when 'S' then 'sequences' when 'f' then 'functions' end as object_type,
  a.grantee::regrole as role,
  string_agg(a.privilege_type, ', ' order by a.privilege_type) as privileges
from pg_default_acl d
cross join lateral aclexplode(d.defaclacl) a
where d.defaclrole = 'postgres'::regrole
  and d.defaclnamespace = 'public'::regnamespace
  and a.grantee in ('anon'::regrole, 'authenticated'::regrole, 'service_role'::regrole)
group by 1, 2
order by 1, 2;
```

If you see rows such as `tables | anon | DELETE, INSERT, ..., SELECT, ...`, every new table in `public` is open to the web roles. If you see no rows, or no `SELECT` for tables, your project already starts closed. This depends on when the project was created and on its settings: Supabase is moving the default from open to closed. **Check it in every project you take over.**

## Step 2: Leak a table

Create a table and forget RLS. The data is invented:

```sql
create table public.salaries (
  id bigint generated always as identity primary key,
  person text not null,
  amount int not null
);
insert into public.salaries (person, amount) values ('Test Person A', 1000), ('Test Person B', 2000);
grant select on table public.salaries to anon;  -- already there if your defaults are open
```

Now be the attacker. You need only the publishable key, which every visitor of a web page can read:

```bash
curl -s "$SUPABASE_URL/rest/v1/salaries" -H "apikey: $PUBLISHABLE_KEY"
```

```json
[{"id":1,"person":"Test Person A","amount":1000},
 {"id":2,"person":"Test Person B","amount":2000}]
```

## Step 3: Close it

```sql
revoke all on table public.salaries from anon, authenticated;
```

The same request now fails:

```json
{"code":"42501","details":null,"hint":"Grant the required privileges to the current role with: GRANT SELECT ON public.salaries TO anon;","message":"permission denied for table salaries"}
```

> Read the hint with care. It tells you how to make the error go away, not whether you should.

## Step 4: Make new tables start closed

```sql
alter default privileges for role postgres in schema public
  revoke all on tables from anon, authenticated, service_role;
alter default privileges for role postgres in schema public
  revoke all on sequences from anon, authenticated, service_role;
alter default privileges for role postgres in schema public
  revoke all on functions from anon, authenticated, service_role;
alter default privileges for role postgres
  revoke execute on functions from public;
```

The last line is needed because PostgreSQL lets everyone run every new function. It applies to all schemas, so from now on grant `execute` on each function that a policy or an app uses.

Default privileges affect only **new** objects. Tables that already exist keep their grants.

## Step 5: Prove it

```sql
create table public.scratch (id int);
\dp public.scratch
```

The **Access privileges** column is empty, so only the owner can use the table. Clean up:

```sql
drop table public.scratch, public.salaries;
```

## Two more ways to limit the API

- **Expose another schema.** Put only what the app needs in a schema such as `api`, and keep the tables elsewhere.
- **Turn the Data API off** if no app uses it, in **Integrations > Data API**.

## What you learned

- A grant to `anon` without RLS means public data.
- Default privileges decide whether new tables start open. Set them to closed.
- Error `42501` means a missing grant. Decide whether access is right before you add one.

## Exercise

Write a query on `pg_class` that lists every table in `public` with RLS turned off (`relrowsecurity`). Run it on your project. The result should be empty.

## Next steps

- Next tutorial: [Use API keys and user tokens](use-api-keys.md)
- All tutorials for this stage: [Stage 2: Data API and row level security](README.md#stage-2-data-api-and-row-level-security)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-2-data-api-and-row-level-security), stage 2

## Sources

- [Securing your API](https://supabase.com/docs/guides/api/securing-your-api)
- [Using custom schemas](https://supabase.com/docs/guides/api/using-custom-schemas)
- [PostgreSQL: ALTER DEFAULT PRIVILEGES](https://www.postgresql.org/docs/current/sql-alterdefaultprivileges.html)
