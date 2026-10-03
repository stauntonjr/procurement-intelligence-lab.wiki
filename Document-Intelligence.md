# Document Intelligence

Document intelligence turns source artifacts into structured, traceable claims without pretending that extraction is truth.

## The sequence matters

1. **Ingest** establishes the immutable artifact boundary and its identity.
2. **Structure** records layout, cells, regions, text, and coordinates without forcing a procurement schema.
3. **Map** interprets that structure against a versioned schema.
4. **Normalize** makes values, units, and diagnostics comparable.
5. **Assert** records what the source claims, with evidence and epistemic status.

Separating structure from mapping lets the same extracted table support alternate schemas and human correction. Preserving assertions before identity resolution keeps later mistakes reviewable.

## Provenance

Each transformation records durable inputs, outputs, schema references, implementation identity, version, and execution context. Model-backed transformations additionally require provider/model revision and prompt/template/schema versions. The record excludes secrets, raw private prompts, hidden reasoning, and complete chat transcripts.

## Evaluation focus

Extraction quality is not one score. The lab evaluates field accuracy, localization, line-item grouping, mapping coverage, normalization validity, abstention, and evidence completeness. Deterministic parsing is preferred where structure exists; model extraction must be schema-constrained and reviewable.

## Current boundary

The runnable synthetic path includes coordinate-aware XLSX processing and typed line-level evidence. PDF and broader model-backed document processing remain evaluation targets, not implied current capability.

## Canonical sources

- [M1 XLSX evidence-backed slice](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/development/m1-xlsx-slice.md)
- [ADR-002: Structure before mapping](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/002-structure-before-mapping.md)
- [ADR-017: Execution and decision provenance](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/017-execution-and-decision-provenance.md)
- [Evidence-contract test matrix](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/evidence-contract.md)
- [Public document benchmark candidates](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/evaluation/public-datasets.md#2-document-layout-tables-and-line-item-extraction)
