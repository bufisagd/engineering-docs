---
description: Work with text, numbers, dates, and JSON in PostgreSQL 18, and avoid the surprises of each.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# Use functions and operators

PostgreSQL has hundreds of functions, and nobody knows them all. In this tutorial you use the most common ones for text, numbers, dates, and JSON. Each type has one surprise, and you meet it here instead of in production.

> **Status: draft.** All SQL was run in December 2026 on PostgreSQL 18.7, on Ubuntu. The full sequence has not yet been run on RHEL.

## What you will have at the end

- A report of late books
- Queries that read values out of JSON

Allow about 40 minutes.

## Prerequisites

- [Query data](query-data.md), with the loans you added there

## Step 1: Work with text

```bash
psql -h localhost -U shop_user -d shop
```

```sql
SELECT upper(title), length(title) FROM books WHERE title = 'Mort';
SELECT split_part(name, ' ', 1) AS first_name FROM authors ORDER BY name;
SELECT title FROM books WHERE title ILIKE '%the%';
```

`ILIKE` searches a pattern and ignores upper and lower case. `%` stands for any text. Only "The Dispossessed" matches.

**The surprise:** `||` joins text, but one `NULL` makes the whole result `NULL`:

```sql
SELECT 'Loan of ' || NULL              AS joined,
       concat('Loan of ', NULL)        AS concat,
       coalesce(NULL, 'nobody')        AS coalesce;
```

`joined` is empty. `concat` ignores `NULL`, and `coalesce` returns the first value that isn't `NULL`, so it is the usual way to show a default.

## Step 2: Work with numbers

```sql
SELECT 7 / 2 AS a, 7 / 2.0 AS b, 7 % 2 AS c, round(avg(price), 2) AS average FROM books;
```

**The surprise:** `7 / 2` is `3`. If both numbers are integers, the result is an integer too, and the rest is cut off. A percentage such as `returned / total` therefore becomes `0`. Make one side a decimal: `returned::numeric / total`.

Use `numeric` for money. `real` and `double precision` are faster, but can't store most decimals exactly.

## Step 3: Work with dates

```sql
SELECT date '2026-12-21' - date '2026-12-05' AS days,
       date '2026-12-05' + 14                AS due,
       date '2026-01-31' + interval '1 month' AS next_month;
```

```text
 days |    due     |     next_month
------+------------+---------------------
   16 | 2026-12-19 | 2026-02-28 00:00:00
(1 row)
```

A date plus a number adds days. One month after 31 January is 28 February.

Books are due after 14 days. Which ones are late? The query uses a fixed "today", so that your result matches. In real work, use `current_date`:

```sql
SELECT b.title, l.member,
       l.loaned_on + 14                         AS due,
       date '2026-12-21' - (l.loaned_on + 14)   AS days_late
FROM loans AS l
JOIN books AS b USING (book_id)
WHERE l.returned_on IS NULL
ORDER BY due;
```

```text
        title         | member |    due     | days_late
----------------------+--------+------------+-----------
 Kindred              | Budi   | 2026-12-15 |         6
 A Wizard of Earthsea | Citra  | 2026-12-19 |         2
(2 rows)
```

Count the loans of each month. `date_trunc` cuts a date down to the start of the month:

```sql
SELECT date_trunc('month', loaned_on)::date AS month, count(*)
FROM loans GROUP BY month ORDER BY month;
```

**The surprise:** a point in time depends on the time zone in which you show it.

```sql
SELECT timestamptz '2026-12-21 09:00+07' AT TIME ZONE 'UTC' AS utc;
SHOW timezone;
```

Nine o'clock in Jakarta is two o'clock in UTC. Use the type `timestamptz` for points in time. PostgreSQL then converts correctly for each session.

## Step 4: Read JSON

The column `details` has the type `jsonb`. `->` returns JSON, and `->>` returns text:

```sql
SELECT title, details ->> 'language' AS language, details -> 'tags' AS tags
FROM books ORDER BY title;
```

Kindred has no tags, so the result is `NULL`, not an error. Find the fantasy books with `@>`, which means "contains":

```sql
SELECT title FROM books WHERE details @> '{"tags": ["fantasy"]}' ORDER BY title;
```

Turn a list into rows, and count:

```sql
SELECT tag, count(*)
FROM books, jsonb_array_elements_text(details -> 'tags') AS tag
GROUP BY tag
ORDER BY count(*) DESC, tag;
```

```text
       tag       | count
-----------------+-------
 fantasy         |     3
 humour          |     2
 classic         |     1
 science fiction |     1
(4 rows)
```

Add a value, then compare it with a number:

```sql
UPDATE books SET details = details || '{"pages": 243}' WHERE title = 'Mort';
SELECT title FROM books WHERE details ->> 'pages' > 100;
```

```text
ERROR:  operator does not exist: text > integer
```

**The surprise:** `->>` always returns text. Convert it with a **cast**, written `::`:

```sql
SELECT title FROM books WHERE (details ->> 'pages')::integer > 100;
```

JSON is useful for values that differ from row to row. If you often filter on a value, or need a constraint on it, make it a normal column.

## Step 5: Decide, and count with a filter

```sql
SELECT title,
       CASE WHEN price < 9  THEN 'cheap'
            WHEN price < 12 THEN 'normal'
            ELSE 'expensive'
       END AS class
FROM books ORDER BY price;

SELECT count(*) AS all_loans,
       count(*) FILTER (WHERE returned_on IS NULL) AS still_out
FROM loans;
```

`CASE` uses the first condition that is true. The second query shows 5 loans, of which 2 are still out.

## Step 6: Find a function yourself

`psql` can search. `\df` lists functions, and `*` stands for any text:

```text
\df *trunc*
\df+ date_trunc
```

The [manual](https://www.postgresql.org/docs/18/functions.html) has one page for each type, with an example for nearly every function.

## What you learned

- `NULL` spreads through `||`, and integers divide to integers.
- Use `numeric` for money, and `timestamptz` for points in time.
- `->>` returns text, so cast it before you compare numbers.

## Exercise

Write one query with a line for each open loan, such as `Budi must return "Kindred" (6 days late)`. Use `format()`. Then show what percentage of all loans is still out, with one decimal. The answer is 40.0.

## Next steps

- Next tutorial: [Control access with roles](control-access-with-roles.md)
- Look up a function: [Functions and operators](../../references/postgresql/functions-and-operators.md)
- All tutorials for this stage: [Stage 2: PostgreSQL basics](README.md#stage-2-postgresql-basics)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics), stage 2

## Sources

- [String functions](https://www.postgresql.org/docs/18/functions-string.html), [Date and time functions](https://www.postgresql.org/docs/18/functions-datetime.html)
- [JSON functions](https://www.postgresql.org/docs/18/functions-json.html), [Aggregate functions](https://www.postgresql.org/docs/18/functions-aggregate.html)
