# VIGNO — Repository-Wide Development Contract

**Status:** Normative repository instructions  
**Applies to:** Every human contributor, AI coding agent, IDE assistant, CLI agent, and future development tool  
**Current product baseline:** VIGNO V1  
**Primary rule:** The repository and approved product/design specifications are the source of truth.

## 1. Mandatory start-up sequence

Before any task, every contributor MUST:

1. Read this file and `README.md`.
2. Read `docs/engineering/README.md`.
3. Read `docs/engineering/SESSION_CONTINUITY.md` and the latest entries in `docs/engineering/SESSION_LOG.md`.
4. Read the active task handoff under `docs/engineering/handoffs/`, if one exists.
5. Inspect the current Git branch, working tree, recent commits, and relevant source files.
6. Read `docs/backend/SPECIFICATION_INDEX.md` and the relevant backend specifications for any API, data, authentication, publishing, security, or infrastructure work.
7. Read `docs/engineering/FRONTEND_FIGMA_CONTRACT.md` for every visual/UI task.
8. Confirm that the local workspace is based on the intended remote branch and is not stale.

Do not rely on conversation history, cached model context, or assumptions as a replacement for repository inspection.

## 2. Product and architecture baseline

VIGNO is a platform for discovering and reading comics, manga, manhwa, manhua, webtoons, graphic novels, and independent visual stories.

The approved V1 architecture is:

- Web: Astro + React + TypeScript.
- Web runtime: Cloudflare Workers using the official Astro Cloudflare adapter.
- API: Hono + TypeScript on Cloudflare Workers.
- Database: managed PostgreSQL; Neon is preferred, Supabase PostgreSQL is an acceptable alternative only through an explicit decision.
- Worker-to-database connectivity: Cloudflare Hyperdrive.
- ORM and migrations: Drizzle ORM with reviewed SQL migrations.
- Object storage: Cloudflare R2.
- Asynchronous jobs: Cloudflare Queues.
- Heavy PDF/image processing: Cloudflare Containers.
- Authentication: Better Auth, subject to the compatibility proof-of-concept specified in the backend documents.
- Validation: Zod.
- Tests: Vitest, API integration tests, and Playwright.
- Workspace: pnpm workspaces.

The backend specification set in `docs/backend/` is authoritative for V1 behavior and domain requirements. Do not replace this stack, introduce a second frontend framework, change the primary database, or add a new infrastructure provider without a documented proposal and explicit product-owner approval.

## 3. Authority and conflict resolution

When documents disagree, use this order:

1. Explicit product-owner decisions recorded in `docs/backend/DECISIONS.md`.
2. V1 scope and conflict rules in `docs/backend/SPECIFICATION_INDEX.md`.
3. Domain, database, API, authentication, security, and acceptance specifications.
4. Architecture and Cloudflare deployment specifications.
5. Engineering workflow documents.
6. Existing code and implementation conventions.
7. Contributor assumptions.

Existing code is evidence of current behavior, not automatic approval to contradict the product specification. If a real conflict remains, stop the affected implementation, record it in `docs/engineering/OPEN_DECISIONS.md`, explain the impact, and request a decision. Do not silently invent product behavior.

## 4. Frontend: Figma is the visual source of truth

For every frontend screen or visual component:

- Implement the approved Figma design; do not redesign or approximate it.
- Inspect the actual page, frame, component, variants, variables, typography, assets, and prototype interactions before coding.
- Match layout, hierarchy, spacing, dimensions, typography, color, borders, radii, shadows, icons, image crop, and responsive behavior.
- Use existing Figma components and tokens where available. Do not create a parallel design system without documenting why.
- Map every implemented screen to its Figma page/frame/node in `docs/engineering/FIGMA_MAPPING.md`.
- Record extracted tokens and component rules in `docs/engineering/DESIGN_SYSTEM.md`.
- Keep loading, empty, error, disabled, focus, hover, pressed, permission-denied, and partial-failure states consistent with the approved design or document a missing design state.
- Verify the implementation against Figma using browser screenshots at the target viewport sizes. Fix measurable differences before marking the task complete.

If the exact design, frame, state, asset, or responsive behavior cannot be found, do not guess. Record the missing reference and mark the affected task blocked pending clarification or design completion.

The current owner-provided Figma reference is recorded in `docs/engineering/FRONTEND_FIGMA_CONTRACT.md`. Treat the file contents—not the URL's display title—as authoritative. Verify the file and page structure when access is available.

Motion must remain purposeful and lightweight: visible hover/pressed/focus states; restrained login/sign-up transitions; slight comic-card magnification on hover; subtle page/modal transitions; prefer opacity and small transforms and avoid expensive or excessive animation.

## 5. Backend and data rules

- Follow `docs/backend/SPECIFICATION_INDEX.md` and all relevant domain/API/database/security specifications.
- Implement the backend as a modular monolith with clear module boundaries; do not split it into microservices without approval.
- Keep HTTP handlers thin. Separate transport validation, application use cases, domain rules, persistence, and infrastructure adapters.
- Do not put business rules in React components or route handlers.
- Treat API contracts as public interfaces between frontend and backend. Do not silently rename fields, change status values, alter pagination, or change error envelopes.
- Validate all untrusted input at the boundary with Zod or the established equivalent.
- Enforce authorization on the server for every protected operation. Hiding a button is not security.
- Use transactions for multi-record state changes that must remain consistent.
- Make retries and asynchronous processing idempotent.
- Add tests and migration coverage with each relevant feature.
- Never expose unpublished content, private media, credentials, internal storage keys, or another user's library/progress.
- Do not implement V1-deferred commerce, comments, ratings/reviews, public creator publishing, or fake recommendation systems.

## 6. Database and migration rules

- PostgreSQL is the primary source of truth for relational product data.
- Drizzle schema and committed SQL migrations must agree.
- Every schema change requires a migration, constraints/index review, test updates, and a documented rollback/forward-recovery plan.
- Never edit an already-applied migration to change history; add a new migration.
- Never run destructive or production migrations without explicit human approval.
- Never reset, drop, truncate, or seed production data without explicit approval.
- Do not create duplicate identity/session tables until the Better Auth compatibility spike resolves ownership and mapping. See `docs/backend/IMPLEMENTATION_GUARDRAILS.md`.

## 7. Cloudflare and environment rules

- Keep local, staging, and production resources separate.
- Use environment-specific Wrangler configuration and bindings.
- Keep source uploads and rights evidence private in R2.
- Publish only approved derivatives.
- Use Queues for durable asynchronous jobs and Containers for resource-intensive media work.
- Use Hyperdrive for Worker-to-PostgreSQL connectivity; it does not replace database sizing, backups, indexes, or capacity planning.
- Store secrets only in the appropriate environment secret manager. Never commit secrets or paste them into prompts, issues, logs, screenshots, or documentation.
- Never deploy to production, change DNS, rotate secrets, modify production resources, or run production migrations without explicit human approval.

## 8. Git and collaboration rules

- `main` is the stable, reviewed source of truth.
- `develop` is intended to be the integration branch, but its current divergence from `main` is documented in `docs/engineering/GIT_WORKFLOW.md`. Do not assume it is synchronized.
- Use task-oriented branch names. Never encode a specific AI tool, model, account, or vendor in branch names or permanent instructions.
- One active owner per task and per overlapping file scope. Other contributors may review, but must not concurrently edit the same files.
- Use pull requests for integration. Do not force-push, delete branches, bypass review, or merge to `main` without explicit approval.
- Do not overwrite remote work. Fetch and compare before pushing.
- Keep commits focused and descriptive.

## 9. Task lifecycle and mandatory handoff

Every substantial task MUST have a task ID and a handoff record based on `docs/engineering/handoffs/TEMPLATE.md`.

At the end of each work session—or before switching account, model, tool, agent, workspace, or person—the active contributor MUST:

1. Update the task handoff with exact current status.
2. Append an entry to `docs/engineering/SESSION_LOG.md`.
3. Record current branch, base SHA, latest commit SHA, changed paths, tests actually run, and uncommitted work.
4. Record decisions, rejected approaches, blockers, risks, and the single next action.
5. Record any new or unresolved API, database, Figma, or Cloudflare contract.
6. Ensure another contributor can resume without relying on private conversation history.

A new contributor MUST read the latest session log and active handoff before doing work. If the handoff is missing or stale, reconstruct state from Git and files first; do not guess.

## 10. Definition of done

A task is complete only when:

- Its acceptance criteria are met.
- The implementation matches the relevant product, backend, and Figma specifications.
- Relevant tests, type checks, lint, and builds have actually run and their results are recorded.
- API and database contracts are synchronized.
- Security, privacy, accessibility, and responsive behavior have been checked where relevant.
- Documentation, mapping, handoff, and session log are updated.
- No secrets or unrelated changes are present.
- Remaining limitations and approvals are reported honestly.

Never claim a test, build, deployment, visual comparison, or integration succeeded unless it was actually executed and verified.
