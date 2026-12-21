---
description: Write SELECT, joins, aggregates, subqueries, and safe data changes in PostgreSQL 18.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# Query data

As a DBA you read more queries than you write, and you need to see quickly when one is wrong. In this tutorial you write the most common kinds, and meet three mistakes that give a wrong answer without an error.

> **Status: draft.** All SQL was run in December 2026 on PostgreSQL 18.7, on Ubuntu. The full sequence has not yet been run on RHEL.

## What you will have at the end

- Queries that filter, join, and summarize your library
- A safe habit for changing data

Allow about 45 minutes.

## Prerequisites

- [Create database objects](create-database-objects.md), with the schema `library`

## Step 1: Add some loans

```bash
psql -h localhost -U shop_user -d shop
```

```sql
INSERT INTO authors (name) VALUES ('Italo Calvino');

INSERT INTO loans (book_id, member, loaned_on, returned_on) VALUES
    (1, 'Ana',   '2026-11-02', '2026-11-16'),
    (3, 'Ana',   '2026-11-20', NULL),
    (3, 'Budi',  '2026-10-01', '2026-10-15'),
    (5, 'Budi',  '2026-12-01', NULL),
    (1, 'Citra', '2026-12-05', NULL);
```

If `authors` isn't found, set the search path as in step 3 of the last tutorial. Italo Calvino has no books yet, and that is important in step 4.

## Step 2: Filter and sort

```sql
SELECT title, price
FROM books
WHERE price < 10
ORDER BY price DESC;
```

```text
        title         | price
----------------------+-------
 A Wizard of Earthsea |  9.50
 Guards! Guards!      |  8.75
 Mort                 |  8.25
(3 rows)
```

Without `ORDER BY`, the order isn't defined. It can look right for months, and change after an update or a vacuum.

## Step 3: Meet NULL

`NULL` means "unknown". Which books are still out?

```sql
SELECT member, loaned_on FROM loans WHERE returned_on = NULL;
```

Zero rows, and no error. This is the **first silent mistake**. Nothing is equal to an unknown value, not even another `NULL`. Write `IS NULL`:

```sql
SELECT member, loaned_on FROM loans WHERE returned_on IS NULL ORDER BY loaned_on;
```

```text
 member | loaned_on
--------+------------
 Ana    | 2026-11-20
 Budi   | 2026-12-01
 Citra  | 2026-12-05
(3 rows)
```

## Step 4: Join tables

A **join** combines rows from two tables:

```sql
SELECT a.name, b.title
FROM authors AS a
JOIN books AS b ON b.author_id = a.author_id
ORDER BY a.name, b.title;
```

Five rows, and Italo Calvino isn't there. A plain `JOIN` keeps only the rows that have a partner. This is the **second silent mistake**: rows disappear, and nobody tells you. To keep every author, use `LEFT JOIN`:

```sql
SELECT a.name, b.title
FROM authors AS a
LEFT JOIN books AS b ON b.author_id = a.author_id
ORDER BY a.name, b.title;
```

```text
       name        |        title
-------------------+----------------------
 Italo Calvino     |
 Octavia E. Butler | Kindred
 Terry Pratchett   | Guards! Guards!
 Terry Pratchett   | Mort
 Ursula K. Le Guin | A Wizard of Earthsea
 Ursula K. Le Guin | The Dispossessed
(6 rows)
```

Calvino is there now, with `NULL` as the title.

## Step 5: Count and summarize

An **aggregate** makes one value from many rows. `GROUP BY` does this for each group:

```sql
SELECT a.name, count(*) AS wrong, count(b.book_id) AS books
FROM authors AS a
LEFT JOIN books AS b ON b.author_id = a.author_id
GROUP BY a.name
ORDER BY a.name;
```

```text
       name        | wrong | books
-------------------+-------+-------
 Italo Calvino     |     1 |     0
 Octavia E. Butler |     1 |     1
 Terry Pratchett   |     2 |     2
 Ursula K. Le Guin |     2 |     2
(4 rows)
```

The **third silent mistake**: `count(*)` counts rows, and the `LEFT JOIN` made one row for Calvino. `count(b.book_id)` counts only values that aren't `NULL`.

To filter groups, use `HAVING`. `WHERE` filters rows **before** they are grouped, and `HAVING` filters groups **after**:

```sql
SELECT member, count(*) AS loans, max(loaned_on) AS latest
FROM loans
GROUP BY member
HAVING count(*) > 1
ORDER BY member;
```

Ana and Budi each have two loans.

## Step 6: Use a query inside a query

Which books cost more than the average?

```sql
SELECT title, price
FROM books
WHERE price > (SELECT avg(price) FROM books)
ORDER BY title;
```

Which books has nobody borrowed?

```sql
SELECT title
FROM books AS b
WHERE NOT EXISTS (SELECT FROM loans AS l WHERE l.book_id = b.book_id)
ORDER BY title;
```

The answers are Kindred and The Dispossessed for the first, and Mort and The Dispossessed for the second.

`WITH` gives a subquery a name, so that a long query reads from top to bottom:

```sql
WITH open_loans AS (
    SELECT book_id, member FROM loans WHERE returned_on IS NULL
)
SELECT b.title, o.member
FROM open_loans AS o
JOIN books AS b USING (book_id)
ORDER BY b.title;
```

## Step 7: Change data without fear

`UPDATE` and `DELETE` without `WHERE` change **every** row. Make this a habit: open a transaction, change, look, then decide.

```sql
BEGIN;
UPDATE books SET price = price * 1.10 WHERE author_id = 2
RETURNING title, price;
```

```text
      title      | price
-----------------+-------
 Guards! Guards! |  9.63
 Mort            |  9.08
(2 rows)

UPDATE 2
```

`RETURNING` shows the changed rows, and `UPDATE 2` counts them. If the number surprises you, you can still go back:

```sql
ROLLBACK;
```

Ana brings the book back. This time, keep the change:

```sql
BEGIN;
UPDATE loans SET returned_on = '2026-12-20'
WHERE member = 'Ana' AND returned_on IS NULL
RETURNING *;
COMMIT;
```

Never leave a transaction open while you go for lunch. It holds locks, and others may have to wait for you.

## What you learned

- `= NULL` finds nothing. Use `IS NULL`.
- `JOIN` drops rows without a partner. `LEFT JOIN` keeps them, and then `count(*)` can mislead you.
- `BEGIN`, change, check the row count, then `COMMIT` or `ROLLBACK`.

## Exercise

Write one query that shows every book, with the number of times it was borrowed and the date of its last loan. Books that nobody borrowed must appear with `0`. Then do the basic, joins, and aggregates sections of [PostgreSQL Exercises](https://pgexercises.com/).

## Next steps

- Next tutorial: [Use functions and operators](use-functions-and-operators.md)
- Understand why the three mistakes happen: [How PostgreSQL evaluates a query](../../explanations/postgresql/how-a-query-is-evaluated.md)
- Look up the syntax: [SQL statements](../../references/postgresql/sql-statements.md)
- All tutorials for this stage: [Stage 2: PostgreSQL basics](README.md#stage-2-postgresql-basics)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-2-postgresql-basics), stage 2

## Sources

- [Table expressions: joins and grouping](https://www.postgresql.org/docs/18/queries-table-expressions.html)
- [SELECT](https://www.postgresql.org/docs/18/sql-select.html), [Data manipulation](https://www.postgresql.org/docs/18/dml.html)
