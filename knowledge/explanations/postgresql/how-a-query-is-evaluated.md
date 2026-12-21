---
description: In which order PostgreSQL 18 evaluates the parts of a query, and how NULL and joins change the result.
owner: Claude
status: draft
level: beginner
topics: [postgresql]
last_reviewed:
---

# How PostgreSQL evaluates a query

SQL isn't evaluated in the order in which you write it. Once you know the real order, you can explain most confusing errors, and most results that look right but aren't.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## The order

You write `SELECT` first. In meaning, it comes almost last:

```mermaid
flowchart LR
    A[1. FROM and JOIN] --> B[2. WHERE] --> C[3. GROUP BY] --> D[4. HAVING] --> E[5. SELECT] --> F[6. ORDER BY] --> G[7. LIMIT]
```

Think of rows on an assembly line:

| Step | What happens to the rows |
|---|---|
| `FROM`, `JOIN` | Tables are combined into one large set of rows |
| `WHERE` | Single rows are removed |
| `GROUP BY` | Rows are collected into groups. From here on, one row is one group. |
| `HAVING` | Whole groups are removed |
| `SELECT` | Columns are calculated and named |
| `ORDER BY` | The result is sorted |
| `LIMIT` | Only the first rows are kept |

This explains several rules at once:

- **You can't use a column name from `SELECT` in `WHERE`.** The name doesn't exist yet. You can use it in `ORDER BY`, which comes later.
- **You can't write `WHERE count(*) > 1`.** There are no groups yet. Use `HAVING`.
- **`must appear in the GROUP BY clause`.** After grouping, a member with two loans has two book numbers but only one row. PostgreSQL can't guess which one you want.
- **`LIMIT` without `ORDER BY` returns any rows.** Nothing sorted them.

This is the order of the **meaning**. PostgreSQL is free to do the work differently, for example to use an index instead of reading everything, as long as the result is the same. The plan it chooses is what `EXPLAIN` shows.

## NULL means "I don't know"

`NULL` isn't zero, and isn't an empty text. It means that the value is unknown. So comparisons with it have a third answer, next to true and false:

| Question | Answer |
|---|---|
| Is 5 equal to 5? | True |
| Is 5 equal to an unknown number? | Unknown |
| Is one unknown number equal to another? | Unknown |

`WHERE` keeps only the rows for which the answer is **true**. Unknown isn't true, so the row goes, silently. From this follows:

- `= NULL` never finds anything. Use `IS NULL`.
- `WHERE country <> 'ID'` also drops the rows without a country. If you want them, write `country IS DISTINCT FROM 'ID'`.
- `NOT IN` with a list that contains one `NULL` returns nothing at all. Use `NOT EXISTS`.
- `sum` and `avg` ignore `NULL`. So `avg(rating)` is the average of those who answered, not of everyone.

## What a join really does

A join compares rows of two tables, and keeps the pairs that match. Two effects surprise people.

**Rows disappear.** An author without books has no pair, so a plain `JOIN` drops the author. `LEFT JOIN` keeps every row of the left table, and fills the right side with `NULL`.

A condition on the right table in `WHERE` cancels this again:

```sql
SELECT a.name, b.title
FROM authors AS a
LEFT JOIN books AS b ON b.author_id = a.author_id
WHERE b.price < 10;
```

For an author without books, `b.price` is `NULL`, the comparison is unknown, and the row is dropped. Put the condition into `ON` if you want to keep the author.

**Rows multiply.** An author with two books appears twice. If you then join the loans too, every book appears once for each loan. A `sum(b.price)` now counts the same book several times. When a total is too high, a join that multiplied the rows is the first suspect. Aggregate first, in a subquery, and join after that.

## How to check a query

1. Start with only `FROM` and the joins, and count the rows. Is that what you expect?
2. Add `WHERE`, and count again.
3. Then add grouping.
4. Test with difficult rows: an author without books, a loan without a return date.

A query that gives no error isn't yet a correct query.

## Related

- Try it: [Query data](../../tutorials/postgresql/query-data.md)
- Look up the syntax: [SQL statements](../../references/postgresql/sql-statements.md)
- See how rows are read and changed: [Row versions and vacuum](mvcc-and-vacuum.md) (intermediate)

## Sources

- [SELECT](https://www.postgresql.org/docs/18/sql-select.html)
- [Table expressions](https://www.postgresql.org/docs/18/queries-table-expressions.html)
- [Comparison functions and operators](https://www.postgresql.org/docs/18/functions-comparison.html)
