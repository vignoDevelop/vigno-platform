# VIGNO — V1 Implementation Roadmap

**Goal:** Deliver a working free comic platform with functional admin publishing, not a static prototype.

## Phase 0 — Repository and platform verification

1. Inspect repository structure, package manager, current UI, environment, and existing code.
2. Preserve working code and create a feature branch.
3. Confirm Node.js version compatible with current Astro/Cloudflare adapter.
4. Provision staging PostgreSQL, Hyperdrive, R2, Queues, and a test email sender.
5. Run a small Better Auth compatibility spike on Workers + PostgreSQL.
6. Run a small PDF processing spike through Queue -> Container -> R2.
7. Record exact provider limits, secrets, and setup steps in deployment docs.

**Exit gate:** A test Worker can query PostgreSQL through Hyperdrive, upload a private test object to R2, consume a queue job, process a small PDF in a Container, and send a verification email.

## Phase 1 — Monorepo foundation

Suggested structure:

```text
apps/
  web/                 # Astro + React + TypeScript
  api/                 # Hono Worker
  media-worker/        # Queue orchestration / Container integration
packages/
  contracts/           # Zod schemas and shared API types
  domain/              # Domain rules and use cases
  db/                  # Drizzle schema and migrations
  auth/                # Better Auth configuration and permission adapters
  config/              # Environment validation
  ui/                  # Shared React UI components
```

1. Configure pnpm workspaces and TypeScript strict mode.
2. Configure lint, format, tests, and CI.
3. Add environment schema validation and `.env.example`.
4. Add request IDs, structured logs, and common error envelope.
5. Add health endpoints and OpenAPI generation.

**Exit gate:** Local development, CI, staging deployment, and health checks work.

## Phase 2 — Database and identity

1. Implement schema and migrations for users, sessions/auth integration, roles, permissions, role assignments.
2. Implement catalog core: series, translations, volumes, chapters, chapter editions, pages.
3. Implement taxonomy, credits, publishers, rights metadata.
4. Implement library, reading progress, audit logs, media assets, upload batches, and processing jobs.
5. Add foreign keys, unique constraints, indexes, and migration tests.
6. Implement registration, verification-token lifecycle, login/logout, password reset, and session revocation.
7. Implement the provider-independent email application service, templates, outbox persistence, and development mail sink. Defer the real vendor adapter and production delivery activation to a later integration task.
8. Implement granular permission middleware and seed a least-privilege initial admin account through a secure one-time bootstrap process.

**Exit gate:** A user can register and verify email; unauthorized users cannot access admin endpoints; a seeded admin can authenticate and permissions are enforced server-side.

## Phase 3 — Catalog and public web

1. Implement public series and chapter APIs.
2. Implement localized metadata and edition selection.
3. Implement Astro SSR catalog routes with canonical metadata.
4. Implement search, filters, recently updated, recently added, and completed collections.
5. Implement public series detail page.
6. Verify unpublished content is absent from public APIs, SSR, sitemap, and search.

**Exit gate:** Guest can discover and open published content; private/draft content remains inaccessible.

## Phase 4 — Media upload and processing

1. Implement upload sessions and direct browser-to-R2 upload.
2. Implement single image upload.
3. Implement multi-image upload with stable client order and preview/reorder.
4. Implement source PDF upload.
5. Implement queue jobs and isolated container processing.
6. Generate reader derivatives and thumbnails.
7. Implement partial failure reporting, safe retries, source replacement, and page replacement.
8. Implement admin preview and page ordering.
9. Test corrupt, oversized, encrypted, and high-page-count PDFs against configured limits.

**Exit gate:** Admin can upload JPG/PNG/WebP and PDF sources, review generated pages, retry failures, and attach ready pages to a chapter edition.

## Phase 5 — Reader, library, and account

1. Implement page-based reader.
2. Implement vertical-scroll reader with lazy loading.
3. Implement RTL/LTR/auto direction and keyboard/touch controls.
4. Implement progress persistence and resume.
5. Implement personal library and reading statuses.
6. Implement profile/settings and account deletion workflow.
7. Verify private user data is not edge-cached.

**Exit gate:** Guest reads published chapters; registered user can save library/progress and resume reading.

## Phase 6 — Admin control center

Implement in this order:
1. Admin login route and protected shell.
2. Overview with truthful health and job states.
3. Series/catalog management.
4. Chapters, editions, localization, taxonomy, credits, and rights metadata.
5. Media library, upload batches, PDF jobs, page preview/order.
6. Publishing review and publish/unpublish.
7. User directory and permitted account actions.
8. Roles/permissions UI.
9. Audit log.
10. Basic settings only for real V1 configuration.

Every visible action must call an authorized API and display success/failure. Hide deferred modules. Do not use fabricated dashboard metrics.

**Exit gate:** An authorized admin can complete the content lifecycle from series creation to published chapter; an unauthorized account cannot.

## Phase 7 — Hardening and release

1. Unit, integration, API, and Playwright end-to-end tests.
2. Load tests for catalog, reader, upload bursts, and PDF jobs.
3. Security tests for IDOR, role escalation, CSRF, XSS, rate limits, and private media.
4. Backup restore and migration rollback drill.
5. Verify email delivery and failure handling.
6. Accessibility and responsive/RTL checks.
7. Verify staging-to-production deployment procedure and observability.

**Exit gate:** All `V1_ACCEPTANCE_TESTS.md` release-blocking tests pass.

## Implementation rules

- Work in small, reviewable increments.
- Do not implement all admin navigation before the APIs exist.
- Do not create mock endpoints that silently return fake success.
- Keep media processing asynchronous.
- Add tests with each feature.
- Update the relevant specification when an approved implementation detail changes.
- Do not deploy production or alter production data without explicit approval.


## Deferred email provider activation

The V1 codebase should contain the email abstraction, outbox, token lifecycle, templates, and development sink. Connecting Brevo, Resend, Cloudflare Email Service, or another provider is a separate later task. Do not enable production verification/reset flows until an actual provider has been configured and tested.
