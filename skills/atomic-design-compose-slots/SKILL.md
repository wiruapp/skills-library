---
name: atomic-design-compose-slots
description: Design clean Jetpack Compose APIs using slot lambdas, sealed variant params, and state hoisting instead of boolean flag bloat or deep callback drilling. Use when refactoring complex reusable composables.
---

# Atomic Design: Compose Slots & APIs

## Workflow
1. Replace boolean flag explosion (`isPrimary`, `isDanger`, `isCompact`, `hasLeadingIcon`) with explicit `enum`/`sealed` variant parameters or dedicated component variants.
2. Use Compose slot APIs (`header: (@Composable () -> Unit)? = null`, `actions`, `content`, `emptyState`) for organisms and templates.
3. Hoist state only as high as needed: keep purely visual state internal, hoist domain/shared state to the screen/ViewModel.
4. Follow clear parameter ordering: required params -> `modifier: Modifier = Modifier` -> optional params with sensible defaults -> trailing `@Composable` content slot.

## Rules
- Keep lambdas stable and focused; avoid passing massive config objects when a slot lambda is cleaner.
- Never leak internal mutable state (`MutableState<T>`) out of component APIs.

## Output Template
- **API Refactor Summary**
- **Slot / Variant Contract**
- **Usage Example**
