---
name: kotlin-imports-modules-hygiene
description: Enforce clean import hygiene, package/module boundaries, dependency direction, and dead-code removal in Android Kotlin projects. Use when organizing packages, splitting Gradle modules, or reviewing diffs.
---

# Kotlin: Imports, Modules & Hygiene

## Workflow
1. Keep dependency direction strictly acyclic: `app` -> `feature/*` -> `domain` / `data` -> `core/*` (pure Kotlin modules must not import `android.*` or Compose).
2. Remove wildcard imports (`import foo.*`) when they hurt readability or conflict, and strip all unused imports.
3. Avoid leaking third-party SDK types (Firebase, Retrofit, Room entities) across module boundaries; expose clean domain interfaces/models.
4. Remove unused functions, dead resources, stale `Log.d` calls, and commented-out code before finishing.

## Rules
- Flag circular module or package dependencies immediately.
- Keep platform-agnostic business logic free of `android.content.Context` so it stays fast to unit test (and KMP-ready).

## Output Template
- **Module & Boundary Findings**
- **Import Cleanup**
- **Dead Code / Unused Resources Removed**
