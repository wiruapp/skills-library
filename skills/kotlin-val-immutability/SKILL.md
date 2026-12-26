---
name: kotlin-val-immutability
description: Enforce val-first declarations, immutable data classes/collections, narrow scoping, const val, and safe BuildConfig usage in Android Kotlin. Use during feature coding, refactoring, or PR reviews.
---

# Kotlin: `val`, `const` & Immutability

## Workflow
1. Default to `val` for every property and local binding; use `var` only when strictly required inside a tight scope, never for public `ViewModel` state properties.
2. Use `const val` for compile-time primitive/String constants (`private const val` inside `companion object` or file-level constants).
3. Model state with `data class` + read-only collections (`List`, `Set`, `Map`) and update via `.copy(...)`; expose `StateFlow` (read-only) rather than `MutableStateFlow`.
4. Use Kotlin scope functions (`let`, `apply`, `run`, `also`) purposefully without deep nesting that harms readability.
5. Keep declarations close to first use and prefer early returns (`if (...) return`) over mutable flag variables.

## Rules
- Do not shadow outer variables (`id`, `state`, `error`, `it`) in nested lambdas—name lambda parameters explicitly when nested.
- Do not put `MutableList` / `MutableMap` inside `data class` UI state passed to Compose.
- Avoid `lateinit var` when nullable or lazy initialization (`by lazy`) is safer.

## Output Template
- **Binding & Immutability Changes**
- **Constants & State Exposure**
- **Refactored Snippet**
- **Shadowing & Leak Checks**
