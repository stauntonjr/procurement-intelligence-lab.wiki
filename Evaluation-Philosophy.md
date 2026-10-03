# Evaluation Philosophy

Evaluation follows the semantic pipeline. A good end-to-end answer cannot excuse a broken evidence link, and a good component score cannot prove the public caller works.

## Layered evidence

The project uses unit, contract, integration, regression, golden, system, application-agent, and development-agent evaluations. Relevant measures include:

- extraction field accuracy, localization, line grouping, and abstention;
- mapping coverage and normalization validity;
- source-assertion provenance completeness;
- entity-resolution candidate recall, false merges, abstention, and review load;
- reconciliation and deterministic calculation correctness;
- retrieval relevance, grounding, freshness, and scope isolation;
- anomaly precision at an alert budget and explanation completeness;
- agent authorization, tool-policy, evidence, and idempotency behavior.

## Reproducibility contract

Every quality claim should name a versioned dataset/fixture, schema, code revision, model and prompt versions when applicable, thresholds, environment, baseline, and expected tolerance. Model or algorithm swaps require benchmark evidence. A test of a helper is not acceptance evidence for the CLI, HTTP route, browser flow, or installed package that users actually call.

## Failure is evidence too

Empty, missing, stale, future, duplicate, conflicting, cross-scope, zero, negative, fractional, and boundary cases matter. Unknown and unresolved must not become successful zero values. A reliable evaluation records typed failures and abstentions rather than measuring only happy-path fluency.

## Canonical sources

- [Evaluation strategy](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/strategy.md)
- [Evaluation overview](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation.md)
- [Evidence-contract matrix](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/evidence-contract.md)
- [ADR-010: Architecture benchmark obligation](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/010-architecture-benchmark-obligation.md)
- [ADR-021: Semantic quality and agent challenge harness](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/021-semantic-quality-and-agent-challenge-harness.md)
