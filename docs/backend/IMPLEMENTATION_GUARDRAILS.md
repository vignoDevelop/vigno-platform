# VIGNO — Backend Implementation Guardrails and Specification Reconciliation

**Purpose:** Clarify implementation boundaries across the existing V1 backend documents without silently changing product decisions.

## 1. Authority

Read `SPECIFICATION_INDEX.md` first. `DECISIONS.md` contains confirmed product and technology decisions. `ARCHITECTURE.md` defines the approved system topology. Domain, schema, API, security, Cloudflare, and acceptance documents define their respective contracts.

This document is an implementation clarification. It does not supersede an approved product decision or authorize a new technology.

## 2. Architecture and module boundaries

Implement a TypeScript modular monolith. Keep domain modules cohesive and use explicit application services. Worker deployments may be separated for operational reasons, but do not duplicate business rules across Workers or turn each domain module into a microservice.

Recommended logical layers:

1. **Transport:** Hono route registration, HTTP parsing, status codes, response serialization.
2. **Validation:** Zod schemas for params, query, body, and environment.
3. **Application:** use cases, orchestration, transaction boundaries, permission requirements.
4. **Domain:** invariants, state transitions, policies, domain errors.
5. **Persistence:** Drizzle repositories and transaction-aware queries.
6. **Infrastructure adapters:** R2, Queues, Containers, email provider, cache, external services.

Do not let route handlers contain complex business rules. Do not let domain code depend on Hono, React, or Cloudflare request objects.

## 3. Database and authentication ownership — mandatory proof-of-concept

The current documents specify Better Auth while the proposed domain schema also describes VIGNO-owned `users`, `user_identities`, and optionally `user_sessions` tables. These concepts must be reconciled before authentication implementation.

Required spike:
- Verify the supported Better Auth adapter/schema for the selected Workers + PostgreSQL + Hyperdrive runtime.
- Decide whether Better Auth owns canonical user/session/account/verification persistence or whether a documented adapter maps it to VIGNO's chosen tables.
- Define the stable VIGNO user identifier and foreign-key relationship for library, progress, audit, and content records.
- Avoid creating a second password store, second session store, or duplicate user identity.
- Document migration ownership, field mapping, deletion behavior, and test coverage.
- Update `DATABASE_SCHEMA.md`, `AUTHENTICATION_AUTHORIZATION.md`, and the implementation ADR before broad auth work.

Do not assume table names are interchangeable. Do not write custom password hashing or session cryptography as a workaround.

## 4. Email provider boundary

The V1 email subsystem is provider-independent. Implement the application service, templates, outbox, delivery state, safe retry policy, and development sink first.

The architecture may use Cloudflare Email Service if the account and plan support the required transactional use case and deliverability is verified. The provider integration remains deferred until the account, sender domain, recipient behavior, bounce handling, and operational limits have been tested.

Production must not claim that an email was delivered or accepted when no provider accepted it. Do not enable production verification/reset flows without a working provider and verified end-to-end behavior.

## 5. API contract requirements

- Base path is `/api/v1`.
- Use the error envelope defined in `API_CONTRACTS.md`.
- Use UUIDs and UTC ISO-8601 timestamps where specified.
- Enforce pagination limits server-side.
- Do not trust client-supplied role, owner ID, publication status, or storage key.
- Keep public, account, and admin serializers separate.
- Document all implemented routes in OpenAPI and test them.
- A route is not implemented merely because it appears in a specification or UI mockup.

Before frontend implementation depends on a new endpoint, define its request/response, auth, errors, cache policy, and pagination.

## 6. Admin Control Center scope guard

`ADMIN_CONTROL_CENTER.md` describes a broad operational target. Some sections—advanced analytics, communications tooling, settings, exports, backup controls, and advanced security dashboards—may require schema, telemetry, provider integrations, and APIs not yet defined or implemented.

Therefore:
- Treat the document as product direction and capability requirements, not evidence that every module exists.
- Implement only capabilities with approved V1 scope and a real API/data source.
- Hide deferred modules or label them accurately as unavailable.
- Display `Unknown` or unavailable when a health signal is absent or stale.
- Never fabricate counts, charts, delivery status, backups, or service health.
- Do not create unused placeholder tables solely to make a dashboard appear complete.
- Before implementing a module, trace its UI action to permission, API, application service, persistence, audit event, and acceptance test.

If the Admin Control Center scope needs prioritization, record the decision in `OPEN_DECISIONS.md` and obtain owner approval.

## 7. PostgreSQL and Drizzle rules

- PostgreSQL is the relational source of truth.
- Drizzle schema and SQL migrations must agree.
- Use explicit transactions for multi-record publishing, permission changes, and other invariants.
- Use database constraints for uniqueness and referential integrity, not only application checks.
- Store binaries in R2, not PostgreSQL.
- Keep JSONB for genuinely variable metadata, not as a substitute for relational entities.
- Never cascade-delete audit history or published content without an approved lifecycle policy.
- Add indexes based on actual query patterns and verify query plans.
- Store timestamps in UTC.
- Never edit a migration already applied to a shared environment; add a new migration.

## 8. Media processing and publication

Keep editorial state separate from processing state.

A valid lifecycle is:
1. Upload session created by API.
2. Browser uploads to private R2 using scoped authorization.
3. Server verifies object, size, checksum, and signature.
4. Asset and processing job are persisted.
5. Queue dispatches an idempotent job.
6. Container performs heavy PDF/image processing.
7. Derived objects are written to versioned R2 keys.
8. Orchestrator verifies output and updates PostgreSQL.
9. Authorized staff review the output.
10. A separate authorized publish action exposes approved content.

Processing success never implies editorial approval or publication. Retries must not duplicate pages or reorder assets.

## 9. Security and authorization

- Deny by default.
- Check permissions at every server-side operation, including background administrative commands.
- Check ownership and publication visibility on every relevant read.
- Protect private R2 objects and prevent cache leakage.
- Validate file contents, not just filename or browser MIME type.
- Rate-limit authentication, reset, search abuse, and upload-session creation.
- Redact tokens, credentials, private content, and sensitive personal data from logs.
- Require audit records for sensitive admin actions.
- Do not expose raw storage paths or secrets to clients.

## 10. V1 exclusions

Do not implement or expose as working V1 capabilities:
- Payments, subscriptions, checkout, orders, refunds, wallets, ledgers, or creator payouts.
- Comments, ratings, reviews, social feeds, or direct messages.
- Public creator self-publishing.
- Advanced personalized recommendation models.
- Simulated provider integrations or fake dashboard metrics.

A future entitlement boundary may be preserved, but it must not be presented as an active V1 payment system.

## 11. Required proof and documentation

Before broad implementation, record:
- Better Auth/Workers/Hyperdrive/PostgreSQL compatibility proof.
- R2 direct-upload proof.
- Queue-to-Container multi-page PDF proof.
- Email provider/sender proof.
- Staging migration and backup-restore proof.

Update the relevant backend document, `OPEN_DECISIONS.md`, task handoff, and session log when a proof changes the approved implementation path.
