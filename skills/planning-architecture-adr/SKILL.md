---
name: planning-architecture-adr
description: Design system boundaries, data models, API contracts, and ADR trade-offs before implementation. Use when choosing rendering strategies, state/token sync, storage schemas, or cross-platform shared modules.
---

# Planning: Architecture & ADR

## Workflow
1. Inspect existing repo conventions, runtime boundaries (client, SSR/edge, native, CI/CD), and dependencies first.
2. Map data flow end-to-end: inputs, validation, auth/session propagation, persistence, and error recovery.
3. Propose at most 2-3 viable options; compare latency, operational complexity, security surface, and maintainability.
4. Select one recommendation and record an ADR-style rationale plus rollback/migration strategy.
5. Define contracts (schemas, endpoints, env vars, config flags) before any task breakdown.

## Rules
- Never recommend storing secrets in client bundles or committed config files.
- Explicitly address backward compatibility, migrations, and deep/shared links when changing routes or schemas.
- Keep diagrams concise (text/Mermaid only when clarity improves).

## Output Template
- **Context & Boundaries**
- **Data Flow & Contracts**
- **Options & Trade-offs**
- **Decision (ADR)**
- **Migration & Rollback Plan**
