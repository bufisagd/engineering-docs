# Supabase, stage 2: Data API and row level security

These tutorials teach the topics of [stage 2 of the Supabase learning path](../../../../learning-paths/supabase.md#stage-2-data-api-and-row-level-security), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 1 tutorials](../stage-1/README.md), with the project, the users `alice` and `bob`, and the file `~/.supabase-learn.env`

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Control what the Data API exposes](control-the-data-api.md) | Data API | 30 min | Leak a table on purpose, close it, and stop new tables from being exposed |
| 2 | [Use API keys and user tokens](use-api-keys.md) | API keys | 25 min | Compare the publishable key, the secret key, and a user's token |
| 3 | [Protect rows with policies](protect-rows-with-rls.md) | Row level security | 45 min | Give each user their own notes, and try to break in as another user |
| 4 | [Check your work with the advisors](check-with-advisors.md) | Advisors | 25 min | Make three common mistakes, and let the security advisor find them |

## When you finish

- Do the stage's practice task in the learning path, and show your mentor that Bob can't read Alice's notes.
- Keep the project. [Stage 3](../stage-3/README.md) rebuilds the `notes` table from Git.

## Related

- [All Supabase tutorials](../README.md)
