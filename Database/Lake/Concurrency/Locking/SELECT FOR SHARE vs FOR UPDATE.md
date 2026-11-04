---
aliases:
  - LLSS
---
[[Explicit locking|SELECT FOR UPDATE]] prevents other [[Transaction|Transactions]] from doing [[Explicit locking|SELECT FOR UPDATE]], `UPDATE`, `DELETE`.

`SELECT FOR SHARE` doesn't prevent another [[Transaction]] from `SELECT FOR SHARE`, but does prevent [[Explicit locking|SELECT FOR UPDATE]], `UPDATE`, `DELETE`.

![[Row-level locks.png]]

`FOR NO KEY UPDATE` is acquired automatically during any `UPDATE`.

> **Example usage:** user profile update sends a `SendUserToCrm` message into a queue after `flush()`, but before `commit()`
> (still in the transaction).
> `SendUserToCrm` will then read stale data unless transaction  committed yet.
> Making `SendUserToCrm` select with `FOR SHARE` clause will cause it to wait for transaction finish (and it's not necessary to have `FOR UPDATE` on profile update since `FOR NO KEY UPDATE` is already held).
