# Experiments

Experiments are bounded investigations, not architecture commitments. They answer a named question against a baseline and preserve enough evidence for another person to reproduce or reject the result.

## Experiment record

A useful experiment names:

- the hypothesis and decision it could influence;
- the dataset or synthetic fixture, version, terms, and checksum;
- the baseline and candidate implementations;
- metrics, thresholds, cost, latency, and failure criteria;
- code, configuration, model, prompt, and environment versions;
- results, limitations, and an explicit adopt/evaluate/reject disposition.

Provider claims stay labeled as provider claims until tested. An experiment may justify an adapter or ADR, but the technology does not enter the semantic core merely because a proof of concept works.

## Current investigation areas

- document layout, table reconstruction, and schema mapping;
- conservative product/entity resolution;
- lexical, vector, graph, and fused retrieval;
- evidence-grounded numerical reasoning;
- forecasting and anomaly proxies;
- agent frameworks and development-agent quality.

## Public-data boundary

Use synthetic data first. Before acquiring or redistributing public data, record the source URL, retrieval date/version, license or terms decision, checksum, and intended use. Public proxy datasets can test components, but they do not establish end-to-end procurement validity.

## Canonical sources

- [Technology evaluation register](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/technology-register.md)
- [Public dataset catalog](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/public-datasets.md)
- [Open questions and hypotheses](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/open-questions.md)
- [Agent-framework evaluation contract](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture/agent-framework-evaluation.md)
