# Agentic Automation

An agent is a coordinator over typed tools, not an unrestricted operator. It may interpret a request, retrieve evidence, explain deterministic results, or propose work. External effects require explicit authority and policy.

## Two agent classes

- **Development agents** inspect and modify repository artifacts under code review.
- **Operational agents** use narrowly scoped, policy-checked tools against operational state.

Their credentials, prompts, tool permissions, evaluations, and audit trails remain separate. Repository access must not silently become procurement-system authority.

## Guarded action path

```text
request → scoped evidence → deterministic policy → preview
        → human approval when required → idempotent tool call → audit event
```

Controls include explicit tenant/project scope, least-privilege identities, typed tool schemas, dry-run previews, approval expiry, idempotency keys, replay protection, rate limits, and immutable audit evidence.

Models can propose or explain. Policies decide whether an action is allowed, and adapters execute only the approved mechanics. A failed or incomplete precondition must not be converted into apparent success.

## Current boundary

The lab contains constrained chat and evidence-oriented interfaces plus architecture contracts for guarded actions. Broad operational integrations and autonomous procurement actions are not current capability.

## Canonical sources

- [Agent workflows and controls](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/agent-workflows.md)
- [ADR-009: Development and operational agents are distinct](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/009-agent-taxonomy.md)
- [ADR-0002: Evidence-first actions](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/adr/0002-evidence-first-actions.md)
- [Security boundaries](https://github.com/stauntonjr/procurement-intelligence-lab/blob/main/docs/security.md)
