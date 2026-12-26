---
name: kotlin-error-handling
description: Standardize error classification, sealed result types, CoroutineExceptionHandler, CancellationException propagation, and safe logging in Android Kotlin. Use when catching exceptions, wrapping API/DB calls, or building fallback states.
---

# Kotlin: Error Handling & Recovery

## Workflow
1. Classify errors explicitly with a sealed interface/class: `Network`, `Unauthorized`, `Validation`, `NotFound`, `RateLimited`, `Server`, `Unknown`.
2. Return typed results (`Result<T>` or custom `AppResult<T, E>`) from repositories/use cases instead of throwing raw exceptions into Compose UI.
3. Always rethrow `CancellationException` inside generic `catch (e: Exception)` blocks so structured concurrency works properly.
4. Bound retries to idempotent transient failures (`GET`, safe sync) using exponential backoff + jitter and timeouts (`withTimeout`).
5. Log structured diagnostics (screen, action, error code) while showing sanitized, actionable messages in UI.

## Rules
- Never write empty `catch (_: Exception) {}` blocks unless explicitly justified with a comment.
- Never show raw stack traces, HTTP bodies, SQL errors, or internal URLs to end users.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Error Taxonomy & Sealed Model**
- **Mapping & Cancellation Pattern**
- **Retry & UI Fallback Behavior**
- **Sanitization Checklist**
