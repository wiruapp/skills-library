---
name: nextjs-error-handling
description: Standardize error classification, typed result objects, React Error Boundaries, Server Action errors, and safe logging in Next.js/TypeScript. Use when catching exceptions, handling API/network failures, or writing user-facing fallback states.
---

# Next.js: Error Handling & Recovery

## Workflow
1. Classify errors explicitly: validation/input errors, auth/permission errors, not-found, conflict/rate-limit, transient network/5xx, and programmer bugs.
2. At service/action boundaries, prefer typed result shapes (`{ ok: true, data } | { ok: false, code, message, fieldErrors? }`) over throwing raw errors across RSC/Client boundaries.
3. Wrap route segments with `error.tsx` (resettable) and `global-error.tsx`, and use `notFound()` for missing domain entities.
4. Log structured context server-side (request/correlation ID, route, error code, stack) while returning sanitized messages to clients.
5. Guard retries: retry only idempotent transient failures (`GET`, safe reads, idempotency-keyed writes) with bounded backoff and timeout (`AbortSignal.timeout`).

## Rules
- Never swallow errors with empty `catch {}` blocks unless explicitly justified with a comment explaining why ignoring is safe.
- Never leak raw SQL strings, stack traces, internal URLs, tokens, or PII in UI messages or JSON responses.
- Narrow unknown caught values (`err instanceof Error`, custom error classes, or `status` guards) before accessing properties.
- Match the user's language in the final response unless asked otherwise.

## Output Template
- **Error Taxonomy & Boundary**
- **Result / Mapping Pattern**
- **Fallback & Retry Behavior**
- **Sanitization Checklist**
