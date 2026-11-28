# Snyk Resolver — Dashboard Automation

A Docker-first, multi-agent vulnerability remediation platform: select repositories, resolve Snyk findings, create GitHub PRs, repair CI failures, and progressively improve review quality and execution efficiency.

**Status:** planning only. No application code or cloud resources deployed yet.

## Roadmap
| Phase | Development plan | Deployment plan |
|---|---|---|
| 1 | [Core remediation](docs/phases/PHASE-1.0-CORE-REMEDIATION.md) | [AWS core pilot](docs/phases/PHASE-1.1-AWS-DEPLOYMENT.md) |
| 2 | [Multi-agent code review](docs/phases/PHASE-2.0-CODE-REVIEW.md) | [Reviewer rollout](docs/phases/PHASE-2.1-AWS-DEPLOYMENT.md) |
| 3 | [Agent memory](docs/phases/PHASE-3.0-AGENT-MEMORY.md) | [Memory rollout](docs/phases/PHASE-3.1-AWS-DEPLOYMENT.md) |
| 4 | [Intelligent supervisor](docs/phases/PHASE-4.0-SUPERVISOR.md) | [Supervisor rollout](docs/phases/PHASE-4.1-AWS-DEPLOYMENT.md) |
| 5 | [Cost and context optimization](docs/phases/PHASE-5.0-COST-OPTIMIZATION.md) | [Optimization rollout](docs/phases/PHASE-5.1-AWS-DEPLOYMENT.md) |

Each development phase is tested locally in Docker Compose, then deployed to AWS staging and promoted to a restricted production pilot after explicit approval.

## Proposed technology responsibilities
React dashboard; NestJS API; PostgreSQL application state; Temporal durable remediation lifecycle; LangGraph agent reasoning; ECS Fargate isolated cloud execution; AWS Step Functions separate infrastructure/task lifecycle workflow; AWS CDK infrastructure provisioning; pgvector in Phase 3. ZooKeeper is not required.

## Delivery rules
Human merge approval, bounded execution budgets, scoped credentials, sandboxed untrusted code, verified vulnerability resolution, audited outcomes and metrics from Phase 1. Track cost per verified fix and quality before claiming improvements. Never commit credentials or company-specific findings to this repository.

Detailed HLD and LLD follow roadmap approval. Exact cloud sizing, Temporal hosting, provider/model selection and numerical optimization targets remain open design decisions.
