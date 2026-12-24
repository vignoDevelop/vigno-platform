# VIGNO — Open Engineering Decisions

This is a decision queue, not a place to silently make product choices. Each item must be closed with evidence and, where required, owner approval.

## O-001 — Better Auth persistence mapping

**Status:** Open; proof-of-concept required.  
**Conflict:** Backend architecture selects Better Auth, while the schema specification describes VIGNO `users`, `user_identities`, and optional `user_sessions`.  
**Required outcome:** One canonical identity/session persistence model, stable user ID mapping, no duplicate auth stores, reviewed migrations.  
**Required updates:** `DATABASE_SCHEMA.md`, `AUTHENTICATION_AUTHORIZATION.md`, and an ADR/decision record.

## O-002 — Production email provider activation

**Status:** Deferred.  
**Context:** The email application service/outbox is in V1; provider activation depends on account capability, sender verification, deliverability, and operational tests.  
**Required outcome:** Provider-independent adapter selected and verified; no false delivery success.  
**Required updates:** `EMAIL_SYSTEM.md`, `CLOUDFLARE_DEPLOYMENT.md`, operational runbook.

## O-003 — Admin Control Center V1 capability cut

**Status:** Needs capability-by-capability trace.  
**Context:** `ADMIN_CONTROL_CENTER.md` describes broad operational modules. Not all are guaranteed by current API/schema/telemetry contracts.  
**Required outcome:** Mark each capability `V1 implemented`, `V1 required`, `deferred`, or `unavailable`; map to permission, endpoint, data source, audit, and acceptance test.  
**Rule:** No fake metrics or decorative controls.

## O-004 — Figma canonical page/frame inventory

**Status:** Pending authenticated inspection.  
**Source reference:** https://www.figma.com/design/Dm4kq3npIqSZYIaKFFabH3/Untitled?node-id=1-2  
**Required outcome:** Verify canonical file, pages, design-system page, screen frames, responsive variants, components, and prototype interactions. Populate `FIGMA_MAPPING.md` and `DESIGN_SYSTEM.md`.

## O-005 — `develop` branch reconciliation

**Status:** Blocked pending reviewed merge strategy.  
**Context:** On 2026-12-24, `develop` was 6 commits ahead and 4 behind `main`. The two branches contain different versions of documentation.  
**Required outcome:** Semantic file-by-file reconciliation; preserve unique work; no blind merge or branch reset.  
**Required approval:** Owner approval before merge.

## O-006 — Cloudflare resource and binding identifiers

**Status:** Pending account/repository inspection.  
**Required outcome:** Record actual Wrangler binding names, environment-specific resource IDs, queue retry/DLQ configuration, Container image digest, and Hyperdrive config identifiers. Never record secret values.



## O-007 — Authorized GitHub write workflow

**Status:** Open for execution-path selection; no repository changes have been made.  
**Context:** The ChatGPT GitHub connector used for this session is read-only. A branch creation attempt returned `403 Resource not accessible by integration`. OpenAI Help Center guidance says direct GitHub editing/pushing is handled through Codex, not the read-only ChatGPT GitHub app.  
**Required outcome:** Apply the prepared documentation package using an explicitly authorized write-capable workflow; create a task branch from the latest `main`; open a PR; do not merge without owner approval.  
**Security:** Never ask the owner to paste tokens, private keys, or passwords into chat.
