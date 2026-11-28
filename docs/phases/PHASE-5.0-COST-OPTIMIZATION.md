# Phase 5.0 — Context and cost optimization

## Objective
Reduce cost and latency per verified remediation while preserving review quality and security. Build on instrumentation introduced in Phase 1 and experience from Phases 2–4.

```mermaid
flowchart TD
 A[Agent execution] --> B[Track token use and evidence]
 B --> C{Context threshold reached?}
 C -->|No| A
 C -->|Yes| D[Persist raw history and artifacts]
 D --> E[Compact structured checkpoint]
 E --> F[Validate goal, revision and pending work]
 F --> G[Fresh context plus targeted retrieval]
 G --> A
```

## Implementation
1. Attribute input/output/cached tokens, model calls, retries, tool executions, Fargate active time, review cycles and verification outcomes to runs. Compute cost per verified fix including failed-run spend, not just successful call cost.
2. Use diff-first review and targeted repository retrieval: symbol/dependency navigation, relevant file reads, reusable repo summaries, bounded log output and scope expansion when justified. Preserve three independent reviewer coverage unless a later policy explicitly changes it.
3. Add model-aware context compaction before the context window limit. Persist raw history externally; summarize goal, constraints, current revision, decisions, failed attempts, evidence references and pending work. Validate checkpoint completeness and fetch exact source evidence when needed. Use configurable thresholds rather than assuming a fixed 100k tokens works for every model.
4. Add provider-supported prompt caching and stable prompt prefixes where supported. Route simple tasks to cheaper capable models or deterministic tools; escalate complex tasks based on evidence and quality benchmarks.
5. Optimize compute through bounded queues, task right-sizing, autoscaling, and releasing agent compute during asynchronous CI waits. Keep resource limits, cancellation and reconciliation.
6. Run controlled comparisons for each change using versioned prompts/models, representative fixes and seeded defects. Measure cost, latency, iteration count, defect detection and verified success.

## Acceptance criteria
Measured improvement in median/tail cost per verified fix or latency with no unacceptable drop in verification, review defect detection or security. Compacted runs retain critical constraints and evidence; stale summaries do not override current source. Set numerical targets after collecting baseline data.

## Boundaries
Compaction is lossy and costs tokens itself; it does not justify infinite execution. Cost savings and improvement on subsequent runs are hypotheses to validate, not guarantees.

[Previous: Phase 4.1](PHASE-4.1-AWS-DEPLOYMENT.md) | [Next: Phase 5.1](PHASE-5.1-AWS-DEPLOYMENT.md)
