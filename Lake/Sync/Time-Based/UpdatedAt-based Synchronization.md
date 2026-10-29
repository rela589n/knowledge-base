---
aliases:
  - Timestamp-based Synchronization
  - Cursor-based synchronization
---
> **TLDR**: it has many problems:
> 
> - Non-uniqueness of `updatedAt`
> - Commit [[Concurrency|racing]] with an in-flight Sync
> - [[Clock Drift]]
> 
> Check the [doc](https://docs.google.com/document/d/1lIldIy_6iP2wKJVtxMsa7m2aUTTq1HHwxNo7wnMYt8Q/edit?tab=t.0)

Filter by the two values:

```sql
SELECT * FROM entities e
WHERE (e.updated_at, e.id) > (:lastUpdatedAt, :lastId)
  AND a.updated_at <= now() - interval '30 seconds'
ORDER BY e.updated_at, e.id
LIMIT :limit
```

Subtraction  of `interval 30 sec` is to:
- skip not-yet-committed records;
- solve [[Clock Drift]] issues.
Yet, `<any value of> seconds` provides no guarantee that these won't happen at all.

Two values make up [[Dual Cursor]] (proper pagination).
