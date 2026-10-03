# Expected vs Observed State

Procurement reasoning must not collapse a requirement, an order, a receipt, and a missing observation into one quantity.

## Separate projections

- **Expected requirement:** what a scoped, governed requirement says should exist, with quantity, as-of time, and evidence.
- **Observed procurement:** what the available procurement evidence says was ordered, received, substituted, delayed, or remains unknown, with freshness and evidence.
- **Expected/observed state:** a deterministic pairing for the same scope and canonical item at a requested as-of time.

Scope binds tenant, project, site, and BOM revision. The comparison selects the latest eligible observed record at or before the cutoff. A later record or a record from another scope cannot leak into the answer.

## Missing is not zero

No observation means the system lacks evidence; it does not mean nothing was ordered or received. Unknown, absent, unresolved, zero, complete, and reconciled are distinct states. Outstanding quantity is calculated only from contractually valid inputs.

## Boundary with anomalies

Expected/observed state supplies comparable facts. It does not itself detect an anomaly, predict an outcome, or authorize an action. Those are downstream responsibilities with their own policy, evidence, and authority.

## Canonical sources

- [ADR-020: Expected and observed procurement state](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/020-expected-observed-state.md)
- [ADR-019: Explicit request scope](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/019-explicit-request-scope.md)
- [Procurement use cases](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/product/use-cases.md)
- [Evidence and UX](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/evidence-and-ux.md)
