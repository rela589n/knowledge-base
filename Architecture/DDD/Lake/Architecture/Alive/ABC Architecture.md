Abstract-Concrete Architecture

Priorities:
- Abstractions are the most important;
- Concretions are the least important.

Placement:
- Abstractions are on the top;
- Concretions are on the bottom.

Dependencies:
- Abstractions never depend on Concretions. Abstractions only depend on higher-level Abstractions, not on anything lower-level;
- Concretions depend only on higher-abstraction-level Concretions they build on, not on lower-level Concretions.
- Abstractions/Concretions may depend on lower-level Abstractions/Concretions if the dependency is driven by the Domain Model.

Pros:
- when you find an entity, you see the available features right off when you locate it in the files view.
