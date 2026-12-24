# VIGNO — Repository Map

This is the intended responsibility map. Update it when implementation directories are created; do not claim a directory contains code before it exists.

| Path | Responsibility |
|---|---|
| `/AGENTS.md` | Repository-wide contributor contract |
| `/README.md` | Project entry point and documentation links |
| `/docs/backend/` | Approved V1 product/backend/domain/database/API/security/operations specifications |
| `/docs/frontend/` | Frontend-specific design and implementation documentation |
| `/docs/engineering/` | Agent-neutral workflow, Figma mapping, synchronization, infrastructure, quality, and continuity |
| `/docs/engineering/handoffs/` | Per-task resumable state |
| `/apps/web/` | Intended Astro web application; create only when repository implementation is ready |
| `/apps/api/` | Intended Hono API Worker; create only when repository implementation is ready |
| `/packages/` | Shared contracts, domain types, configuration, and utilities in the pnpm workspace |
| `/packages/database/` | Intended Drizzle schema and migrations, subject to actual workspace design |
| `/infra/cloudflare/` | Optional deployment/configuration documentation or IaC; do not duplicate Wrangler configuration |
| `/.github/workflows/` | CI and controlled deployment workflows |
| `/tests/` | Cross-package/e2e tests where the workspace convention requires it |

## Rules

- This map does not authorize creating placeholder application directories.
- Inspect existing code and workspace configuration before choosing final paths.
- Keep one source of truth for schema, API contracts, design tokens, and deployment bindings.
- Update this map when actual code layout differs from the intended layout.
