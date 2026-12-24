# VIGNO Frontend Documentation

## Authority

Frontend visual implementation must follow the canonical Figma file and `docs/engineering/FRONTEND_FIGMA_CONTRACT.md`.

The frontend must use the approved stack:
- Astro + React + TypeScript.
- Astro SSR on Cloudflare Workers through `@astrojs/cloudflare`.
- React for interactive reader, account, and admin surfaces.

Do not introduce Next.js, a second frontend framework, or a parallel design system without approval.

## Required reading

1. Root `AGENTS.md`.
2. `docs/engineering/FRONTEND_FIGMA_CONTRACT.md`.
3. `docs/engineering/FIGMA_MAPPING.md`.
4. `docs/engineering/DESIGN_SYSTEM.md`.
5. `docs/engineering/FRONTEND_BACKEND_SYNC.md`.
6. `docs/backend/DESIGN_HANDOFF.md`.
7. `docs/backend/API_CONTRACTS.md`.
8. Relevant product, auth, reader, and admin specifications.

## Implementation rules

- Match exact Figma frames, components, assets, variables, and states.
- Use Astro SSR for public catalog pages requiring crawlable metadata.
- Use React islands for interactive surfaces where appropriate.
- Keep API calls typed and contract-driven.
- Separate UI state from authorization; server authorization is mandatory.
- Implement real behavior, not decorative buttons or fake success states.
- Cover responsive, RTL/LTR, accessibility, reduced motion, and error/loading states.
- Update Figma mapping and task handoff with every completed screen.
