---
aliases:
  - Transaction-id-based Synchronization
---
> **TLDR**: a fix for [[UpdatedAt-based Synchronization]].
> The Cursor position is the id of the transaction that last wrote the row, not a clock value.
> The upper bound is the oldest transaction still in flight, not `now() - interval`.
>
> - No commit [[Concurrency|racing]] with an in-flight Sync
> - No [[Clock Drift]]
> - No guessed safety window

The problem solved: `updated_at` is set when the write starts, but the row becomes visible only when the transaction commits.

A Sync that runs in between moves its Cursor past the row, and never sees it.

`SERIALIZABLE` doesn't prevents that: the Sync and the write form a single r/w dependency, not a cycle, so both commit.

Bound the [[Dual Cursor]] by the snapshot's `xmin`:

```sql
SELECT * FROM entities e
WHERE (e.change_txid, e.id) > (:lastTxid, :lastId)
  AND e.change_txid < pg_snapshot_xmin(pg_current_snapshot())::text::bigint
ORDER BY e.change_txid, e.id
LIMIT :limit
```

Why it holds:
- Every transaction below `xmin` has finished
    - So every row below the bound is final and visible.
- A transaction gets its id at its first write, and ids only grow.
    - So no later write can land below a bound already handed out.

Two values make up [[Dual Cursor]] (proper pagination).
On a short page, the next Cursor is `(xmin - 1, MAX_ID)`.

Stamp every row with the id of the transaction that last wrote it:

```sql
ALTER TABLE entities ADD COLUMN change_txid bigint NOT NULL DEFAULT 0;

CREATE FUNCTION entities_stamp_change_txid() RETURNS trigger AS $$
BEGIN
    NEW.change_txid := pg_current_xact_id()::text::bigint;
    RETURN NEW;
END $$ LANGUAGE plpgsql;

CREATE TRIGGER entities_change_txid
    BEFORE INSERT OR UPDATE ON entities
    FOR EACH ROW EXECUTE FUNCTION entities_stamp_change_txid();
```

A trigger, because `DEFAULT pg_current_xact_id()` covers inserts only.
A soft delete is an `UPDATE`, so removals get stamped as well.


Costs:
- A session left `idle in transaction` holds `xmin` back, so the feed stalls until it ends.
    - Bound it with `idle_in_transaction_session_timeout`.
- The id counter belongs to the cluster, not to the data.
    - After `pg_dump`/restore or a logical-replication cut-over, new ids start lower than every issued Cursor, so the feed goes silent.
        - Force a full re-pull from a null Cursor.
    - `pg_upgrade` keeps the counter.
- The system column `xmin` would spare the extra column and trigger, but:
    - it is a 32-bit `xid` and wraps around;
    - it cannot be indexed.
