---
description: What ACID means in PostgreSQL 18, and how isolation levels decide what concurrent transactions see of each other.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, architecture]
last_reviewed:
---

# Transactions and isolation in PostgreSQL

A **transaction** is a group of changes that belong together. Moving money needs two updates, and a crash between them must not lose any. PostgreSQL makes four promises about every transaction, known as **ACID**.

> **Status: draft.** The behavior was checked on PostgreSQL 18.7. Not yet reviewed by a second person.

## The four promises

| Promise | Meaning | How PostgreSQL keeps it |
|---|---|---|
| **A**tomicity | All changes happen, or none | A rolled-back transaction leaves only row versions that nobody can see |
| **C**onsistency | Your rules hold after every transaction | Constraints. A rule that isn't declared can't be checked. |
| **I**solation | Transactions that run together don't disturb each other | Snapshots and locks. How strictly, you choose. |
| **D**urability | What was committed survives a crash | [The write-ahead log](wal-and-checkpoints.md) |

Every single statement is a transaction, even without `BEGIN`. So a failed `UPDATE` of a million rows changes none of them.

Three of the promises are fixed. Isolation is the one that you have to think about.

## What a transaction sees

A transaction never sees the uncommitted work of others. But may it see what others commit **while it runs**? The isolation level decides:

| Level | A new snapshot for | In plain words |
|---|---|---|
| Read Committed (default) | Every statement | Two equal queries can give different answers |
| Repeatable Read | The first query, then kept | The world stands still for me |
| Serializable | The same, plus a check | As if we had run one after the other |

[Row versions and vacuum](mvcc-and-vacuum.md) explains snapshots.

## Three ways to get it wrong

**The report that doesn't add up.** A report first reads the total, and then the details. Between the two queries, someone adds an order. With Read Committed, the numbers don't match. Repeatable Read solves it.

**The lost update.** Two programs read a stock of 10. Each subtracts one in its own code, and each writes 9. Two items are sold, and one is counted. Ways out:

- Let the database calculate: `UPDATE ... SET stock = stock - 1`
- Lock the row when you read it: `SELECT ... FOR UPDATE`
- Use Repeatable Read, where the second update fails

**The rule across rows.** At least one doctor must be on call. Two doctors look at the same time, each sees the other, and both sign off. They changed different rows, so no lock stops them, and Repeatable Read doesn't notice either. Only Serializable does, or a rule that the database can check.

## The price

Stricter levels don't make transactions wait more. They make some of them **fail**, with `could not serialize access` (SQLSTATE `40001`). The application must then repeat the whole transaction, from the first query. If it can't, don't choose these levels.

So the usual choice is: Read Committed for normal work, Repeatable Read for reports and dumps, and Serializable where a wrong result is expensive and the application can retry.

## Common misunderstandings

- **"A transaction protects me from others."** `BEGIN` alone doesn't stop a lost update at the default level.
- **"After an error, I can continue."** The transaction is dead until you `ROLLBACK`, or return to a savepoint.
- **"Read Uncommitted is faster."** PostgreSQL accepts the name, but behaves like Read Committed.
- **"A sequence is rolled back too."** It isn't, so numbers can be missing.
- **"Long transactions are harmless if they only read."** They [stop vacuum from cleaning up](mvcc-and-vacuum.md#old-transactions-stop-the-cleanup).

## Related

- Try it: [Test transactions and isolation](../../tutorials/postgresql/test-transactions-and-isolation.md)
- What makes transactions wait: [Locks](locks.md)

## Sources

- [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [Data consistency checks at the application level](https://www.postgresql.org/docs/18/applevel-consistency.html)
