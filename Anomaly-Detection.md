# Anomaly Detection

An anomaly is a typed deviation between expected and observed state. It is not a prediction, decision, or action.

## Contract

The procurement vocabulary includes missing PO, quantity mismatch, stale revision, substitution, late commitment, price deviation, unresolved identity, and coverage gap. Each kind has typed details and an independently validated policy; unrelated thresholds are not hidden in one generic settings bag.

An anomaly retains its subject, scope, severity, lifecycle status, policy identifier, detection time, provenance, and evidence for both sides of the comparison. Stable identity depends on the semantic inputs and evidence.

## Detection behavior

Deterministic detectors emit an anomaly only when the required inputs exist and the named policy threshold is exceeded. Within tolerance, they return no anomaly. With insufficient inputs, they do not invent a comparison.

Anomalies may later be reviewed, suppressed, or resolved, but those lifecycle changes must remain auditable. Detection does not grant authority to change a purchase order or contact a supplier.

## Current boundary

The repository has the platform envelope, procurement-specific typed details, representative deterministic comparisons, and orchestration for the cases supported by current expected/observed state. Broader orchestration and durable anomaly persistence remain later work.

## Canonical sources

- [ADR-016: Expected-versus-observed anomalies](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/016-expected-observed-anomalies.md)
- [ADR-020: Expected and observed state](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/020-expected-observed-state.md)
- [Universal stage semantics](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/universal-stage-semantics.md)
- [Evaluation strategy](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/strategy.md)
