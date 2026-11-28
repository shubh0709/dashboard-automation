# Phase 3.1 — AWS memory rollout

## Objective
Safely activate persistent agent memory and verify that retrieval helps production remediation.

## Steps
1. Verify pgvector support for selected RDS PostgreSQL configuration; apply additive migrations, tenant-scoped access controls, indexes and backups.
2. Configure embedding provider credentials, versioned embedding models and bounded indexing jobs. Keep source records and vectors traceable; avoid storing secrets or unnecessary code.
3. Backfill only eligible verified remediation/review records and observed failure evidence. Preserve source revisions and trust labels. Make jobs resumable and idempotent.
4. Run staging acceptance tests for retrieval, stale records, invalidation, tenant isolation, deletion and fallback when retrieval is unavailable.
5. Start production shadow retrieval, inspect relevance and compare with the no-memory baseline; then enable context injection for a small cohort.
6. Track retrieval latency, hit quality, stale hits, verified fix rate, reviewer quality, iterations and cost per verified fix.
7. Expand gradually. Roll back by disabling retrieval or promotion independently; preserve audit history and use compatible schema migrations.

## Acceptance criteria
No cross-tenant leakage, stale/incompatible memory rejected, verified records traceable, retrieval failure does not block safe core remediation, and measured benefit supports broader rollout.

[Previous: Phase 3.0](PHASE-3.0-AGENT-MEMORY.md) | [Next: Phase 4.0](PHASE-4.0-SUPERVISOR.md)
