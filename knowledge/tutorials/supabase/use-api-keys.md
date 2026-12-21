---
description: Compare what a publishable key, a secret key, and a signed-in user's token can do in Supabase, and which PostgreSQL role each one leads to.
owner: Claude
status: draft
level: intermediate
topics: [supabase, security]
last_reviewed:
---

# Use API keys and user tokens

An API key says which **app** is calling. A user token says which **person**. In this tutorial you send the same request with each, and watch the database role change.

> **Status: draft.** Checked in December 2026 on a local Supabase (CLI 3.7.0, PostgreSQL 17.12): steps 1 to 4. Step 5 follows the Supabase documentation and has not been run.

## What you will have at the end

- A sign-in as Alice from the command line
- A table of which key leads to which role

Allow about 25 minutes.

## Prerequisites

- [Control what the Data API exposes](control-the-data-api.md)
- The function `whoami` and the users from stage 1

No cost.

## Step 1: Ask with each key

```bash
source ~/.supabase-learn.env
curl -s "$SUPABASE_URL/rest/v1/rpc/whoami" -H "apikey: $PUBLISHABLE_KEY"; echo
curl -s "$SUPABASE_URL/rest/v1/rpc/whoami" -H "apikey: $SECRET_KEY"; echo
```

```json
{"session_user" : "authenticator", "current_user" : "anon", "user_id" : null}
{"session_user" : "authenticator", "current_user" : "service_role", "user_id" : null}
```

## Step 2: Sign in as Alice

An app sends the email address and password to Auth, and gets an **access token** back. Do the same, with a small shell function:

```bash
sign_in() {
  curl -s -X POST "$SUPABASE_URL/auth/v1/token?grant_type=password" \
    -H "apikey: $PUBLISHABLE_KEY" -H "Content-Type: application/json" \
    -d "{\"email\": \"$1@example.com\", \"password\": \"learn-$1-2026\"}" | jq -r .access_token
}
ALICE=$(sign_in alice)
```

Send the token in the `Authorization` header, together with the publishable key:

```bash
curl -s "$SUPABASE_URL/rest/v1/rpc/whoami" \
  -H "apikey: $PUBLISHABLE_KEY" -H "Authorization: Bearer $ALICE"
```

The role is now `authenticated`, and `user_id` is Alice's ID. `auth.uid()` returns this ID inside the database, which is what policies build on.

## Step 3: Look inside the token

The token is a **JWT**: three parts, separated by dots. The middle part is readable text, not a secret:

```bash
cut -d. -f2 <<<"$ALICE" | tr '_-' '/+' | base64 -d 2>/dev/null | jq '{sub, role, email, exp}'
```

```json
{
  "sub": "ecf84d87-85fb-4f21-bc7a-2893846b9aa1",
  "role": "authenticated",
  "email": "alice@example.com",
  "exp": 1797829251
}
```

`sub` is the user ID, and `role` is the database role. `exp` is the time it expires, one hour after sign-in. Anyone can read a token, but nobody can change it without breaking its signature. If a later request fails because the token expired, run `sign_in` again.

## Step 4: Compare

| You send | Database role | RLS | Where it may be |
|---|---|---|---|
| Publishable key | `anon` | Applies | Anywhere, also in a web page |
| Publishable key and user token | `authenticated` | Applies | The user's own device |
| Secret key | `service_role` | **Bypassed** | Your servers only |

A secret key skips policies, but still needs grants. You closed the defaults in the previous tutorial, so a server that reads a new table with a secret key needs `grant select ... to service_role`.

> **Old keys.** Many projects and guides still use the older `anon` and `service_role` keys, which are long and start with `eyJ`. Supabase plans to deprecate them in early 2027. Use publishable and secret keys in new work.

## Step 5: Practice for a leak

If a secret key ends up in Git, removing the commit isn't enough. Practice the right reaction now, while nothing is at stake:

1. In **Settings > API Keys**, create a second secret key with a name, such as `learn-2`.
2. Put the new key in `~/.supabase-learn.env`, run `source` again, and repeat step 1.
3. Delete the old key, and check that a request with it fails.

## What you learned

- API keys identify apps. Tokens identify users.
- The publishable key is public. All protection must come from grants and policies.
- A leaked secret key must be replaced: create a new one, move to it, and delete the old one.

## Exercise

Search your own repositories for `sb_secret_` and for `service_role`. Where should a server keep its secret key instead?

## Next steps

- Next tutorial: [Protect rows with policies](protect-rows-with-rls.md)
- All tutorials for this stage: [Stage 2: Data API and row level security](README.md#stage-2-data-api-and-row-level-security)
- Learning path: [Supabase](../../../learning-paths/supabase.md#stage-2-data-api-and-row-level-security), stage 2

## Sources

- [API keys](https://supabase.com/docs/guides/getting-started/api-keys)
- [Rotate a leaked API key](https://supabase.com/docs/guides/security/rotate-leaked-api-keys)
