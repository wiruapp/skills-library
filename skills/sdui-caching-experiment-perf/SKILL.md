---
name: sdui-caching-experiment-perf
description: Optimize SDUI payload size, caching/revalidation, feature flags, A/B targeting, and analytics attribution. Use when tuning page load latency, rolling out server-driven layouts, or debugging stale UI responses.
---

# SDUI: Caching, Rollouts & Performance

## Workflow
1. Separate cacheable layout structure (public/segment-level TTL or ETag) from volatile user-specific data (entitlements, balances, live status) so responses stay fast and safe to cache.
2. Attach explicit cache headers/keys including `locale`, `platform`, `appVersion`, and experiment/variant ID to prevent cross-user or cross-version cache poisoning.
3. Keep payloads lean: paginate long lists/carousels, avoid shipping unused defaults/empty fields, and respect image/media aspect ratios to prevent layout shift (CLS).
4. Embed structured analytics metadata (`screen`, `section`, `position`, `experimentId`, `variant`) directly in the payload so impression/click tracking stays consistent across releases.

## Rules
- Never cache personalized/auth-scoped SDUI payloads in shared CDN/public caches.
- Always define a kill-switch or last-known-good fallback layout when remote config or SDUI endpoints degrade.

## Output Template
- **Cache Key & TTL Strategy**
- **Payload Size & CLS Checks**
- **Experiment / Kill-Switch Plan**
- **Analytics Attribution Schema**
