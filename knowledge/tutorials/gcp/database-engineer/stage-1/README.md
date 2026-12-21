# Google Cloud for database engineers, stage 1: Your first managed database

These tutorials teach the topics of [stage 1 of the Google Cloud for database engineers learning path](../../../../../learning-paths/gcp-database-engineer.md#stage-1-your-first-managed-database), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [Google Cloud foundations tutorials](../../README.md#foundations), or equal experience. You need the dev project, `gcloud`, and Secret Manager.
- `psql` on your computer (`sudo apt-get install -y postgresql-client`), or Cloud Shell, which has it
- Experience with PostgreSQL on your own server. The tutorials compare the two.

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Create a Cloud SQL instance](create-a-cloud-sql-instance.md) | Cloud SQL, Create, Editions | 40 min | Create a small PostgreSQL instance, connect with `psql`, and see what Google runs for you |
| 2 | [Change database flags](change-database-flags.md) | Settings | 25 min | Change PostgreSQL settings with flags, and see which ones restart the instance |
| 3 | [Manage users and roles](manage-users-and-roles.md) | Roles | 30 min | Create users, see what `cloudsqlsuperuser` can't do, and build least-privilege roles |
| 4 | [Install extensions](install-extensions.md) | Extensions | 25 min | List, install, and turn on extensions, including ones that need a flag |

## When you finish

- Keep the instance `learn-pg`. Stages 2 to 4 use it.
- Stop it when you are not working on it, as tutorial 1 explains. A running instance costs about 1 US dollar a day.
- Do the stage's practice task in the learning path, and show the result to your mentor.

## Related

- [All Google Cloud tutorials](../../README.md)
