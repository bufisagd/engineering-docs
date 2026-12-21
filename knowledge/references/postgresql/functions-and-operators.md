---
description: Operators and functions for numbers, text, dates, NULL, and aggregates in PostgreSQL 18, with results.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# Functions and operators

**Scope:** the most used operators and functions in PostgreSQL 18, each with its result. For a lesson, see [Use functions and operators](../../tutorials/postgresql/use-functions-and-operators.md).

> **Status: draft.** All results were tested in December 2026 on PostgreSQL 18.7.

## Comparison and logic

| Expression | Meaning |
|---|---|
| `=`, `<>`, `<`, `<=`, `>`, `>=` | Compare. The result is null if one side is null. |
| `a IS NULL`, `a IS NOT NULL` | Test for null |
| `a IS DISTINCT FROM b` | Like `<>`, but treats null as a normal value |
| `a BETWEEN 1 AND 5` | From 1 to 5, **both included** |
| `a IN (1, 2, 3)` | One of these |
| `AND`, `OR`, `NOT` | `AND` binds stronger than `OR`. Use brackets. |

## NULL

| Expression | Result |
|---|---|
| `coalesce(NULL, 'none')` | `none`, the first value that isn't null |
| `nullif(0, 0)` | null. Useful against division by zero: `a / nullif(b, 0)` |
| `'a' \|\| NULL` | null |
| `concat('a', NULL)` | `a` |

## Numbers

| Expression | Result |
|---|---|
| `7 / 2` | `3`, because both are whole numbers |
| `7 / 2.0` | `3.5000000000000000` |
| `7 % 2` | `1`, the remainder |
| `round(3.14159, 2)` | `3.14` |
| `ceil(3.2)`, `floor(3.8)` | `4`, `3` |
| `abs(-5)` | `5` |
| `greatest(1, 5, 3)`, `least(1, 5, 3)` | `5`, `1` |

## Text

| Expression | Result |
|---|---|
| `'Post' \|\| 'greSQL'` | `PostgreSQL` |
| `length('data')` | `4` |
| `upper('ab')`, `lower('AB')` | `AB`, `ab` |
| `trim('  x  ')` | `x` |
| `left('database', 4)`, `right('database', 4)` | `data`, `base` |
| `substring('database' FROM 5 FOR 2)` | `ba` |
| `replace('a-b', '-', '_')` | `a_b` |
| `split_part('a,b,c', ',', 2)` | `b` |
| `format('%s has %s', 'Dewi', 2)` | `Dewi has 2` |
| `lpad('7', 3, '0')` | `007` |

| Search | Meaning |
|---|---|
| `title LIKE 'The%'` | Begins with `The`. `%` is any text, `_` is one character. |
| `title ILIKE '%sea%'` | Contains `sea`, in any case |
| `title ~ '^[0-9]+$'` | Matches a regular expression: only digits |

## Dates and times

| Expression | Result |
|---|---|
| `now()` | The start of the current transaction, with time zone |
| `clock_timestamp()` | The real time, at this moment |
| `current_date` | Today |
| `date '2026-01-31' + 1` | `2026-02-01` |
| `date '2026-01-31' + interval '1 month'` | `2026-02-28 00:00:00` |
| `date '2026-03-01' - date '2026-02-01'` | `28`, in days |
| `date_trunc('month', timestamp '2026-05-17 10:30')` | `2026-05-01 00:00:00` |
| `extract(year FROM date '2026-05-17')` | `2026` |
| `extract(isodow FROM date '2026-05-17')` | `7`, Sunday. Monday is `1`. |
| `to_char(date '2026-05-17', 'DD Mon YYYY')` | `17 May 2026` |
| `age(date '2026-05-17', date '2024-03-10')` | `2 years 2 mons 7 days` |
| `ts AT TIME ZONE 'Asia/Jakarta'` | A `timestamptz` as local time in Jakarta |

To select a whole month, use a range. It includes the last evening, and can use an index:

```sql
WHERE created_at >= '2026-05-01' AND created_at < '2026-06-01'
```

## Aggregates

| Function | Returns |
|---|---|
| `count(*)` | Number of rows |
| `count(x)` | Number of rows where `x` isn't null |
| `count(DISTINCT x)` | Number of different values |
| `sum(x)`, `avg(x)`, `min(x)`, `max(x)` | Ignore null. For no rows, the result is **null**, not `0`. |
| `string_agg(x, ', ' ORDER BY x)` | One text from many rows |
| `array_agg(x)` | An array from many rows |
| `count(*) FILTER (WHERE x > 5)` | Counts only some rows |
| `bool_and(x)`, `bool_or(x)` | True if all are true, or if one is |

## Window functions

They calculate across rows, but keep every row:

| Function | Returns |
|---|---|
| `row_number() OVER (ORDER BY price DESC)` | 1, 2, 3, 4 |
| `rank() OVER (ORDER BY price DESC)` | Equal values share a number: 1, 2, 2, 4 |
| `sum(price) OVER (PARTITION BY author_id)` | Total for each author, on every row |
| `lag(price) OVER (ORDER BY published)` | Value of the previous row |

## Conditions and conversion

| Expression | Result |
|---|---|
| `CASE WHEN price < 10 THEN 'low' ELSE 'high' END` | Chooses a value |
| `'42'::int`, `CAST('42' AS int)` | `42`, two ways to convert |
| `'abc'::int` | Error `invalid input syntax for type integer` |
| `generate_series(1, 3)` | Three rows: 1, 2, 3 |

## JSON

| Expression | Result |
|---|---|
| `'{"a": {"b": 1}}'::jsonb -> 'a'` | `{"b": 1}`, as JSON |
| `'{"a": "x"}'::jsonb ->> 'a'` | `x`, as text |
| `'{"a": {"b": 1}}'::jsonb #>> '{a,b}'` | `1`, by path |
| `'{"a": 1}'::jsonb @> '{"a": 1}'` | `true`, contains |

## Functions for DBAs

| Function | Returns |
|---|---|
| `version()` | Version of the server |
| `current_user`, `current_database()` | Who and where you are |
| `pg_size_pretty(pg_database_size('shop'))` | Size of a database |
| `pg_size_pretty(pg_total_relation_size('orders'))` | Size of a table with its indexes |
| `pg_postmaster_start_time()` | When the server started |
| `pg_reload_conf()` | Reads the configuration again |
| `pg_cancel_backend(pid)` | Cancels the query of a session |
| `pg_terminate_backend(pid)` | Ends a session |

## Sources

- [Functions and operators](https://www.postgresql.org/docs/18/functions.html)
- [String](https://www.postgresql.org/docs/18/functions-string.html), [Date and time](https://www.postgresql.org/docs/18/functions-datetime.html), [Aggregates](https://www.postgresql.org/docs/18/functions-aggregate.html), [JSON](https://www.postgresql.org/docs/18/functions-json.html)
