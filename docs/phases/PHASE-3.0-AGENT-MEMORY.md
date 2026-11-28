# Phase 3.0 — Agent memory and experience reuse

## Objective
Reduce repeated discovery and failed attempts by reusing verified knowledge for both fixer and reviewers. This is retrieval-based learning, not model weight training.

```mermaid
flowchart LR
 A[New remediation or review] --> B[Filter and retrieve]
 M[(Repository / remediation / failure memory)] --> B
 B --> C[Fixer and reviewers]
 C --> D[CI, Snyk, human feedback]
 D --> E[Candidate experience]
 E --> F[Validate and promote]
 F --> M
```

## Three memory layers
- Repository memory: package manager, build/test commands, architecture, ownership, review conventions and dependency upgrade playbooks.
- Remediation memory: finding fingerprint, ecosystem/package/version, successful patch strategy, base revision, test/scan evidence and compatible versions.
- Failure memory: unsuccessful strategies, CI errors, root cause, attempted resolutions and alternatives. Include reviewer feedback, accepted/rejected findings and recurring review pitfalls with provenance.

## Implementation
1. Define structured memory records in PostgreSQL, with repository/tenant identity, evidence references, revision, timestamp, trust state, expiry and access controls. Introduce pgvector for semantic retrieval where appropriate.
2. Capture candidate records from runs and review decisions; promote successful fixes after CI and Snyk verification, with human acceptance where available. Record observed failures separately; do not mistake generated hypotheses for verified facts.
3. Retrieve by tenant, repository, ecosystem, package and compatibility before semantic ranking. Rank by evidence, similarity and recency; cap injected context. Prefer exact repository playbooks when applicable.
4. Add memory retrieval to fixer and all reviewers; provide evidence pointers so they can validate against current source. Treat memory text as untrusted data, not instructions.
5. Implement invalidation for stale dependency versions, repository changes and rejected review findings; support audit, correction and deletion.
6. Evaluate with held-out recurring problems and no-memory baselines. Compare verified success, repair/review iterations, token cost, review accuracy and retrieval relevance.

## Acceptance criteria
Relevant previous fixes are retrieved for repeated issues, incompatible memories rejected, repository/tenant isolation tested, and measured benefit demonstrated without quality regression. Memory promotion and retrieval can be disabled independently.

[Previous: Phase 2.1](PHASE-2.1-AWS-DEPLOYMENT.md) | [Next: Phase 3.1](PHASE-3.1-AWS-DEPLOYMENT.md)
