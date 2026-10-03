# Hybrid Retrieval

Procurement investigation benefits from several retrieval modes. Structured filters handle exact scope and dates; lexical search is strong on part numbers; vector similarity helps with paraphrase and noisy descriptions; graph traversal can follow relationships and provenance.

The project treats those modes as complementary, benchmarked projections—not as competing sources of truth.

## Projection contract

A retrieval projection is built from canonical ledger entries under a versioned request. Its manifest records implementation/configuration identity, source entries, source as-of time, lifecycle status, and record time. Results retain the source assertion, evidence, projection identity, score, and epistemic status.

Only a ready projection may serve results. Failed, deleted, incompatible, cross-scope, or unsupported projections fail closed instead of silently returning stale data.

## Current boundary

The repository includes a dependency-free in-memory lexical lifecycle foundation. Vector databases, graph stores, fusion/reranking, and quality claims remain later adapter and benchmark work. No provider has been selected merely because it appears in an architecture diagram or experiment note.

## How selection should happen

Evaluate retrieval by query type and evidence needs. Report Recall@k, nDCG or comparable relevance measures, grounding/evidence coverage, freshness, scope isolation, latency, cost, and failure behavior. Adoption requires a reproducible baseline and manifest.

## Canonical sources

- [ADR-018: Rebuildable retrieval projections](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/018-rebuildable-retrieval-projections.md)
- [Architecture tradeoffs](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/architecture.md)
- [Evaluation strategy](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/strategy.md)
- [Public retrieval benchmarks](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/public-datasets.md#4-retrieval-evidence-grounded-qa-and-numerical-reasoning)
