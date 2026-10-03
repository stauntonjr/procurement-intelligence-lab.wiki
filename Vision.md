# Vision

Procurement questions often sound simple: Which SKUs do we need? How many GPUs are still outstanding? What would this proposed BOM cost? Trustworthy answers are not simple. They depend on document revisions, identity decisions, governing policies, time, scope, units, prices, and evidence.

The lab explores an evidence-first system that can answer those questions without hiding uncertainty. It aims to make every material claim inspectable from the answer back to the original synthetic or public source.

## What trustworthy means here

- Preserve what each source said before deciding which claim governs.
- Keep unresolved identity, conflicts, missing observations, and stale data visible.
- Use deterministic code for authoritative calculations and policy enforcement.
- Let models interpret, extract, rank, explain, and route work without silently becoming the authority.
- Separate read-only investigation from approval-gated operational action.
- Evaluate components and end-to-end behavior against explicit evidence.

## Showcase questions

The first public synthetic experience is anchored by three questions:

1. Which distinct canonical SKUs are required for the next data center?
2. How many GPUs are required, ordered, received, and outstanding, by model?
3. What would a proposed BOM cost, including missing prices and unresolved items?

Each answer must name its project/site scope, revision, as-of time, assumptions, calculation inputs, unresolved evidence, and drill-down path.

## What this project is not

It is not a production procurement system, a source of operational truth, or a claim that an LLM can safely reconcile records by itself. It contains no confidential procurement data and does not treat a polished demo as production evidence.

## Canonical sources

- [README and current capability summary](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/README.md)
- [Procurement use cases and query contracts](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/product/use-cases.md)
- [Architectural invariants](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/invariants.md)
- [Roadmap](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/ROADMAP.md)
