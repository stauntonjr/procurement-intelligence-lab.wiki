# BOM & Procurement Domain

The procurement vertical distinguishes designed requirements from scoped quantities and commercial commitments.

## Core document concepts

- A **BOM** describes a designed assembly and drives the initial demonstration queries.
- A **BoQ** describes scoped, revisioned required quantities with document- and line-level evidence.
- A **Purchase Order** describes supplier-issued commercial commitments, including ordered quantities, price/currency, schedule, and evidence.

Typed records are still claims from sources. A BoQ or PO line does not become canonical truth until identity and reconciliation policy have been applied. Missing, unresolved, and conflicting data remain first-class states rather than becoming zero or disappearing.

## Three layers of ownership

The shared platform owns generic evidence, identity, scope, provenance, retrieval, reconciliation, state lifecycle, and anomaly envelopes. Procurement owns BOM/BoQ/PO records, predicates, state payloads, anomaly details, policy parameters, and deterministic procurement algorithms. Runtime adapters own databases, parsers, model providers, and transports.

This separation is pressure-tested by asking whether a second vertical could reuse the platform without adding domain-name branches to shared code.

## Evidence-aware arithmetic

Quantities and prices use explicit units and decimal semantics. Scope includes tenant, project, site, and revision where applicable. As-of time is part of the query. Cost or outstanding-quantity calculations must retain their inputs and must not silently price unresolved items, merge different models, or infer missing observations.

## Canonical sources

- [Procurement semantic model](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/domains/procurement/semantic-model.md)
- [Use cases and query contracts](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/product/use-cases.md)
- [Platform/domain ownership matrix](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/platform-semantics.md)
- [Domain-package conformance](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/domain-package-conformance.md)
- [Domain vertical registry](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/domain-verticals.md)
