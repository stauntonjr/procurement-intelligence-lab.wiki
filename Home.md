# Procurement Intelligence Lab Wiki

Procurement Intelligence Lab is a public, synthetic-data reference architecture for trustworthy BOM and procurement intelligence. This wiki is the human-oriented tour: it explains the ideas, tradeoffs, and experiments without duplicating the contracts that live with the code.

> **Source-of-truth boundary:** code-coupled truth lives in the main repository's [`docs/`](https://github.com/stauntonjr/procurement-intelligence-lab/tree/main/docs), ADRs, tests, Issues, and pull requests. If wiki prose and those artifacts disagree, follow the repository and correct the wiki.

## Start here

- New to the project: [Vision](Vision) → [Architecture Tour](Architecture-Tour) → [BOM & Procurement Domain](BOM-and-Procurement-Domain)
- Following the evidence pipeline: [Document Intelligence](Document-Intelligence) → [Entity Resolution](Entity-Resolution) → [Expected vs Observed State](Expected-vs-Observed-State) → [Anomaly Detection](Anomaly-Detection)
- Exploring search and intelligence: [Hybrid Retrieval](Hybrid-Retrieval) → [Forecasting](Forecasting) → [Agentic Automation](Agentic-Automation)
- Evaluating or contributing: [Evaluation Philosophy](Evaluation-Philosophy) → [Experiments](Experiments) → [Development with Agents](Development-with-Agents)
- Deciding where information belongs: [Documentation Ownership](Documentation-Ownership)

## The idea in one path

```text
artifact → structure → mapping → normalized observation → source assertion
         → identity decision → reconciliation → operational state
         → derived fact → anomaly → prediction → decision → action
```

The important separations are intentional: a document's claim is not automatically truth; similarity is not identity; reconciled state is not raw evidence; an anomaly is not a prediction; and a recommendation is not authorization to act.

## What exists and what is still a target

The repository contains a runnable evidence-first synthetic vertical, including coordinate-aware XLSX handling, source assertions, conservative entity resolution, explicit reconciliation, expected/observed state, constrained chat, an evidence inspector, an append-only ledger boundary, deterministic anomaly contracts, and a rebuildable lexical retrieval-projection foundation.

The complete architecture is broader than the current implementation. Durable production persistence, broader retrieval adapters and benchmarks, forecasting, operational integrations, and guarded external actions remain acceptance-driven work. Use the main repository's [project handoff](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/project/handoff.md) and [milestone map](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/development/milestone-map.md) for current status.

## Safe public boundary

This wiki contains no confidential, proprietary, export-controlled, customer, or operational procurement data. Examples must be synthetic or demonstrably public, and public sources must retain their provenance, license or terms decision, retrieval date, and limitations. The lab demonstrates architecture and evaluation practice; it is not a production procurement authority.

This structure implements [Issue #26: Documentation and Wiki operating model](https://github.com/stauntonjr/procurement-intelligence-lab/issues/26).
