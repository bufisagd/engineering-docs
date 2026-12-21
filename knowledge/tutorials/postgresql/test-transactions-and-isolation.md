---
description: Undo a failed transfer, see how isolation levels differ, and crash a practice PostgreSQL 18 server to prove that commits survive.
owner: Claude
status: draft
level: intermediate
topics: [postgresql, architecture]
last_reviewed:
---

# Test transactions and isolation

In this tutorial you check the four ACID promises yourself. You break a money transfer halfway, watch two sessions change the same data, and crash the server on purpose.

> **Status: draft.** The SQL was tested in December 2026 on PostgreSQL 18.7 on Ubuntu. The crash in step 5 has not yet been run on RHEL. Use a disposable machine, not a production server.

Allow about 40 minutes.

## What you will have at the end

- Proof that a half-finished transfer leaves no trace
- A clear picture of Read Committed, Repeatable Read, and Serializable
- Proof that a commit survives a crash

## Prerequisites

- The server and the `shop` database from [stage 1](README.md#stage-1-linux-and-installation)
- Two terminals. Call them **A** and **B**, and connect in both:

```bash
psql -h localhost -U shop_user -d shop
```

## Step 1: Create two accounts

In A:

```sql
CREATE TABLE accounts (
    name    text PRIMARY KEY,
    balance numeric NOT NULL CHECK (balance >= 0)
);
INSERT INTO accounts VALUES ('Ana', 100), ('Budi', 100);
```

## Step 2: Atomicity: all or nothing

Budi gets 150 from Ana, who has only 100:

```sql
BEGIN;
UPDATE accounts SET balance = balance + 150 WHERE name = 'Budi';
UPDATE accounts SET balance = balance - 150 WHERE name = 'Ana';
COMMIT;
```

The second update fails, because it breaks the `CHECK` rule. Look closely at the answer to `COMMIT`:

```text
ROLLBACK
```

PostgreSQL refuses to commit a transaction with an error. Check the result:

```sql
SELECT * FROM accounts;
```

Both still have 100. The first update worked, but it was undone too.

## Step 3: Isolation: what do you see of others?

In A, start a transaction and look:

```sql
BEGIN;
SELECT sum(balance) FROM accounts;
```

In B, add money:

```sql
UPDATE accounts SET balance = balance + 50 WHERE name = 'Ana';
```

In A, ask again:

```sql
SELECT sum(balance) FROM accounts;
COMMIT;
```

The answer changed from `200` to `250` within one transaction. This is **Read Committed**, the default.

Now repeat it with a stricter level. In A:

```sql
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT sum(balance) FROM accounts;
```

In B:

```sql
UPDATE accounts SET balance = balance + 50 WHERE name = 'Ana';
```

In A:

```sql
SELECT sum(balance) FROM accounts;
```

Still `250`. For this transaction, the world stands still. But what if it wants to change the row that B has changed? Still in A:

```sql
UPDATE accounts SET balance = balance + 1 WHERE name = 'Ana';
```

```text
ERROR:  could not serialize access due to concurrent update
```

PostgreSQL doesn't let you change data based on an old picture. Type `ROLLBACK;` in A. A real application would now repeat the whole transaction.

## Step 4: Serializable: rules across rows

The rule is: both accounts **together** must keep at least 100. Reset the data in A:

```sql
UPDATE accounts SET balance = 100;
```

Start in both A **and** B:

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
SELECT sum(balance) FROM accounts;
```

Both see 200, so each may take out 100. In A:

```sql
UPDATE accounts SET balance = balance - 100 WHERE name = 'Ana';
COMMIT;
```

In B:

```sql
UPDATE accounts SET balance = balance - 100 WHERE name = 'Budi';
COMMIT;
```

B fails with `could not serialize access due to read/write dependencies among transactions`. Together they would have broken the rule, although they changed different rows. `COMMIT` answers `ROLLBACK` here too, so B's change is gone.

## Step 5: Durability: crash the server

> **Warning:** this disconnects everyone. Do it only on your own practice machine.

In A, make one change that is committed, and one that isn't:

```sql
UPDATE accounts SET balance = 555 WHERE name = 'Budi';
BEGIN;
UPDATE accounts SET balance = 999 WHERE name = 'Ana';
```

Leave A open. In a third terminal, stop PostgreSQL without any cleanup. For the data, this is like a power cut:

```bash
sudo -iu postgres /usr/pgsql-18/bin/pg_ctl stop -m immediate
sudo systemctl start postgresql-18
psql -h localhost -U shop_user -d shop -c "SELECT * FROM accounts"
```

Budi has 555, and Ana doesn't have 999. The commit survived, and the unfinished change is gone. The server log shows how:

```bash
sudo sh -c 'grep -hE "not properly shut down|redo" /var/lib/pgsql/18/data/log/*.log'
```

You see `database system was not properly shut down; automatic recovery in progress`. PostgreSQL replayed the write-ahead log.

## Step 6: Clean up

Connect again, then:

```sql
DROP TABLE accounts;
```

## What you learned

- One error undoes the whole transaction.
- Read Committed sees new commits, Repeatable Read doesn't.
- The stricter levels answer conflicts with an error, and the application has to try again.
- A commit is safe, even if the server crashes a moment later.

## Exercise

Do step 4 again with `REPEATABLE READ` in both sessions. Does B still fail? Is the rule still kept? Explain the difference to a colleague.

## Next steps

- Next tutorial: [Watch locks and deadlocks](watch-locks-and-deadlocks.md)
- Understand it: [Transactions and isolation](../../explanations/postgresql/transactions-and-isolation.md), [The write-ahead log and checkpoints](../../explanations/postgresql/wal-and-checkpoints.md)
- All tutorials for this stage: [Stage 3: How PostgreSQL works](README.md#stage-3-how-postgresql-works)
- Learning path: [PostgreSQL DBA](../../../learning-paths/postgresql-dba.md#stage-3-how-postgresql-works), stage 3

## Sources

- [Transaction isolation](https://www.postgresql.org/docs/18/transaction-iso.html)
- [pg_ctl](https://www.postgresql.org/docs/18/app-pg-ctl.html)
