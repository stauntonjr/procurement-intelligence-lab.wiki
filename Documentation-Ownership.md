# Documentation Ownership

The wiki explains the project for human readers. The main repository remains authoritative for anything coupled to code, contracts, delivery state, or acceptance evidence.

## Ownership table

| Information | Canonical home | Wiki role | Update rule |
|---|---|---|---|
| Domain semantics, invariants, stage contracts | Main-repo `docs/architecture/`, `docs/domains/`, ADRs, and tests | Explain concepts and link to the contract | Change the repository first; update the wiki after merge |
| Public interfaces, schemas, error behavior | Code, boundary models, tests, and interface docs | Provide a reader-oriented tour | Never introduce a new contract only in the wiki |
| Architecture decisions and tradeoffs | Accepted ADRs | Summarize the consequence and link to the ADR | Amend/supersede the ADR before changing the summary |
| Current capability and milestone status | `docs/project/handoff.md`, milestone map, Issues, PRs, and GitHub Project | Point readers to current state and explain broad boundaries | Do not infer completion from planned topology or branch work |
| Evaluation methods and results | `docs/evaluation/`, manifests, checked-in artifacts, and CI | Explain why and how evaluation is used | Quality claims require reproducible repository evidence |
| Exploratory tours, learning notes, topic overviews | Wiki | Primary home | Keep claims linked, bounded, and visibly non-authoritative |
| Public source catalog and licensing decisions | Main-repo public-dataset catalog and acquisition manifests | Explain selection principles | Record terms, retrieval/version, checksum, and limits in the repository |
| Contributor and agent operating rules | `AGENTS.md`, skills, development docs | Orientation | Repository instructions control when they differ |

## Change workflow

1. If meaning, behavior, or status changes, update the relevant repository artifact and acceptance evidence first.
2. After that change is merged, refresh affected wiki explanations and links.
3. A wiki-only change may improve navigation, wording, examples, or conceptual explanation, but it may not silently establish architecture or policy.
4. When a wiki page appears stale, link the conflicting repository evidence in the correction.

## Public and interview-safe boundary

- Never publish confidential, proprietary, customer, operational, export-controlled, credential, or secret material.
- Use synthetic examples or demonstrably public sources with recorded provenance and terms.
- Do not describe prototypes or target architecture as production deployments.
- Keep company-specific anecdotes generalized unless an approved public source supports them.
- Do not copy raw chats or hidden reasoning into durable documentation; preserve decisions and evidence instead.

## Canonical sources

- [Issue #26: Documentation and Wiki operating model](https://github.com/stauntonjr/procurement-intelligence-lab/issues/26)
- [Repository constitution](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/AGENTS.md)
- [Project handoff and refresh protocol](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/project/handoff.md)
- [ADR-012: Plan and milestone synchronization](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/012-plan-and-milestone-synchronization.md)
