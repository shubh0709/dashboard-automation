# Phase 5.1 — AWS optimization rollout

## Objective
Deploy and measure individual efficiency improvements without obscuring their impact or reducing security and correctness.

## Steps
1. Deploy compatible model/prompt configuration, checkpoint schemas and independent feature flags for targeted retrieval, compaction, caching, model routing and compute changes.
2. Test staging with long contexts, compaction/resume, provider failures, CI waits, cancellation, security constraints and existing remediation/review suites.
3. Roll out one optimization at a time to matched cohorts with comparable issue complexity, repository ecosystem and baseline policy; record model and configuration versions.
4. Compare total cost per verified fix, input/output/cached tokens, Fargate active seconds, p50/p95 latency, repair/review iterations, verified success and escaped defects. Include failed attempts and supervisor/embedding costs.
5. Establish cost and quality alarms, budget caps and an explicit stop/rollback rule. Revert individual changes if quality or reliability thresholds fail.
6. Expand proven optimizations; publish measured results and limitations, update operational playbooks and schedule periodic reevaluation as models and repositories change.

## Acceptance criteria
Release-specific quality gates passed, metrics attributed correctly, at least one optimization demonstrates measured benefit without unacceptable quality regression, and rollback has been tested. Keep human merge approval and security policies intact.

[Previous: Phase 5.0](PHASE-5.0-COST-OPTIMIZATION.md) | [Roadmap](../../README.md)
