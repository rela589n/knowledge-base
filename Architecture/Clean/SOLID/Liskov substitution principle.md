---
aliases:
  - LSP
---
**LSP** - If we **have** an instance of **abstraction**,
	we could **pass *any* concretion**.

All **implementations** ***follow* the interface** (w/o breaking it):
- **return values** are **[[Template Covariance|Covariant]]** (same or narrower) with the interface;
- **parameters** are **[[Template Contravariance|Contravariant]]** (same or wider type) with the interface.

> **Example** of violation:
> 
> **Interface** declares `getCount()` as **zero or positive**,
> but the **implementation** could return **negative** values.

Also, classes that use objects of base classes should not bother themselves with particular implementations (there should be **no `instanceof`** checks) so that we **could pass any implementation.** 
