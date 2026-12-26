---
name: planning-task-breakdown
description: Break an approved PRD or architecture plan into sequenced, verifiable engineering tasks with dependencies, estimates, and test gates. Use right before starting sprints, branches, or autonomous coding runs.
---

# Planning: Task Breakdown & Execution Plan

## Workflow
1. Group work into vertical slices (end-to-end usable increments) rather than isolated horizontal layers when possible.
2. Order tasks by dependency DAG; identify critical path and parallelizable items.
3. Attach a concrete verification step to every task (unit/integration test, manual QA check, build/typecheck, or staging smoke test).
4. List top technical/delivery risks with triggers and mitigations.
5. Define a "Definition of Done" (lint, tests, docs, env/migration notes, rollout check).

## Rules
- Keep each task small enough to review in one PR/MR.
- Separate code changes from infra/config/release tasks (e.g., migrations, feature flags, store review prep).
- Do not pad with generic filler tasks.

## Output Template
- **Milestone / Vertical Slices**
- **Task Table (ID, Task, Depends On, Verify)**
- **Risks & Mitigations**
- **Definition of Done**
