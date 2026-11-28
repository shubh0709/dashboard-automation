# Phase 4.0 — Intelligent agent supervisor

## Objective
Detect stalled or drifting agents and reduce wasted compute through evidence-based intervention. Hard safety limits already exist from Phase 1; this adds intelligent progress checks.

```mermaid
flowchart TD
 A[Temporal lifecycle] --> B[Fixer / reviewer execution]
 B --> C[Progress checkpoints and evidence]
 C --> D[Deterministic progress rules]
 D --> E[Supervisor reasoning when needed]
 E --> F{Decision}
 F -->|Continue| B
 F -->|Narrow or replan| B
 F -->|Stop or escalate| G[Temporal cancels or pauses safely]
 H[Hard budgets and timeouts] --> G
```

## Implementation
1. Separate worker liveness from semantic progress. Use Temporal activity heartbeats/task health for liveness; track elapsed active execution, repeated errors/tool calls, unchanged diff, objective coverage, review cycles, tokens and cost for progress.
2. Persist compact checkpoints: original finding, scope constraints, current revision, attempted strategies, test evidence and remaining budget.
3. Implement deterministic triggers for looping, no progress, scope expansion and nearing budget. Invoke a supervisor model only when useful or at configured checkpoints; avoid expensive monitoring during passive CI waits.
4. Define structured decisions: continue, narrow scope, replan, switch strategy, request human input or stop. Include rationale and evidence. Supervisor cannot override security, review requirements or hard budgets.
5. Temporal applies permitted interventions and owns cancellation/reconciliation; LangGraph consumes approved guidance at safe boundaries. Cancel or clean up isolated execution safely and prevent stale workers publishing changes.
6. Expose interventions, reasons and progress history in dashboard. Evaluate seeded drift, repeated failures, unrelated edits, false interventions and crashes.

## Acceptance criteria
Detect seeded loops and unrelated edits, replan or terminate within limits, recover safely from worker failures, and demonstrate fewer wasted attempts without unacceptable loss in verified success. Human escalation and deterministic limits remain independent of supervisor availability.

[Previous: Phase 3.1](PHASE-3.1-AWS-DEPLOYMENT.md) | [Next: Phase 4.1](PHASE-4.1-AWS-DEPLOYMENT.md)
