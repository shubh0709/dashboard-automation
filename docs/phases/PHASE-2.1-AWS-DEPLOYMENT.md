# Phase 2.1 — AWS reviewer rollout

## Objective
Introduce the review layer without disrupting existing remediation workflows.

## Steps
1. Build versioned reviewer/synthesizer application images; deploy additive review schema migrations and compatible Temporal workflow versions.
2. Configure model provider credentials in Secrets Manager, scoped reviewer permissions, provider concurrency/rate limits, bounded tool calls and run-level spend caps.
3. Deploy to staging. Exercise three-way parallel reviews, synthesizer disagreement, missing provider, fresh reviews after CI fixes and cancellation.
4. Enable shadow review in a small allowlisted production cohort: report findings without enforcing the new gate. Compare with human reviews and seeded cases; distinguish shadow results from enforced approvals.
5. Enable blocking reviews for new jobs under an explicit release flag. Maintain the chosen policy per run to avoid mid-run changes; verify final revision coverage.
6. Monitor per-provider latency, token cost, false positives, disagreement, review iterations, remediation success and regression reports.
7. Expand gradually after quality and reliability checks. Roll back by disabling the new feature for new runs under approved policy and using compatible image versions; never report bypassed reviews as passed.

## Acceptance criteria
All three reviewer integrations pass staging tests, shadow findings are assessed, enforced gates work for the pilot, and rollback is exercised without losing active run history. No automatic merge.

[Previous: Phase 2.0](PHASE-2.0-CODE-REVIEW.md) | [Next: Phase 3.0](PHASE-3.0-AGENT-MEMORY.md)
