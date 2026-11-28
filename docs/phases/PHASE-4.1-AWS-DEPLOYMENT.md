# Phase 4.1 — AWS supervisor rollout

## Objective
Deploy intelligent supervision progressively, avoiding premature interruption of legitimate remediation work.

## Steps
1. Deploy compatible workflow versions, progress telemetry and supervisor service/runtime configuration; add least-privilege credentials and supervisor-specific cost caps.
2. Validate staging scenarios: looping agent, worker crash, hung command, repeated test failures, legitimate long-running repair, cancellation and task cleanup.
3. Enable monitor-only mode for production pilot: record recommendations without intervention. Compare recommendations with actual outcomes and calibrate triggers by task complexity.
4. Enable low-risk actions first (guidance and replanning at safe checkpoints), then controlled stop/escalation for a small cohort. Keep kill switch and independent deterministic limits.
5. Monitor false interventions, prevented loops, wasted tokens/compute, success rate, active task count and orphan tasks. Alert on budget violations and repeated infrastructure failures.
6. Expand only when outcomes support intervention. Roll back to monitor-only or disabled mode for new runs using compatible workflow versions.

## Acceptance criteria
Staging fault-injection passes, monitor-only recommendations assessed, authorized interventions execute reliably, no stale task publishes after cancellation, and rollout shows acceptable quality and cost.

[Previous: Phase 4.0](PHASE-4.0-SUPERVISOR.md) | [Next: Phase 5.0](PHASE-5.0-COST-OPTIMIZATION.md)
