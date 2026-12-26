---
name: atomic-design-compose-audit
description: Audit existing Jetpack Compose screens for Atomic Design violations, misplaced state, hardcoded colors/strings, and duplicated layouts during refactors. Use on legacy screens or large UI PRs.
---

# Atomic Design: Compose Refactor Audit

## Workflow
1. Scan for layer violations: atoms referencing domain models, molecules launching coroutines to fetch data, templates hardcoding copy, or duplicated card/header layouts.
2. Audit state placement: hoist screen/filter state out of nested rows; keep expand/collapse toggles local where safe.
3. Propose an incremental extraction order (lowest risk first: tokens/atoms -> molecules -> organisms/templates).
4. Ensure `@Preview` coverage exists for extracted layers in both light and dark modes.

## Rules
- Separate visual drift (`ADVISORY`) from behavioral/state bugs (`BLOCKER`).
- Never rewrite an entire screen in-place if targeted extraction preserves working behavior.

## Output Template
- **Violations Found (Layer, File, Issue)**
- **Extraction Order**
- **Verification Checklist**
