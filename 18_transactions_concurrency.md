# 18 — Transactions & Concurrency

---

## ACID Properties

ACID guarantees reliable database transactions:

| Property | Meaning | Example |
|---|---|---|
| **Atomicity** | All operations succeed or all fail — no partial state | Transfer $500: debit AND credit both happen, or neither |
| **Consistency** | Transaction brings DB from one valid state to another | Balance can't go negative if CHECK constraint exists |
| **Isolation** | Concurrent transactions don't see each other's intermediate state | Two concurrent bookings see independent inventory |
| **Durability** | Committed data survives crashes | Power loss after COMMIT doesn't lose data |

---

## BEGIN / START TRANSACTION

```sql
-- PostgreSQL:
BEGIN;
-- or:
START TRANSACTION;
-- or (with isolation level):
BEGIN ISOLATION LEVEL REPEATABLE READ;

-- SQL Server:
BEGIN TRANSACTION;
BEGIN TRAN;

-- MySQL:
START TRANSACTION;

-- All DML after BEGIN is part of the transaction
-- Data changes are invisible to other sessions until COMMIT
```

---

## COMMIT

Makes all changes in the current transaction permanent and visible to other sessions.

```sql
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
    UPDATE accounts SET balance = balance + 500 WHERE account_id = 2;
COMMIT;  -- both updates are now permanent and visible

-- Autocommit: by default, each SQL statement is its own transaction
-- To disable autocommit: SET autocommit = 0; (MySQL) or use explicit BEGIN
```

---

## ROLLBACK

Undoes all changes in the current transaction.

```sql
BEGIN;
    UPDATE accounts SET balance = balance - 500 WHERE account_id = 1;
    -- Simulate an error check:
    -- If account_id=2 doesn't exist...
    UPDATE accounts SET balance = balance + 500 WHERE account_id = 999;  -- fails!
ROLLBACK;  -- Both updates are cancelled — account_1 balance unchanged

-- Automatic rollback on error:
-- In PostgreSQL, if a statement errors in a transaction block,
-- all subsequent commands return "transaction aborted" until ROLLBACK is issued
```

---

## SAVEPOINT

Partial rollback within a transaction — roll back to a named checkpoint without losing everything.

```sql
BEGIN;
    INSERT INTO orders (customer_id, amount) VALUES (1, 1000);
    
    SAVEPOINT after_order;   -- mark checkpoint
    
    INSERT INTO order_items (order_id, product_id, quantity) VALUES (101, 5, 2);
    -- This insert fails or has bad data:
    
    ROLLBACK TO SAVEPOINT after_order;  -- undo only the item insert
    -- order insert is still pending
    
    -- Insert corrected data:
    INSERT INTO order_items (order_id, product_id, quantity) VALUES (101, 5, 1);
    
COMMIT;  -- commits the order + corrected item

-- Release savepoint (optional cleanup):
RELEASE SAVEPOINT after_order;

-- SQL Server uses named transaction points:
SAVE TRANSACTION after_order;
ROLLBACK TRANSACTION after_order;
```

---

## Isolation Levels

Defines how much a transaction is isolated from concurrent transactions. Higher isolation = more consistent but less concurrent (slower).

| Isolation Level | Dirty Read | Non-repeatable Read | Phantom Read |
|---|---|---|---|
| READ UNCOMMITTED | Possible | Possible | Possible |
| READ COMMITTED | ✗ Prevented | Possible | Possible |
| REPEATABLE READ | ✗ Prevented | ✗ Prevented | Possible |
| SERIALIZABLE | ✗ Prevented | ✗ Prevented | ✗ Prevented |

```sql
-- Set isolation level:
-- PostgreSQL:
SET TRANSACTION ISOLATION LEVEL REPEATABLE READ;
BEGIN ISOLATION LEVEL SERIALIZABLE;

-- SQL Server:
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;

-- MySQL: (default is REPEATABLE READ)
SET TRANSACTION ISOLATION LEVEL READ COMMITTED;
```

---

## Dirty Reads

A transaction reads data written by another **uncommitted** transaction. If the other transaction rolls back, the read data never actually existed.

```sql
-- Session 1: BEGIN, update salary (not committed)
BEGIN;
UPDATE employees SET salary = 200000 WHERE employee_id = 1;  -- not committed

-- Session 2 with READ UNCOMMITTED:
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT salary FROM employees WHERE employee_id = 1;
-- Returns: 200000 (DIRTY READ — this data might not exist!)

-- Session 1 now rolls back:
ROLLBACK;

-- Session 2's read was "dirty" — the 200000 was never actually committed

-- READ COMMITTED prevents dirty reads (PostgreSQL default)
-- PostgreSQL doesn't implement READ UNCOMMITTED — minimum is READ COMMITTED
```

---

## Non-Repeatable Reads

Within a transaction, reading the same row twice returns different values (because another transaction committed a change between the two reads).

```sql
-- Session 1: READ COMMITTED transaction
BEGIN;
SELECT salary FROM employees WHERE employee_id = 1;  -- Returns: 95000

-- Session 2: commits an update
UPDATE employees SET salary = 110000 WHERE employee_id = 1;
COMMIT;

-- Session 1 reads again (same transaction):
SELECT salary FROM employees WHERE employee_id = 1;  -- Returns: 110000!
-- Different value in same transaction = NON-REPEATABLE READ

-- REPEATABLE READ prevents this:
-- Session 1 sees a consistent snapshot as of transaction start
```

---

## Phantom Reads

Within a transaction, a range query returns different rows (because another transaction inserted/deleted rows matching the range between the two reads).

```sql
-- Session 1: REPEATABLE READ transaction
BEGIN ISOLATION LEVEL REPEATABLE READ;
SELECT COUNT(*) FROM employees WHERE salary > 80000;  -- Returns: 5

-- Session 2: commits a new high-salary employee
INSERT INTO employees (name, salary) VALUES ('Eve', 90000);
COMMIT;

-- Session 1 reads again:
SELECT COUNT(*) FROM employees WHERE salary > 80000;  -- Returns: 6!
-- The new row is a "phantom" — wasn't there before

-- SERIALIZABLE prevents phantom reads
-- REPEATABLE READ in PostgreSQL also prevents phantom reads (via MVCC)
```

---

## Optimistic Locking

Assumes conflicts are rare. Read data without locking, then check at update time if data changed.

```sql
-- Pattern: add a version column or timestamp
CREATE TABLE inventory (
    product_id INT PRIMARY KEY,
    quantity   INT,
    version    INT DEFAULT 1
);

-- Application reads:
SELECT product_id, quantity, version FROM inventory WHERE product_id = 42;
-- Gets: quantity=100, version=5

-- Application decides to decrement quantity and updates with version check:
UPDATE inventory
SET quantity = quantity - 1, version = version + 1
WHERE product_id = 42 AND version = 5;  -- fails if another session already updated!

-- Check rows_affected: if 0, conflict → retry or abort
-- If rows_affected = 1, success — no concurrent modification

-- Use case: high-read, low-write systems (product pages, caching)
```

---

## Pessimistic Locking

Assumes conflicts are likely. Lock the row when reading to prevent others from modifying it.

```sql
-- SELECT FOR UPDATE: lock rows so no other transaction can update them
BEGIN;
SELECT product_id, quantity
FROM inventory
WHERE product_id = 42
FOR UPDATE;  -- row is now locked

-- Another session trying to SELECT FOR UPDATE the same row will WAIT
-- (blocks until current transaction commits or rolls back)

UPDATE inventory SET quantity = quantity - 1 WHERE product_id = 42;
COMMIT;  -- lock released

-- SKIP LOCKED: skip rows locked by other transactions (task queue pattern)
SELECT job_id, payload FROM job_queue
WHERE status = 'pending'
LIMIT 1
FOR UPDATE SKIP LOCKED;
-- Each worker picks a different job without waiting

-- NOWAIT: fail immediately if row is locked (don't wait)
SELECT * FROM orders WHERE order_id = 101 FOR UPDATE NOWAIT;

-- FOR SHARE: shared lock (others can read, not update)
SELECT * FROM products WHERE product_id = 5 FOR SHARE;
```

---

## LOCK TABLE

```sql
-- Explicit table-level lock (rare in application code)
LOCK TABLE employees IN SHARE MODE;        -- others can read, not write
LOCK TABLE employees IN EXCLUSIVE MODE;    -- nobody else can read or write
LOCK TABLE employees IN ACCESS EXCLUSIVE;  -- strictest: blocks all access

-- Use case: bulk data migration where you need a consistent snapshot
BEGIN;
LOCK TABLE employees IN SHARE MODE;  -- prevent writes during this transaction
-- ... read and copy data ...
COMMIT;

-- Access levels (PostgreSQL):
-- ACCESS SHARE: SELECT
-- ROW SHARE: SELECT FOR UPDATE/SHARE
-- ROW EXCLUSIVE: INSERT, UPDATE, DELETE
-- SHARE UPDATE EXCLUSIVE: VACUUM, CREATE INDEX CONCURRENTLY
-- SHARE: CREATE INDEX
-- SHARE ROW EXCLUSIVE: CREATE TRIGGER
-- EXCLUSIVE: REFRESH MATERIALIZED VIEW
-- ACCESS EXCLUSIVE: DROP TABLE, TRUNCATE, REINDEX, ALTER TABLE
```

---

## Deadlocks

Two (or more) transactions wait for each other's locks — neither can proceed.

```sql
-- Session 1:
BEGIN;
UPDATE employees SET salary = 100000 WHERE employee_id = 1;  -- locks row 1
-- (waits for row 2)

-- Session 2:
BEGIN;
UPDATE employees SET salary = 90000  WHERE employee_id = 2;  -- locks row 2
UPDATE employees SET salary = 85000  WHERE employee_id = 1;  -- waits for row 1 (held by S1)

-- Session 1 then tries:
UPDATE employees SET salary = 95000  WHERE employee_id = 2;  -- waits for row 2 (held by S2)
-- DEADLOCK! Both sessions wait for each other

-- PostgreSQL detects deadlocks after deadlock_timeout (default 1s) and aborts one transaction
-- ERROR: deadlock detected
-- DETAIL: Process 12345 waits for ShareLock on transaction 67890; blocked by process 99999

-- Prevention:
-- 1. Always acquire locks in the same ORDER (e.g., always lock lower ID first)
-- 2. Keep transactions short
-- 3. Use SELECT FOR UPDATE NOWAIT + retry logic

-- Application should catch deadlock errors and retry the transaction
```

---

## MVCC (Multi-Version Concurrency Control)

PostgreSQL's implementation of isolation: instead of locking, each transaction sees a **snapshot** of data as of its start time.

```sql
-- How MVCC works:
-- Each row has hidden columns: xmin (created by transaction ID), xmax (deleted by transaction ID)
-- A transaction only sees rows where xmin <= my_snapshot AND xmax > my_snapshot

-- Effect:
-- Readers don't block writers
-- Writers don't block readers
-- Multiple versions of the same row can exist simultaneously

-- Check transaction ID:
SELECT txid_current();

-- See row versions (advanced):
SELECT ctid, xmin, xmax, name FROM employees;
-- ctid: physical location of the row version

-- MVCC creates dead tuples (old row versions no longer needed)
-- VACUUM removes dead tuples and frees space
```

---

## Snapshot Isolation

Related to MVCC — each transaction works from a consistent point-in-time snapshot.

```sql
-- In READ COMMITTED: snapshot is taken at each statement
-- In REPEATABLE READ: snapshot is taken at the start of the transaction

-- PostgreSQL: both modes use MVCC, but snapshot refresh timing differs
-- REPEATABLE READ: transaction sees data as of BEGIN time
-- READ COMMITTED: transaction sees data as of each statement's start time

-- SET TRANSACTION SNAPSHOT: PostgreSQL allows transactions to share a snapshot
SELECT pg_export_snapshot();  -- returns snapshot ID
-- In another session:
BEGIN TRANSACTION ISOLATION LEVEL REPEATABLE READ;
SET TRANSACTION SNAPSHOT '00000003-1';  -- use exported snapshot
-- Both sessions now see the same consistent view
```

---

## WAL (Write Ahead Logging)

Before any data page is modified, the change is first written to the **Write Ahead Log**.

```sql
-- WAL ensures Durability (D in ACID):
-- 1. Transaction commits → change written to WAL on disk
-- 2. ACK sent to client: "committed"
-- 3. WAL applied to data pages asynchronously

-- If crash happens AFTER step 2:
-- WAL replay on recovery brings DB to committed state
-- Data is safe even if data pages weren't flushed

-- WAL also enables:
-- Point-in-time recovery (PITR): replay WAL to any moment
-- Streaming replication: WAL sent to standby servers
-- Logical replication: decode WAL into change events (CDC)

-- Configure WAL in PostgreSQL:
SHOW wal_level;          -- minimal, replica, or logical
SHOW wal_buffers;        -- WAL buffer size
SHOW synchronous_commit; -- on=sync WAL flush, off=async (faster, tiny risk)

-- View WAL files:
SELECT * FROM pg_ls_waldir();
```

---

## Lock Escalation

When many row-level locks are held, some systems convert them to a table-level lock to save memory.

```sql
-- SQL Server: automatically escalates when > 5000 row locks in a transaction
-- → Faster (less lock tracking), but blocks all other transactions

-- Prevent lock escalation in SQL Server:
ALTER TABLE employees SET (LOCK_ESCALATION = DISABLE);

-- PostgreSQL: no automatic lock escalation
-- Row locks are stored in shared memory (lock table), not per-row headers
-- Lock table has fixed size (max_locks_per_transaction * max_connections)
SHOW max_locks_per_transaction;  -- default 64

-- Implication: bulk updates/deletes with many row locks in one transaction
-- can exhaust the lock table → always batch large operations
```

---

## Two-Phase Commit (2PC)

For distributed transactions spanning multiple databases/services. Ensures all-or-nothing across multiple nodes.

```sql
-- Phase 1: PREPARE — all participants vote "ready" or "abort"
-- Phase 2: COMMIT — coordinator sends commit if all said ready, abort otherwise

-- PostgreSQL two-phase commit:
BEGIN;
UPDATE orders SET status = 'shipped' WHERE order_id = 1;
PREPARE TRANSACTION 'tx_order_1_ship';  -- Phase 1: prepare

-- Later (coordinator decides):
COMMIT PREPARED 'tx_order_1_ship';    -- Phase 2: commit
-- or:
ROLLBACK PREPARED 'tx_order_1_ship'; -- Phase 2: abort

-- View pending prepared transactions:
SELECT * FROM pg_prepared_xacts;

-- Use case: Saga pattern in microservices where multiple DBs must agree
-- Modern alternative: use message queues for eventual consistency instead
-- 2PC is complex and has edge cases — minimize its use

-- Snowflake / BigQuery: no distributed transactions across tables
-- Use ETL patterns (MERGE, idempotent INSERT) instead
```

---

## Key Interview Questions

**Q: What is the difference between Optimistic and Pessimistic locking?**
A: Optimistic locking assumes conflicts are rare — read data freely, check a version column at update time, retry if someone modified it. Low overhead, good for high-read systems. Pessimistic locking assumes conflicts are likely — acquire a lock before reading (SELECT FOR UPDATE), preventing others from modifying until released. Safe but reduces concurrency.

**Q: What is MVCC and how does it improve concurrency?**
A: MVCC (Multi-Version Concurrency Control) maintains multiple versions of rows instead of using locks. Each transaction sees a snapshot of data as of its start time. Readers never block writers and writers never block readers — eliminating the most common lock contention. Old row versions are cleaned up by VACUUM in PostgreSQL.

**Q: What is a deadlock and how do you prevent it?**
A: A deadlock occurs when two transactions each hold a lock the other needs — neither can proceed. Prevent by: (1) always acquiring locks in the same order, (2) keeping transactions short, (3) using NOWAIT + retry logic. PostgreSQL detects deadlocks automatically and aborts one transaction.

**Q: What isolation level does PostgreSQL use by default and why?**
A: READ COMMITTED (default). Each statement sees a fresh snapshot of committed data. It prevents dirty reads but allows non-repeatable reads and phantom reads. For financial calculations requiring consistent reads within a transaction, upgrade to REPEATABLE READ.

**Q: What is WAL and how does it ensure durability?**
A: Write Ahead Logging writes changes to a durable log BEFORE applying them to data pages. On crash recovery, WAL is replayed to restore all committed transactions. Without WAL, a crash between data page write and fsync could lose committed data. WAL also enables replication (stream WAL to standby) and CDC (decode WAL into change events).

**Q: What is SELECT FOR UPDATE and when should you use it?**
A: It locks the selected rows for the duration of the transaction, preventing other transactions from updating or locking them. Use for pessimistic concurrency control when you must read then update a row in two steps (e.g., read inventory count, then decrement). Use SKIP LOCKED for work queues to avoid contention.
