---
name: android-ui-forms-state
description: Build responsive Jetpack Compose UI, multi-field forms, input validation, loading skeletons, and navigation state in Android Kotlin. Use when creating lists, dialogs, bottom sheets, filters, or input flows.
---

# Android Kotlin: UI, Forms & State

## Workflow
1. Handle all 4 UI states explicitly: **loading**, **empty**, **error (with retry)**, and **populated**.
2. Manage forms with clear field-level error messages, proper `KeyboardOptions` (`ImeAction.Next`/`Done`), and disabled/loading submit buttons to prevent double-taps.
3. Keep transient UI state (dialog visibility, expanded row) local with `remember`/`rememberSaveable`, and business/filter state in `ViewModel`/`SavedStateHandle`.
4. Use type-safe Compose Navigation routes and explicit deep-link argument parsing.
5. Support edge-to-edge insets (`WindowInsets`, `imePadding()`) and back-press handling (`BackHandler`).

## Rules
- Never hardcode user-facing strings in composables; use `stringResource(R.string.*)` for localization readiness.
- Avoid blocking UI taps with synchronous validation or disk reads on the main thread.

## Output Template
- **State Placement & Navigation**
- **UI States & Insets Covered**
- **Composable Implementation**
- **Accessibility & IME Check**
