# Phase 1.1 — AWS core deployment

## Objective
Deploy the proven Docker-first remediation MVP to AWS staging and then to a restricted production pilot. Reuse immutable application images rather than rebuilding architecture for cloud.

## Architecture
```mermaid
flowchart TD
 UI[Dashboard] --> API[ECS Fargate API]
 API --> DB[(RDS PostgreSQL)]
 API --> T[Temporal service]
 T --> W[ECS Temporal workers]
 W --> S[Step Functions: sandbox lifecycle]
 S --> F[Isolated Fargate task]
 F --> EXT[GitHub / Snyk / model APIs]
 GH[GitHub webhooks] --> API
 W --> CW[CloudWatch]
 F --> CW
```

## Implementation
1. Define AWS CDK stacks for VPC, security groups, ECR, ECS, RDS, Secrets Manager, IAM, ingress and CloudWatch. Separate staging and production configurations.
2. Build and test the same application images used locally; publish immutable digests to ECR using GitHub Actions and short-lived AWS authentication. Use compatible CPU architecture and pin dependencies.
3. Deploy API and Temporal workers as ECS services; launch per-job isolated Fargate tasks for untrusted repository commands. Keep execution credentials separate from application and infrastructure credentials; enforce resource and network policies.
4. Choose Temporal Cloud or a production-grade self-hosted deployment after evaluating cost and operational burden; never use the development server in production.
5. Use Step Functions for an AWS-specific sandbox provisioning, task lifecycle and cleanup workflow. Temporal remains the sole owner of the remediation lifecycle; use stable execution identifiers and reconcile ambiguous launches. The exact integration contract is to be defined in HLD.
6. Configure RDS backups, migrations, secrets rotation, signed GitHub webhook ingress, and scoped Snyk/GitHub/LLM access. Store large redacted artifacts in encrypted object storage if needed.
7. Run real integration tests on staging: CI repair, verification, cancellation, duplicate webhooks, worker recovery, task cleanup and bounded parallel runs.
8. Promote to an allowlisted production pilot only after approval; configure spend alarms, concurrency caps, dashboards, alerts and rollback to compatible prior image digests.

## Acceptance criteria
- End-to-end remediation succeeds from AWS without a local machine.
- Durable workflows recover after worker restart during CI wait; no orphan tasks or duplicate PRs.
- No secrets in logs or model context; scoped permissions and execution isolation tested.
- CI and vulnerability verification required; human merge approval retained.
- Staging rollback and database recovery procedures exercised.

## Notes
Docker mocks cannot reproduce AWS managed-service semantics exactly. AWS account, external API credentials, networking and Temporal hosting are prerequisites; actual services and costs must be verified during HLD and deployment.

## Navigation
[Previous: Phase 1.0](PHASE-1.0-CORE-REMEDIATION.md) | [Next: Phase 2.0](PHASE-2.0-CODE-REVIEW.md)
