---
aliases:
  - Covariant
  - Output-variance
---
**Covariance** allows a **more specific** type be *used* ***as a*** more **generic** one (ascending variance).

`@template-covariant` allows `Collection<Apple>` to be passed into a `Collection<Fruit>` param. 

![[Covariance by Christopher Okhravi.png]]

> Use when type must produce <b><u>more specific output</u></b>.

Covariance is <b><u>safe</u> in return</b>, but <b><u>unsafe</u> in parameter</b>.
Thus, it your collection would not have `add(T)` method.

> **Return types** are covariant (same/more specific)
> to the interface ([[Liskov substitution principle]])

As you have an [[Template Invariance|Invariant template]], you can still accept a generic collection as a [[Template Covariance|Covariant one]] to run some read-code (doesn't modify the collection), it's possible to have **[[Runtime Variance]]**.

> **Assignment** is <s>covariant</s> type-dependent:
> `fn(Fruit $f) => $f->weight;` accepts `Orange`.
> `Fruit $f = new Orange();` is allowed.

