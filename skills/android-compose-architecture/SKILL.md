---
name: android-compose-architecture
description: Implement Jetpack Compose screens, Unidirectional Data Flow (UDF), ViewModels, StateFlow, and lifecycle-aware collection in Kotlin. Use when building features, managing screen state, or fixing recomposition bugs.
---

# Android Kotlin: Compose & UDF Architecture

## Workflow
1. Model each screen with an immutable `UiState` data class/sealed interface, one-off `UiEffect`/events, and user `UiAction` intents.
2. Expose state from `ViewModel` via `StateFlow` (`stateIn` with `SharingStarted.WhileSubscribed(5_000)`) and collect in Compose with `collectAsStateWithLifecycle()`.
3. Keep composables stateless where practical (state hoisting): screen route composable connects `ViewModel` and passes immutable state + lambda callbacks to content composables.
4. Preserve critical input/navigation state across process death and rotation using `SavedStateHandle` or `rememberSaveable`.
5. Keep heavy I/O, DB, and mapping off the main thread (`Dispatchers.IO` / `Dispatchers.Default`).

## Rules
- Never pass `ViewModel`, `Context`, or `NavController` deep into reusable UI composables.
- Never trigger repository calls directly from composable bodies without `LaunchedEffect` / event callbacks.
- Avoid unnecessary recompositions: pass stable/immutable types and use `key` in `LazyColumn`/`LazyRow`.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **State & UDF Contract**
- **ViewModel & Screen Split**
- **Implementation Notes / Code**
- **Lifecycle & Recomposition Checks**
