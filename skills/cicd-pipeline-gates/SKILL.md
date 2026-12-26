---
name: cicd-pipeline-gates
description: Design and harden CI/CD pipelines (e.g., GitLab CI, GitHub Actions) with caching, least-privilege OIDC/tokens, SAST/secret scanning, artifact retention, and gated deployments. Use when editing pipelines or debugging slow/flaky jobs.
---

# CI/CD: Pipeline & DevSecOps Gates

## Workflow
1. Order stages to fail fast: lint/typecheck & secret/SAST scan -> unit/integration tests -> build/artifact -> DAST/staging smoke -> manual/protected prod deploy.
2. Scope permissions: least-privilege job tokens, short-lived OIDC/federated auth where possible, protected branches/environments, and masked/protected CI variables.
3. Optimize speed safely: key caches by lockfile/toolchain hash, separate dependency-install layers, parallelize independent jobs, and set explicit job timeouts.
4. Make jobs deterministic and idempotent: avoid mutable tags in runners/images, upload build artifacts with expiry, and keep rollback/re-run steps documented.

## Rules
- Never echo CI secrets or dump full environment variables in job logs.
- Flag unpinned third-party actions/templates or missing approval gates on production/signing jobs.

## Output Template
- **Stage DAG & Quality Gates**
- **Auth, Runners & Secret Controls**
- **Cache & Runtime Optimizations**
- **Pipeline Diff / Config**
