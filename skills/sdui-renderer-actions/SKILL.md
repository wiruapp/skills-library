---
name: sdui-renderer-actions
description: Implement resilient SDUI renderers, declarative action dispatchers, error boundaries per widget, and SSR/hydration safety in web or mobile clients. Use when building component mappers, navigation/mutation actions, or handling malformed payloads.
---

# SDUI: Renderer, Actions & Error Isolation

## Workflow
1. Map `node.type` through an explicit typed registry (`Record<NodeType, Component>`); isolate each rendered node inside a lightweight error boundary so one bad widget never takes down the entire page.
2. Validate payloads at the fetch/boundary layer before rendering; drop or degrade only the invalid node while recording structured telemetry (screen ID, node ID, type, schema version).
3. Handle interactions through a declarative **action schema** (`navigate`, `openModal`, `apiCall`, `trackEvent`, `refreshScreen`) mapped to an allowlisted client dispatcher—validate deep links and URLs against safe schemes/domains.
4. Keep rendering deterministic across SSR and client hydration (stable `key={node.id}`, consistent timezone/locale formatting, no random IDs during render).

## Rules
- Prevent infinite recursion on nested `children` trees by enforcing a max depth guard.
- Avoid blocking the entire screen on non-critical secondary sections; support skeletons or partial section streaming where practical.

## Output Template
- **Registry & Boundary Structure**
- **Action Dispatcher Contract**
- **Error Isolation & Telemetry**
- **Implementation Snippet**
