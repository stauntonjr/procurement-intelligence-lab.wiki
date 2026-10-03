# Entity Resolution

Entity resolution asks whether two mentions refer to the same real-world item, supplier, project, or other entity. It sits after source assertions and before canonical state.

## Conservative by design

A wrong merge can corrupt quantities, prices, and downstream state. The lab therefore treats false merges as more costly than unresolved identities. Abstention and human review are valid outcomes.

Exact identifiers, normalized attributes, deterministic rules, similarity models, and contextual evidence can all contribute. None of them alone is truth. A resolution decision must retain the candidate set, evidence, method/version, score or rationale, and resulting status.

## Important distinctions

- Similar descriptions may identify one SKU—or two genuinely different models.
- A substitute or compatible product is not necessarily the same identity.
- Canonicalization does not erase the original mentions or losing candidates.
- Reconciliation decides which claims govern only after identity has been resolved or explicitly left unresolved.

## Evaluation focus

Measure candidate recall, precision, recall, false-merge rate, abstention/review rate, calibration, threshold sensitivity, and operational review load. Any algorithm, feature, or threshold change needs reproducible benchmark evidence rather than an anecdotal example.

## Canonical sources

- [ADR-003: Assertions before entity resolution](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/003-assertions-before-er.md)
- [Procurement semantic model](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/domains/procurement/semantic-model.md)
- [Evaluation strategy](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/strategy.md)
- [Public entity-resolution candidates](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/public-datasets.md#3-entity-resolution-product-matching-and-catalog-identity)
