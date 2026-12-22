# VIGNO — Specification Index

**Document set:** VIGNO platform specification  
**Status:** Architecture baseline for review; implementation must not begin until open decisions are approved.  
**Audience:** Product owner, backend engineers, frontend engineers, UI/UX designers, QA, and AI development agents.

## 1. Purpose

This documentation defines the product scope, domain model, backend responsibilities, data structures, workflows, security requirements, media pipeline, API conventions, and design handoff requirements for VIGNO.

VIGNO is a digital visual-story platform intended to support Western comics, manga, manhwa, webtoons, and independent visual works. It must support both page-based and vertical-scroll reading experiences and must not assume that every work has the same publication structure.

These documents are the source of truth for the specification. If an implementation prompt, generated code, or agent suggestion conflicts with these documents, stop and request clarification rather than silently changing the requirements.

## 2. Confirmed product decisions

| Area | Confirmed decision |
|---|---|
| Work languages | Multi-language |
| Account model | One account per person; roles and permissions are attached to that account |
| Comments | No comments in V1 |
| Upload workflow | Both individual and bulk upload |
| Rights information | Metadata registration; metadata is not proof of legal authorization |
| User ratings | Later phase, not V1 |
| Publishing authority | Admin-managed publishing in V1 |
| Revenue | Free V1; commerce is a future capability |
| Reader modes | Page-based and vertical-scroll support |
| Category rollout | Architecture supports all target categories; rollout may be phased |

## 3. V1 scope

V1 includes:
- Public discovery and catalog browsing.
- Multi-language series and chapter metadata.
- One account model with role-based access.
- User profile and account settings.
- Personal library and reading progress.
- Page-based and vertical-scroll reader modes.
- Image upload and PDF-to-page-image ingestion.
- Admin-only content creation, review, and publication.
- Individual and bulk page upload.
- Basic search and filters.
- Basic notifications where explicitly enabled.
- Admin moderation of catalog and user-submitted reports.
- Security, audit logs, backups, observability, and operational controls.

V1 excludes:
- User comments and discussion threads.
- User ratings and reviews.
- Creator self-publishing or public creator upload portals.
- Paid subscriptions, paid chapters, checkout, payment processing, refunds, wallet, ledger, or creator payouts.
- Social feed or direct messaging.
- Advanced recommendation models.

## 4. Document map

| File | Purpose |
|---|---|
| `PRODUCT_REQUIREMENTS.md` | Product scope, roles, functional requirements, and acceptance criteria |
| `ARCHITECTURE.md` | System architecture, boundaries, dependencies, and deployment shape |
| `DOMAIN_MODEL.md` | Domain concepts, entities, lifecycle, and relationships |
| `DATABASE_SCHEMA.md` | Proposed relational schema, constraints, indexes, and migration rules |
| `API_CONTRACTS.md` | API conventions, endpoints, payload expectations, and errors |
| `AUTHENTICATION_AUTHORIZATION.md` | Account lifecycle, sessions, roles, permissions, and security |
| `CONTENT_CATALOG_PUBLISHING.md` | Catalog model, localization, rights metadata, and publishing workflow |
| `READER_MEDIA_PIPELINE.md` | Reader behavior, upload pipeline, image processing, and PDF ingestion |
| `SEARCH_DISCOVERY_LIBRARY.md` | Search, filtering, discovery, library, and progress |
| `ADMIN_MODERATION_AUDIT.md` | Admin console, moderation, reports, and audit events |
| `SECURITY_PRIVACY.md` | Threat controls, privacy, retention, and secure implementation |
| `OPERATIONS_DEPLOYMENT_TESTING.md` | Environments, deployment, observability, backups, and QA |
| `DESIGN_HANDOFF.md` | Requirements the UI/UX agent must derive into screens and states |
| `DECISIONS.md` | Confirmed decisions, provisional recommendations, and unresolved questions |

## 5. How agents must use these documents

Before making changes:
1. Read `AGENTS.md` and `README.md`.
2. Read every specification file relevant to the assigned task.
3. Identify requirements that are confirmed versus provisional.
4. Inspect the existing repository and current implementation.
5. Produce a short implementation plan and list assumptions.
6. Do not invent missing product behavior.
7. Do not add out-of-scope features simply because they are common in other platforms.
8. Do not change database contracts or API semantics without documenting the change.
9. Add tests and update documentation with implementation changes.
10. Never publish, deploy, delete production data, or alter secrets without explicit approval.

## 6. Important terminology

- **Series:** A top-level visual work or publication.
- **Volume:** An optional grouping of chapters/issues.
- **Chapter/Issue:** A readable unit within a series.
- **Page:** An ordered display unit in a chapter.
- **Media asset:** A stored source file or generated derivative.
- **Localized field:** A value associated with a language/locale.
- **Rights metadata:** Recorded information about source, rights holder, license claim, and review status. It is not legal verification by itself.
- **Entitlement:** A decision that a user may access a resource. V1 uses public publication access only; the abstraction may support future access rules.
- **Publication state:** Whether content is draft, in review, published, or archived.
- **Processing state:** Whether an uploaded asset is pending, processing, ready, or failed. It is independent of publication state.

## 7. Specification precedence

1. Explicit product-owner decisions recorded in `DECISIONS.md`.
2. Confirmed requirements in this document set.
3. Existing approved architecture decisions in the repository.
4. Implementation conventions.
5. Agent assumptions — assumptions must never override higher-priority sources.
