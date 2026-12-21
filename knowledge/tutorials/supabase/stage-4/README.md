# Supabase, stage 4: Connections and performance

These tutorials teach the topics of [stage 4 of the Supabase learning path](../../../../learning-paths/supabase.md#stage-4-connections-and-performance), one topic at a time. Do them in order: each one uses what the one before it created.

## Before you start

- The [stage 3 tutorials](../stage-3/README.md), with the `notes-app` project running locally, and linked to the hosted project
- `pgbench`, which comes with the PostgreSQL server packages

## Tutorials

| Order | Tutorial | Topic in the path | Time | You will |
|---|---|---|---|---|
| 1 | [Choose a connection type](choose-a-connection.md) | Connection types | 35 min | Compare direct, session, and transaction connections, and see a setting leak |
| 2 | [Watch the connection limits](watch-connection-limits.md) | Connection limits | 30 min | Serve 60 clients with a handful of database connections, and find out who uses the rest |
| 3 | [Speed up queries with RLS](speed-up-rls-queries.md) | Slow queries | 40 min | Measure a policy on 100,000 rows, and make the query about 100 times faster |
| 4 | [Inspect the database](inspect-the-database.md) | Inspection | 35 min | Find bloat, a blocking session, and slow queries with the CLI |
| 5 | [Monitor with logs and metrics](monitor-with-logs-and-metrics.md) | Monitoring | 35 min | Follow an error through the logs, and read the metrics endpoint |
| 6 | [Use extensions](use-extensions.md) | Extensions | 30 min | Speed up a text search with `pg_trgm`, and let `index_advisor` suggest an index |

## When you finish

- Do the stage's practice task in the learning path. Show your mentor both plans, and say which connection type suits a web server, a serverless function, and `pg_dump`.
- Continue with [stage 5 of the learning path](../../../../learning-paths/supabase.md#stage-5-running-in-production). It has no tutorials: you learn it through its practice task and the final project.
- Finished with Supabase for now? Run `supabase stop`, and pause or delete the hosted project in **Settings > General**.

## Related

- [All Supabase tutorials](../README.md)
