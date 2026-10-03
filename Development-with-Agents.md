# Development with Agents

Repository artifacts are the shared engineering memory. Chat is useful for exploration, but Issues, ADRs, code, tests, evaluation artifacts, and pull requests are the durable record that humans and agents can inspect later.

## Fresh-agent orientation

1. Read `AGENTS.md` and the project handoff.
2. Read the governing Issue and linked ADRs or specifications.
3. Identify the smallest vertical slice and its milestone.
4. State the semantic contract before changing behavior.
5. Implement with evidence, test the real public caller, and review the final diff.
6. Synchronize documentation, handoff, milestone, Issue, and Project state when affected.

The repository distinguishes target architecture from capabilities verified on `main`. Branch names, generated prose, or a passing helper test do not prove delivery.

## Review and challenge discipline

Business semantics require explicit scope/as-of rules, governing policy, retained evidence, typed failures, scenario coverage, and an independent fresh-pass review. A shipped semantic defect also receives a regression oracle and development-agent challenge so the failure remains detectable.

## Safe collaboration

Preserve unrelated work in dirty worktrees. Keep secrets and confidential data out of the repository. Development agents do not inherit operational credentials or action authority. Material decisions discovered in conversation must be promoted deliberately into an Issue, ADR, or project document.

## Canonical sources

- [Repository constitution](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/AGENTS.md)
- [Project handoff](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/project/handoff.md)
- [Agent development loop](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/development/agent-loop.md)
- [Development conventions](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/development/conventions.md)
- [Roadmap stewardship](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/development/roadmap-stewardship.md)
- [Architecture plan synchronization](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/012-plan-and-milestone-synchronization.md)
