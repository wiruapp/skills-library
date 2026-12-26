---
name: planning-architecture-adr
description: Design Android module boundaries, data models, repository contracts, and ADR trade-offs before implementation. Use when choosing Compose/MVI/MVVM, Room/DataStore sync, offline-first caching, or KMP shared modules.
---

# Planning: Architecture & ADR (Android Kotlin)

## Workflow
1. Inspect existing Gradle conventions, module boundaries (`app`, `core`, `feature`, `shared` KMP), and dependencies first.
2. Map data flow end-to-end: UI event -> ViewModel/StateHolder -> UseCase/Repository -> Remote/Local source -> UI state.
3. Propose at most 2-3 viable options; compare binary size, runtime overhead, testability, and maintainability.
4. Select one recommendation and record an ADR-style rationale plus migration/rollback strategy.
5. Define contracts (entities, DTOs, navigation routes, deep links, BuildConfig/flags) before task breakdown.

## Rules
- Never recommend storing secrets in `BuildConfig` or committed `local.properties` / `gradle.properties`.
- Explicitly address backward compatibility, Room schema migrations, and Android App Links when changing routes or DB schemas.
- Keep diagrams concise (text/Mermaid only when clarity improves).

## Output Template
- **Context & Module Boundaries**
- **Data Flow & Contracts**
- **Options & Trade-offs**
- **Decision (ADR)**
- **Migration & Rollback Plan**
