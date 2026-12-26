---
name: atomic-design-props-slots
description: Design clean component APIs, compound/slot compositions, discriminated variant props, and controlled/uncontrolled patterns across Atomic Design layers. Use when APIs get bloated with boolean flags or deep prop drilling.
---

# Atomic Design: Props, Slots & APIs

## Workflow
1. Replace boolean flag explosion (`isPrimary`, `isGhost`, `hasIcon`, `isCompact`) with explicit variant/size unions or typed `cva`/style maps.
2. Use explicit slots (`header`, `actions`, `footer`, `emptyState`, `children`) for organisms and templates so consumers can customize layout without overriding internals.
3. Prefer composition (passing composed molecules into an organism) over passing 6+ levels of callback/config props.
4. Support controlled + uncontrolled state cleanly only when needed; document default values and event naming (`onChange`, `onSelect`, `onSubmit`).

## Rules
- Keep component props JSON-serializable when crossing RSC -> Client boundaries.
- Reject pass-through `...rest` spreading onto DOM nodes unless target element/attributes are intentionally typed (`ComponentPropsWithoutRef`).

## Output Template
- **API Refactor Summary**
- **Slot / Variant Contract**
- **Usage Example**
