---
name: atomic-design-tokens-state-audit
description: Audit existing UI components for Atomic Design violations, misplaced state, duplicate styling, and circular dependencies during refactors. Use on legacy screens, multi-author PRs, or design-system migrations.
---

# Atomic Design: Refactor & Boundary Audit

## Workflow
1. Scan for layer violations: atoms importing organisms, molecules triggering mutations, templates hardcoding copy/fixtures, or duplicate card/header markup.
2. Audit state placement: move URL-shareable filters up to route/search-param layer, keep form/drawer toggles local, and isolate server cache boundaries.
3. Propose an incremental extraction order (lowest risk first: extract tokens/atoms -> stabilize molecules -> assemble organisms/templates).
4. Verify no circular imports are introduced when moving files into shared UI directories.

## Rules
- Separate visual polish (`BLOCKER`/`ADVISORY` styling drift) from behavioral regressions.
- Never rewrite an entire screen in-place if a targeted extraction preserves working behavior.

## Output Template
- **Violations Found (Layer, File, Issue)**
- **Extraction Order**
- **Verification Checklist**
