---
name: kotlin-types-null-safety
description: Eliminate !! force-unwraps, handle nullability explicitly, model states with sealed interfaces, and use value classes and strict DTO parsing in Android Kotlin. Use when typing API payloads, navigation args, or generics.
---

# Kotlin: Types, Null Safety & Boundary Parsing

## Workflow
1. Parse untrusted JSON/Intent/Bundle/deep-link inputs strictly at the boundary with explicit defaults or typed failure states (`kotlinx.serialization` / Moshi).
2. Model mutually exclusive states with `sealed interface` / `sealed class` instead of multiple nullable fields + boolean flags.
3. Wrap raw IDs/primitives with `@JvmInline value class` when it prevents mix-ups (e.g., `UserId`, `FamilyId`).
4. Prefer safe calls (`?.`), Elvis operator (`?:`), `requireNotNull`/`checkNotNull` (with descriptive messages), and smart casts over `!!`.

## Rules
- Never use `!!` in production code unless guarded by an invariant that cannot fail, and document why.
- Avoid raw `Map<String, Any>` or unchecked `as` casts; use safe casts (`as?`) + typed error handling.
- Keep exhaustive `when` expressions (no catch-all `else` on closed sealed hierarchies).

## Output Template
- **Boundary Models & Sealed Types**
- **Null-Safety / Unwrap Fixes**
- **Value Class & Cast Cleanup**
