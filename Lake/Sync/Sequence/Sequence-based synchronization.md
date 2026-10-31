---
aliases:
  - Logical-clock-based synchronization
---
Table:

| committed? | usn |
| ---------- | --- |
| yes        | 1   |
| yes        | 3   |
| no         | 2   |
| no         | 4   |

## Discontinuous `usn` problem

Fetching the current `usn` sequence value:

```sql
SELECT MAX(usn) FROM entities; -- 3
```

Fetching the entities:
```sql
SELECT * FROM entites
WHERE 0 < usn AND usn <= 3; -- 1,3
```

> The `usn = 2` wasn't committed yet, and it wasn't returned.

Data:
```json
[
	{usn: 1},
	{usn: 3}
]
```

Next cursor: `4`

```sql
SELECT * FROM entites
WHERE 3 < usn; -- will never see 2
```

## Waiting other transactions

| committed? | usn | xid |
| ---------- | --- | --- |
| yes        | 1   | a   |
| yes        | 3   | b   |
| no         | 2   | c   |
| no         | 4   | d   |

```sql
SELECT MAX(usn) FROM entities; -- 3
```

Get the current transaction ID:

```sql
SELECT pg_current_xact_id(); -- e
```

Get the first uncommitted transaction:
```sql
SELECT pg_snapshot_xmin(pg_current_snapshot()); -- c
```

Wait until all previous transactions finish:

```php
while ($firstUncommittedTransactionId < $currentTransactionId) {
   delay(0.5);
   
   $firstUncommittedTransactionId = $this->getFirstUncommittedTransactionId();
}
```

This wait makes sure that the database has committed anything that might possibly insert the new value.

Thus, we arrive at:

| committed? | usn | xid |
| ---------- | --- | --- |
| yes        | 1   | a   |
| yes        | 3   | b   |
| yes        | 2   | c   |
| yes        | 4   | d   |

> You should use [[Read Committed]] level, so that the newly committed records will become visible to you.

Then, fetch the entities:
```sql
SELECT * FROM entites
WHERE 0 < usn AND usn <= 3; -- 1,2,3
```

No gaps.

> It was necessary to select `MAX(usn)` before transaction wait.
> Otherwise, some future transaction would insert a value.


