---
name: sdui-compose-renderer-actions
description: Implement resilient Jetpack Compose SDUI renderers, declarative action dispatchers, widget error isolation, and stable LazyColumn keys. Use when building component mappers or deep-link/action handlers.
---

# SDUI: Compose Renderer, Actions & Resilience

## Workflow
1. Map parsed `SduiNode` types through a central Compose registry (`@Composable fun RenderNode(node, onAction)`), using stable `key = { it.id }` and `contentType = { it.type }` in `LazyColumn`.
2. Validate payloads at the repository/parser layer; skip or degrade only the invalid widget while recording structured telemetry (screen ID, node ID, type, schema version).
3. Route interactions through an allowlisted declarative action dispatcher (`Navigate`, `OpenBottomSheet`, `ApiCall`, `TrackEvent`, `Refresh`)—validate deep links and external URLs before launching `Intent.ACTION_VIEW`.
4. Guard nested `children` recursion with a max depth limit to prevent stack/layout blowups.

## Rules
- Never launch arbitrary external Intents or untrusted URI schemes (`javascript:`, unvalidated `content://`) straight from backend JSON.
- Avoid allocating new mappers/registry lambdas inside every `LazyColumn` item recomposition.

## Output Template
- **Registry & LazyList Structure**
- **Action Dispatcher Contract**
- **Error Isolation & Telemetry**
- **Implementation Snippet**
