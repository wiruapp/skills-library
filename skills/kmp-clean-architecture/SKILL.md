---
name: KMP Clean Architecture
description: Guidelines for Kotlin Multiplatform shared modules, ViewModels, and repository patterns.
tags:
  - kotlin
  - kmp
  - android
  - ios
---

# KMP Clean Architecture

Use this skill when working on Kotlin Multiplatform (KMP) projects.

## Guidelines
- Keep domain models, use cases, and repository interfaces in `commonMain` without platform-specific imports.
- Use `expect`/`actual` only for thin platform abstractions (storage, crypto, logging, permissions).
- Expose immutable `StateFlow<UiState>` from shared ViewModels and collect safely on Android and SwiftUI.
- Prefer structured concurrency with `CoroutineScope` injected or managed via lifecycle-aware holders.
