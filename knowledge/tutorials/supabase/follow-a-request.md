---
description: Send requests through the Supabase Data API with curl, and use a small SQL function to see how the API key decides the PostgreSQL role.
owner: Claude
status: draft
level: beginner
topics: [supabase, postgresql, architecture]
last_reviewed:
---

# Follow a request to the database

A web page can't speak the PostgreSQL protocol, so Supabase puts a web API in front of the database. In this tutorial you send a request with `curl`, and follow it from the web to a table.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): all SQL and requests. They have not been run on a hosted project.

## What you will have at the end

- A table you can read with a web request
- A function, `whoami`, that shows the role of any request
- The information you need to draw the request path

Allow about 30 minutes.

## Prerequisites

- [Create a project and tables](create-a-project-and-tables.md)

No cost.

## The path of a request

```text
web page or curl
   |  HTTPS, with an API key
API gateway            checks the key
   |
PostgREST              turns the web request into one SQL statement
   |  logs in as "authenticator", then switches role
PostgreSQL             checks grants, then RLS policies
   |
table
```

**PostgREST** is the service behind the **Data API**. The gateway also sends requests to the other services: Auth, Storage, Realtime, and Edge Functions.

## Step 1: Get the publishable key

In the dashboard, open **Settings > API Keys** and copy the **publishable key**. It starts with `sb_publishable_`. Add it to `~/.supabase-learn.env`:

```bash
export PUBLISHABLE_KEY='sb_publishable_...'
```

This key is safe to show in a web page. It says which app is calling, not which user.

## Step 2: Send a first request

```bash
source ~/.supabase-learn.env
curl -s "$SUPABASE_URL/rest/v1/books?select=title,published" -H "apikey: $PUBLISHABLE_KEY"
```

You get either `[]` or an error with code `42501`, `permission denied`. Both mean the same for your data: nothing got out.

| Answer | Cause |
|---|---|
| `42501` | The role has no **grant** on the table |
| `[]` | The role has a grant, but no **policy** allows any row |

## Step 3: Allow reading

In `psql`, give the web roles both a grant and a policy:

```sql
grant select on table public.authors, public.books to anon, authenticated;

create policy "Anyone can read books" on public.books
  for select to anon, authenticated using (true);
create policy "Anyone can read authors" on public.authors
  for select to anon, authenticated using (true);
```

Send the request again. This time it returns the three books.

## Step 4: Let the URL do more

PostgREST turns the URL into SQL. Because `books` has a foreign key to `authors`, it can join them:

```bash
curl -s "$SUPABASE_URL/rest/v1/books?select=title,authors(name)&published=lt.1973&order=published" \
  -H "apikey: $PUBLISHABLE_KEY"
```

```json
[{"title":"The Left Hand of Darkness","authors":{"name": "Ursula K. Le Guin"}},
 {"title":"Invisible Cities","authors":{"name": "Italo Calvino"}}]
```

Now try to write:

```bash
curl -s -X POST "$SUPABASE_URL/rest/v1/books" \
  -H "apikey: $PUBLISHABLE_KEY" -H "Content-Type: application/json" \
  -d '{"author_id": 1, "title": "Not allowed"}'
```

PostgreSQL refuses with code `42501`, because you allowed only reading.

## Step 5: See the database role

Create a function that reports who is asking:

```sql
create function public.whoami() returns json
language sql stable set search_path = ''
as $$
  select json_build_object(
    'session_user', session_user,
    'current_user', current_user,
    'user_id', auth.uid())
$$;

grant execute on function public.whoami() to anon, authenticated, service_role;
```

Functions are available under `/rpc/`:

```bash
curl -s "$SUPABASE_URL/rest/v1/rpc/whoami" -H "apikey: $PUBLISHABLE_KEY"
```

```json
{"session_user" : "authenticator", "current_user" : "anon", "user_id" : null}
```

PostgREST logged in as `authenticator`, then became `anon`, the role for people who are not signed in. If the API can't find the function yet, wait a few seconds: PostgREST needs a moment to notice schema changes.

## What you learned

- A request passes the gateway and PostgREST, and becomes one SQL statement.
- PostgREST logs in as `authenticator` and switches to the role that fits the request.
- PostgreSQL checks grants first, then RLS policies. Either one can stop a request.

## Exercise

Draw the path from a web page to the `books` table. Mark where the API key is checked, where the role changes, and where a row can be refused. You need this drawing for the stage's practice task.

## Next steps

- Next tutorial: [Explore roles and limits](explore-roles-and-limits.md)
- All tutorials for this stage: [Stage 1: Platform basics](README.md#stage-1-platform-basics)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-1-platform-basics), stage 1

## Sources

- [Architecture](https://supabase.com/docs/guides/getting-started/architecture)
- [Data REST API](https://supabase.com/docs/guides/api)
- [API keys](https://supabase.com/docs/guides/getting-started/api-keys)
