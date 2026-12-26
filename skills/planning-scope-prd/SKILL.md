---
name: planning-scope-prd
description: Turn a raw feature or project request into a tight PRD, acceptance criteria, non-goals, and edge cases before coding. Use during early planning, scope checks, or client/stakeholder requirement alignment.
---

# Planning: Scope & PRD

## Workflow
1. Restate the core user problem and measurable success metric in 1-2 sentences.
2. Separate **In Scope (MVP)** from **Out of Scope / Non-Goals** to prevent scope creep.
3. Define user flows as numbered steps, including auth, permissions, and empty/loading/error states.
4. List edge cases, failure modes, and data/privacy constraints (e.g., PII, rate limits, offline/stale state).
5. Write testable acceptance criteria (Given/When/Then or explicit checkboxes).
6. Flag open questions that actually block implementation; keep assumptions explicit for the rest.

## Rules
- Do not invent APIs, third-party quotas, or unverified constraints; mark unknowns as `ASSUMPTION` or `BLOCKER`.
- Prefer the smallest shippable slice over multi-phase architecture speculation.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Goal & Metric**
- **In Scope vs. Non-Goals**
- **User Flows & States**
- **Edge Cases & Constraints**
- **Acceptance Criteria**
- **Open Questions (Blockers Only)**
