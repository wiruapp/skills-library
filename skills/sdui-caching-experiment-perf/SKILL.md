---
name: sdui-caching-experiment-perf
description: Optimize Android SDUI payload size, local caching (Room/DataStore/ETag), A/B targeting, and analytics attribution. Use when tuning screen load latency, offline fallback, or remote layout rollouts.
---

# SDUI: Caching, Rollouts & Performance (Android)

## Workflow
1. Separate cacheable layout structure (ETag / TTL keyed by `locale`, `platform`, `appVersion`, `experimentVariant`) from volatile user-specific data (entitlements, balances, live state).
2. Store a last-known-good SDUI snapshot locally (Room/DataStore) for instant cold-start rendering and offline fallback, refreshing silently in the background.
3. Keep payloads lean: paginate long carousels/lists, omit default/null properties, and include image `aspectRatio` so Coil/Glide placeholders avoid layout jumps.
4. Embed structured analytics metadata (`screen`, `section`, `position`, `experimentId`, `variant`) directly in the payload for consistent impression/click tracking.

## Rules
- Never share personalized/auth-scoped SDUI caches across logged-out/different user accounts (clear or namespace cache on sign-out).
- Always provide a kill-switch or bundled default fallback screen when the SDUI endpoint fails.

## Output Template
- **Cache Key & Offline Snapshot Strategy**
- **Payload Size & Image Aspect Checks**
- **Experiment / Kill-Switch Plan**
- **Analytics Attribution Schema**
