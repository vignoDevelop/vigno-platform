# VIGNO — Frontend Design-to-Code Contract

## 1. Design authority

The approved Figma design is the visual source of truth for the frontend. Implementation must reproduce the design; it is not an invitation to reinterpret, simplify, or redesign it.

**Owner-provided Figma reference:**  
https://www.figma.com/design/Dm4kq3npIqSZYIaKFFabH3/Untitled?node-id=1-2

The file has also been referred to as **“VIGNO — Master Design System.”** Verify the actual file title, pages, and current canonical screens when access is available. The URL's `node-id=1-2` is a navigation reference, not proof that the entire design is contained in that node.

Do not edit the Figma file as part of frontend implementation unless the task explicitly authorizes Figma changes.

## 2. Mandatory inspection before coding

For each target screen:

1. Open the exact Figma file and inspect its page hierarchy.
2. Locate the approved page and target frame.
3. Inspect component instances, variants, properties, and nested structure.
4. Inspect variables/tokens, text styles, effect styles, and assets.
5. Inspect prototypes/interactions and all relevant states.
6. Record exact Figma page, frame name, and node ID in `FIGMA_MAPPING.md`.
7. Record the screen's target viewport and responsive behavior.
8. Identify missing, conflicting, or unfinished design states before implementation.

Never invent a frame name, token, color, typography value, icon, image, or interaction. If an exact reference is missing, mark the affected work blocked and request clarification.

## 3. Fidelity requirements

Match, rather than approximate:

- Frame dimensions and responsive constraints.
- Layout hierarchy, alignment, spacing, and grid.
- Typography: font family, weight, size, line-height, letter spacing, and wrapping.
- Color variables, gradients, opacity, and contrast.
- Borders, radii, shadows, dividers, and surface hierarchy.
- Icon source, size, stroke/fill, and alignment.
- Image asset, crop, aspect ratio, and focal point.
- Navigation, forms, buttons, cards, dialogs, tables, and empty states.
- RTL/LTR behavior and locale-dependent alignment.
- Desktop, tablet, and mobile behavior represented by the design.

Use Figma components and tokens rather than rebuilding duplicates. If the codebase requires a component abstraction that does not map one-to-one to Figma, record the mapping and preserve the rendered result.

## 4. Interaction and state fidelity

Every interactive element must have its real behavior and designed states. At minimum, inspect and implement applicable:

- Default, hover, pressed, focus-visible, disabled, loading, and error states.
- Form validation and submission feedback.
- Login and sign-up transitions.
- Navigation and active states.
- Modal/dialog open, close, and transition behavior.
- Reader controls, page/scroll behavior, and loading/error states.
- Admin upload, processing, retry, review, and permission-denied states.

Motion direction:
- Use subtle, purposeful micro-interactions.
- Provide visible hover/pressed/focus feedback.
- Keep login/sign-up transitions restrained.
- Comic cards may use slight magnification on hover, consistent with the prepared design.
- Page and modal transitions should be restrained.
- Prefer opacity and small transforms; avoid expensive blur/filter effects and excessive movement.
- Respect reduced-motion preferences.

Do not add motion merely because it is technically possible.

## 5. Screen-state matrix

For every implemented screen, map:

| State | Design reference | Implementation | Verified |
|---|---|---|---|
| Initial/loading | Exact frame/node or documented design gap | | |
| Populated/default | | | |
| Empty | | | |
| Validation error | | | |
| Server/network error | | | |
| Disabled/permission denied | | | |
| Success/confirmation | | | |
| Responsive variants | | | |

A state absent from Figma must be documented as a design gap; it must not be silently styled by guesswork.

## 6. Verification

- Capture browser screenshots at the same viewport dimensions as the Figma frames.
- Compare composition, geometry, spacing, typography, color, asset crop, and state.
- Fix visual differences before marking the screen complete.
- Record the screenshot location and comparison outcome in `FIGMA_MAPPING.md` or the task handoff.
- Test keyboard navigation, focus visibility, contrast, reduced motion, and responsive layout.
- Do not claim pixel-perfect fidelity without a real comparison.

## 7. Required persistent artifacts

- `FIGMA_MAPPING.md`: Figma page/frame/node → route/component/source file mapping.
- `DESIGN_SYSTEM.md`: extracted tokens, typography, spacing, radii, shadows, and component rules.
- Task handoff: exact screens implemented, states verified, and remaining design gaps.
