# Phase 1.0 — Core AI remediation MVP

## Objective
Build a complete local Docker-first workflow from Snyk findings to a verified GitHub pull request, with automatic CI failure repair. No AI code reviewers, semantic memory or intelligent supervisor yet.

## Workflow
```mermaid
flowchart TD
 A[Snyk API] --> B[Dashboard: select repositories]
 B --> C[NestJS API]
 C --> D[Temporal workflow per repository]
 D --> E[Isolated LangGraph fixer]
 E --> F[Local build and tests]
 F -->|Fail within budget| E
 F -->|Pass| G[Create or update GitHub PR]
 G --> H[Wait for CI on latest commit]
 H -->|Code failure within budget| E
 H -->|Pass| I[Snyk verification on patched revision]
 I -->|Still vulnerable within budget| E
 I -->|Verified| J[Ready for human review]
 E -->|Budget exhausted| K[Escalate]
 H -->|Timeout or persistent infrastructure failure| K
 I -->|Cannot verify| K
 J --> L[Dashboard]
 K --> L
```

## Implementation plan
1. Set up TypeScript monorepo with React dashboard, NestJS API, Temporal worker, LangGraph runtime and shared contracts. Run application services, PostgreSQL, Temporal development server and isolated execution locally using Docker Compose. External Snyk, GitHub and model APIs remain external.
2. Implement Snyk adapter: authentication, pagination, organization/project discovery, repository mapping, severity, affected package/version, fixability and finding fingerprints. Provide fixtures and a real API test path.
3. Build repository selection and run dashboard; create a remediation workflow per selected repository, with bounded concurrency and one active run per repository initially. Persist run, attempt, finding, PR, cost and status data in PostgreSQL.
4. Implement GitHub adapter with scoped credentials, clone, branch, commit, push and PR creation/update. Use stable job identifiers and reconciliation to avoid duplicate PRs.
5. Implement the LangGraph fixer: inspect manifests and lockfiles, select upgrade, edit relevant code, run build/tests, capture evidence. Start with npm/TypeScript; define ecosystem adapter boundaries for Python and Java, without claiming those are supported in MVP.
6. Temporal owns durable lifecycle, cancellation, timeouts, retries and CI wait; LangGraph owns bounded reasoning and tool use. Authenticate and deduplicate GitHub webhooks, reconcile missed events by polling, correlate checks to current commit SHA and distinguish code failures from infrastructure/flaky failures.
7. Run Snyk verification on the patched revision; green CI alone is not proof of remediation. If scan cannot confirm, mark unverified. Keep the PR open for human merge approval.
8. Expose per-repo status, attempts, logs, PR links, CI state, vulnerability verification, errors and estimated token/compute costs in dashboard.

## Safety and observability
Use isolated disposable workspaces, scoped secrets, resource/egress limits, wall-clock and token/spend budgets and finite repair attempts. Treat repository contents and CI logs as untrusted. Do not disable tests, weaken security policy or bypass branch protection to obtain a green status. Redact secrets. Record job events and model/tool costs from day one.

## Acceptance criteria
- Select a test repository and retrieve a real or fixture finding, followed by real vulnerability verification.
- Create one PR, deliberately fail CI, repair it on the same PR, and obtain successful required checks on the final commit.
- Verify targeted vulnerability is resolved; dashboard accurately distinguishes success, failure and unverified.
- Recover a workflow across worker restart during CI wait; duplicate events do not create duplicate PRs.
- Cancellation and budget exhaustion stop execution safely.
- Multiple selected repositories run within configured concurrency; no auto-merge.

## Out of scope
AI reviewer panel (2.0), semantic memory (3.0), intelligent supervisor (4.0), advanced optimization (5.0). Detailed HLD/LLD and provider/runtime choices follow roadmap approval.

## Next
[Phase 1.1 — AWS deployment](PHASE-1.1-AWS-DEPLOYMENT.md)
