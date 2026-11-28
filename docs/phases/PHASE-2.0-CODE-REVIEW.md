# Phase 2.0 — Multi-agent code review

## Objective
Add three independent reviewer agents (Claude, OpenAI and Gemini) and a review synthesizer. Resolve blocking concerns before PR creation and repeat review whenever CI repairs change code.

```mermaid
flowchart TD
 A[Fixer patch] --> B[Local build and tests]
 B -->|Fail| A
 B -->|Pass| C[Immutable candidate revision]
 C --> D[Claude reviewer]
 C --> E[OpenAI reviewer]
 C --> F[Gemini reviewer]
 D --> G[Synthesizer]
 E --> G
 F --> G
 G --> H{Blocking or unresolved concerns?}
 H -->|Yes within budget| A
 H -->|No| I[Create or update PR]
 H -->|Budget exhausted| J[Escalate]
 I --> K[CI checks]
 K -->|Code failure| A
 K -->|Pass| L[Snyk verification and human review]
```

## Implementation
1. Define a provider-neutral review contract: candidate revision/base SHA, diff, finding objective, test evidence and repository read-only tools. Reviewers may request relevant files and run approved analysis commands in isolation; do not grant write access.
2. Run all three reviewers concurrently on the same immutable revision. Review correctness, security, compatibility, regressions, test quality and unnecessary changes. Return structured findings with severity, confidence, file/line, evidence and proposed resolution.
3. Implement synthesizer: deduplicate findings, preserve source reviewer provenance, resolve supported disagreements and retain unresolved high-severity concerns. An unavailable reviewer is not an approval.
4. Route actionable findings to fixer. Run local tests again, invalidate old reviews and repeat all three reviews for changed revision. Bound retries, spend and wall time. Escalate unresolved disagreement or exhausted budgets.
5. Only open/update PR with accepted revision; any later CI-driven code changes pass through tests and the review gate again. Require latest-commit CI and Snyk verification.
6. Store review rounds, structured findings, synthesis decisions, provider errors and costs; expose them in dashboard.
7. Evaluate with seeded security/correctness defects and clean patches; measure false positives, defect detection, convergence and cost.

## Acceptance criteria
All three reviews completed for the final revision; blocking findings fixed or escalated, not silently suppressed. A seeded defect triggers a repair and fresh review; provider timeout does not count as approval. Existing Phase 1 acceptance suite remains green.

## Boundaries
No learned memory yet. Use explicit reviewer budgets and scoped context, human approval for merge, and independent reviewer evidence rather than assuming three models guarantee correctness.

[Previous: Phase 1.1](PHASE-1.1-AWS-DEPLOYMENT.md) | [Next: Phase 2.1](PHASE-2.1-AWS-DEPLOYMENT.md)
