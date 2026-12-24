# VIGNO

**Visual Stories. Endless Worlds.**

VIGNO is a digital platform for discovering and reading comics, manga, manhwa, manhua, webtoons, graphic novels, and independent visual stories.

## Project status

The repository currently contains the VIGNO V1 product and technical specification set. Application implementation status must be determined from source code, tests, and deployment evidence—not inferred from the existence of documentation.

## Approved V1 technology baseline

- Astro + React + TypeScript
- Cloudflare Workers (`@astrojs/cloudflare`)
- Hono + TypeScript API
- Managed PostgreSQL (Neon preferred)
- Cloudflare Hyperdrive
- Drizzle ORM + SQL migrations
- Cloudflare R2
- Cloudflare Queues
- Cloudflare Containers for heavy media processing
- Better Auth, subject to the documented compatibility proof-of-concept
- Zod, Vitest, API integration tests, Playwright
- pnpm workspaces

## Start here

All contributors and development tools MUST read [`AGENTS.md`](AGENTS.md) before changing the repository.

### Engineering workflow

- [Engineering documentation index](docs/engineering/README.md)
- [Agent operating model](docs/engineering/AGENT_OPERATING_MODEL.md)
- [Git workflow and branch status](docs/engineering/GIT_WORKFLOW.md)
- [Task handoff template](docs/engineering/handoffs/TEMPLATE.md)
- [Session continuity rules](docs/engineering/SESSION_CONTINUITY.md)
- [Current session log](docs/engineering/SESSION_LOG.md)
- [Quality gates](docs/engineering/QUALITY_GATES.md)

### Frontend

- [Figma implementation contract](docs/engineering/FRONTEND_FIGMA_CONTRACT.md)
- [Figma-to-code mapping](docs/engineering/FIGMA_MAPPING.md)
- [Design system record](docs/engineering/DESIGN_SYSTEM.md)
- [Frontend/backend synchronization](docs/engineering/FRONTEND_BACKEND_SYNC.md)
- [Frontend documentation](docs/frontend/README.md)

### Backend

Start with [`docs/backend/SPECIFICATION_INDEX.md`](docs/backend/SPECIFICATION_INDEX.md), then follow its reading order. The backend guardrails add implementation clarifications without replacing the approved product specification.

- [Backend implementation guardrails](docs/backend/IMPLEMENTATION_GUARDRAILS.md)
- [Backend architecture](docs/backend/ARCHITECTURE.md)
- [Database schema](docs/backend/DATABASE_SCHEMA.md)
- [API contracts](docs/backend/API_CONTRACTS.md)
- [Cloudflare deployment](docs/backend/CLOUDFLARE_DEPLOYMENT.md)

### Infrastructure

- [Cloudflare environments and synchronization](docs/engineering/CLOUDFLARE_ENVIRONMENTS.md)

## Git workflow

- `main`: stable, reviewed source of truth.
- `develop`: intended integration branch; currently divergent from `main` and must be reconciled before normal use.
- Task branches: `feature/<TASK-ID>-<slug>`, `fix/<TASK-ID>-<slug>`, `docs/<TASK-ID>-<slug>`, or `chore/<TASK-ID>-<slug>`.

Never merge into `main`, deploy production, alter production data, or change secrets without explicit owner approval.

## Product boundaries

V1 includes public discovery and reading, account features, library/progress, admin-managed catalog publishing, image/PDF ingestion, media processing, and permission/audit foundations.

V1 excludes payments, subscriptions, wallets, creator payouts, comments, ratings/reviews, public creator self-publishing, and simulated integrations.

## Copyright

VIGNO must publish only original, authorized, or properly licensed content. Recording rights metadata is not the same as legal verification.
