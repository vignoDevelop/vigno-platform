# VIGNO — Specification Index

**Document set:** VIGNO V1 implementation specification  
**Revision:** 2026-12-24  
**Status:** Approved implementation baseline  
**Source of truth:** This package plus product-owner decisions in `DECISIONS.md`.

## 1. Purpose

This document set defines VIGNO's V1 product behavior, architecture, domain model, database, API, authentication, publishing, media pipeline, admin operations, security, deployment, and acceptance criteria.

VIGNO is a multi-category digital visual-story platform for comics, manga, manhwa, manhua, webtoons, and graphic novels. A content category does not dictate reader layout. Both page-based and vertical-scroll reading are supported.

## 2. Approved V1 technology

- Frontend: Astro + React + TypeScript.
- Web deployment: Cloudflare Workers with `@astrojs/cloudflare`.
- API: Hono + TypeScript on Cloudflare Workers.
- Database: managed PostgreSQL (Neon preferred), connected through Cloudflare Hyperdrive.
- ORM/migrations: Drizzle ORM with explicit SQL migrations.
- Media: Cloudflare R2.
- Async processing: Cloudflare Queues and Cloudflare Containers.
- Authentication: Better Auth, after a compatibility proof-of-concept.
- Email: provider-independent transactional email module; production provider activation only after account and deliverability verification.
- Validation: Zod.
- Tests: Vitest, API integration tests, and Playwright.
- Workspace: pnpm workspaces.

See `ARCHITECTURE.md` and `DECISIONS.md`.

## 3. V1 product scope

### Included
- Public catalog browsing and discovery.
- Multi-language series metadata and language-specific chapter editions.
- Guest reading of published public content.
- Registration, email verification, login/logout, and password reset.
- Profile, settings, personal library, and reading progress.
- Page-based and vertical-scroll reader.
- Admin-only catalog creation, editing, upload, review, and publishing.
- Single image, bulk image, and PDF-source upload.
- PDF-to-page-image processing.
- Admin roles/permissions and audit logging.
- Basic operational status based on real integrations and telemetry.

### Excluded
- Premium memberships, payments, paid chapters, checkout, orders, refunds, wallet, ledger, or creator payouts.
- Comments, ratings, reviews, social feed, and direct messages.
- Public creator self-publishing.
- Advanced personalized recommendation models.
- Fake or simulated integrations and metrics.

Future commerce must be isolated behind a future entitlement boundary and must not be partially implemented in V1.

## 4. Document map

| File | Authority / purpose |
|---|---|
| `DECISIONS.md` | Approved product and technology decisions |
| `ARCHITECTURE.md` | Cloudflare-first deployment and module boundaries |
| `PRODUCT_REQUIREMENTS.md` | User-facing product scope and acceptance behavior |
| `DOMAIN_MODEL.md` | Entities, relationships, and lifecycle concepts |
| `DATABASE_SCHEMA.md` | PostgreSQL tables, constraints, indexes, migrations |
| `API_CONTRACTS.md` | Versioned REST API and request/response behavior |
| `AUTHENTICATION_AUTHORIZATION.md` | Registration, sessions, roles, permissions, admin security |
| `EMAIL_SYSTEM.md` | Provider-independent transactional email architecture |
| `CONTENT_CATALOG_PUBLISHING.md` | Catalog metadata, localization, rights, publishing |
| `READER_MEDIA_PIPELINE.md` | Reader, uploads, image derivatives, PDF processing |
| `SEARCH_DISCOVERY_LIBRARY.md` | Search, discovery, library, progress, SEO |
| `ADMIN_CONTROL_CENTER.md` | Admin IA, workflows, modules, and backend requirements |
| `ADMIN_MODERATION_AUDIT.md` | Admin safety, moderation, audit events |
| `SECURITY_PRIVACY.md` | Threat controls, privacy, retention, recovery |
| `OPERATIONS_DEPLOYMENT_TESTING.md` | Environments, deploy, jobs, observability, testing |
| `DESIGN_HANDOFF.md` | UI requirements and state coverage |
| `CLOUDFLARE_DEPLOYMENT.md` | Provider resources, bindings, deployment and operations |
| `IMPLEMENTATION_ROADMAP.md` | Ordered coding phases and dependencies |
| `V1_ACCEPTANCE_TESTS.md` | Release-blocking acceptance scenarios |
| `IMPLEMENTATION_GUARDRAILS.md` | Cross-document implementation clarifications and proof gates |
| `MANIFEST.md` | Package contents and reading order |

## 5. Reading order

1. `SPECIFICATION_INDEX.md`
2. `DECISIONS.md`
3. `ARCHITECTURE.md`
4. `PRODUCT_REQUIREMENTS.md`
5. `DOMAIN_MODEL.md`
6. `DATABASE_SCHEMA.md`
7. `AUTHENTICATION_AUTHORIZATION.md`
8. `API_CONTRACTS.md`
9. `CONTENT_CATALOG_PUBLISHING.md`
10. `READER_MEDIA_PIPELINE.md`
11. `SEARCH_DISCOVERY_LIBRARY.md`
12. `ADMIN_CONTROL_CENTER.md` and `ADMIN_MODERATION_AUDIT.md`
13. `SECURITY_PRIVACY.md`
14. `EMAIL_SYSTEM.md`
15. `CLOUDFLARE_DEPLOYMENT.md`
16. `OPERATIONS_DEPLOYMENT_TESTING.md`
17. `V1_ACCEPTANCE_TESTS.md`
18. `IMPLEMENTATION_ROADMAP.md`
19. `DESIGN_HANDOFF.md`
20. `IMPLEMENTATION_GUARDRAILS.md`

## 6. Normative language

- **MUST:** release requirement.
- **SHOULD:** recommended unless a documented reason prevents it.
- **MAY:** optional.
- **DEFERRED:** not implemented in V1.
- **PLANNED:** future direction only; not an active capability.

## 7. Conflict resolution

1. Explicit product-owner decisions in `DECISIONS.md`.
2. Approved V1 scope in this index.
3. Domain, database, API, authentication, security, and acceptance contracts.
4. Architecture and deployment specifications for technology and topology.
5. Engineering workflow documents.
6. Existing code and contributor assumptions.

If a conflict remains, stop the affected work and record it in `docs/engineering/OPEN_DECISIONS.md`. Do not silently change a product rule, database contract, permission rule, or publication behavior.

## 8. Implementation rules

- Inspect the repository before changing code.
- Preserve existing working code unless a change is required.
- Do not invent API endpoints or database fields outside the specification.
- Do not add a second auth system or duplicate identity model.
- Implement real API-backed admin operations; do not make controls decorative.
- Hide or clearly mark unavailable admin modules.
- Do not expose sample metrics as live data.
- Add migrations and tests with every domain change.
- Never deploy to production, alter secrets, or delete production data without explicit approval.
- Follow root `AGENTS.md` and the engineering continuity/handoff rules.
