# VIGNO — Design System Record

This document records design tokens and component rules extracted from the canonical Figma file. It is not a place to invent a new visual identity.

## Source and status

- Figma source: https://www.figma.com/design/Dm4kq3npIqSZYIaKFFabH3/Untitled?node-id=1-2
- Canonical variables/styles: **Pending authenticated inspection**
- Do not treat the tables below as approved values until populated from Figma.

## Tokens

| Token category | Figma variable/style name | Exact value | Mode | Usage |
|---|---|---|---|---|
| Color | Pending | Pending | Pending | Pending |
| Typography | Pending | Pending | Pending | Pending |
| Spacing | Pending | Pending | Pending | Pending |
| Radius | Pending | Pending | Pending | Pending |
| Shadow/effect | Pending | Pending | Pending | Pending |
| Breakpoint/layout | Pending | Pending | Pending | Pending |
| Motion | Pending | Pending | Pending | Pending |

## Component inventory

| Component/set | Variants | Properties | Code mapping | Notes |
|---|---|---|---|---|
| Pending inspection | | | | |

## Typography

Record exact family, style/weight, size, line height, letter spacing, and text-case behavior. Record fallback behavior only after confirming the source font's availability and licensing.

## RTL and localization

Record:
- Which layouts are direction-aware.
- Which icons remain direction-neutral.
- Which text styles support multilingual content.
- How truncation, wrapping, and numerals behave.
- Which screens have explicit RTL and LTR variants.

## Interaction and motion

Record actual prototype behavior and timing/easing where available. The implementation must not introduce motion that conflicts with the source.

## Change control

When a Figma token or component changes:
1. Record the source change and affected screens.
2. Update this document and `FIGMA_MAPPING.md`.
3. Identify code components affected.
4. Implement and visually verify the change.
5. Include the mapping update in the same PR as the code change where practical.
