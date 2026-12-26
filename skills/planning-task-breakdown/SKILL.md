---
name: planning-task-breakdown
description: Break an approved PRD or Android architecture plan into sequenced, verifiable engineering tasks with dependencies, estimates, and test gates. Use right before starting sprints, branches, or autonomous coding runs.
---

# Planning: Task Breakdown & Execution Plan (Android)

## Workflow
1. Group work into vertical slices (end-to-end usable screens/flows) rather than isolated horizontal layers when possible.
2. Order tasks by dependency DAG; identify critical path and parallelizable items.
3. Attach a concrete verification step to every task (unit test, Compose UI test, emulator/device QA, `./gradlew lint testDebugUnitTest`).
4. List top technical/delivery risks with triggers and mitigations (SDK upgrades, Play review, permission changes).
5. Define a "Definition of Done" (ktlint/detekt, tests, ProGuard/R8 check, migration notes, release track check).

## Rules
- Keep each task small enough to review in one PR/MR.
- Separate code changes from Gradle/CI/Play Console release tasks.
- Do not pad with generic filler tasks.

## Output Template
- **Milestone / Vertical Slices**
- **Task Table (ID, Task, Depends On, Verify)**
- **Risks & Mitigations**
- **Definition of Done**
