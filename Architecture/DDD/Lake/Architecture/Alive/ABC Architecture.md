Abstract-Concrete Architecture:
- Abstractions are on the top;
- Concretions are on the bottom.

Priorities:
- Abstractions are the most important;
- Concretions are the least important.

Dependencies:
- Abstractions only depend on higher-level Abstractions, never on Concretions;
- Concretions depend only on higher-level Abstractions or higher-Abstraction-level Concretions they build on.
- Concretions may depend on lower-level Concretions if such dependency is inherent to the Domain Model.

Pros:
- when you find an entity, you see the available features right off when you locate it in the files view.
