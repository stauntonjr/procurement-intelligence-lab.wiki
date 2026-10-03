# Architecture Tour

The architecture is organized around one promise: preserve the evidence and the meaning of each transformation, even when implementations change.

## From source to action

```text
INGEST → STRUCTURE → MAP → NORMALIZE → ASSERT → RESOLVE
       → RECONCILE → DERIVE → DETECT → PREDICT → DECIDE → ACT
```

The logical stage catalog is complete even when a vertical deliberately performs no work at a stage. For example, procurement can declare `NoForecasting` without erasing the PREDICT stage from its semantic trace.

The stages also contain important intermediate records: entity mentions and resolution decisions, canonicalized assertions and reconciliation decisions, expected/observed operational state, and evidence-backed outputs. A physical runtime may optimize execution, but it may not change that meaning.

## Boundaries

- **Core semantics:** framework-independent dataclasses, policies, and services.
- **Application layer:** explicit use cases coordinating domain behavior through ports.
- **Ports:** protocols describing required storage, retrieval, model, and transport capabilities.
- **Adapters:** replaceable mechanics for files, databases, search engines, models, HTTP, and other external systems.
- **Composition root:** the visible place where concrete implementations are selected and injected.

The platform owns reusable evidence, scope, lifecycle, provenance, reconciliation, and stage contracts. A domain package owns vertical vocabulary, records, policy parameters, and algorithms. Deployment configuration selects concrete providers and implementations. Platform and ports do not import a concrete vertical.

## Canonical state and projections

Source assertions and their provenance are preserved before entity resolution or reconciliation. Canonical procurement state is a governed projection of those assertions. Lexical, vector, and graph indexes are rebuildable retrieval projections—not independent sources of truth.

Postgres is the intended canonical persistence technology, but persistence and retrieval products remain behind ports. That keeps external mechanics replaceable while the evidence and failure contracts stay stable.

## Evidence through the interface

The showcase combines chat, an evidence inspector, and a source viewer. A material answer can be followed through calculation, operational state, reconciliation, canonical identity, resolution decision, source assertion, mapped field, structured location, and source artifact.

## Current boundary

The repository implements meaningful slices of this path, but the topology is not a completion claim. The current status belongs in the [project handoff](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/project/handoff.md), not in architectural inference.

## Canonical sources

- [Architecture overview](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/overview.md)
- [Architecture and tradeoffs](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture.md)
- [Universal logical-stage semantics](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/universal-stage-semantics.md)
- [Platform semantics and vertical ownership](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/platform-semantics.md)
- [Domain packages and stage planning](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/domain-package-and-stage-planning.md)
- [ADR index](https://github.com/stauntonjr/procurement-intelligence-lab/tree/main/docs/adr)
