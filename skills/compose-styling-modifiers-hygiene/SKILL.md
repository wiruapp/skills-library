---
name: compose-styling-modifiers-hygiene
description: Enforce Jetpack Compose Modifier ordering, parameter conventions, default values, and clean reusable styling wrappers. Use when authoring custom composables or reviewing Compose UI PRs.
---

# Compose Styling: Modifier Hygiene

## Workflow
1. Accept `modifier: Modifier = Modifier` as the **first optional parameter** on every reusable composable and apply it **only once** to the root layout element.
2. Order chained modifiers intentionally: sizing/layout (`fillMaxWidth`, `weight`) -> outer spacing (`padding`) -> clipping/shape (`clip`) -> surface (`background`, `border`) -> interaction (`clickable`, `semantics`) -> inner spacing (`padding`).
3. Extract repeated modifier combinations into small, semantic style wrappers or reusable components rather than duplicating long chains.
4. Keep `clickable` after `clip` so ripple feedback stays neatly bounded inside rounded corners.

## Rules
- Never reuse the passed-in `modifier` parameter on multiple child nodes inside the same composable.
- Place `testTag` / `semantics` deliberately without polluting production layout logic.

## Output Template
- **Modifier Order Fixes**
- **Root Modifier & Parameter Cleanup**
- **Refactored Composable**
