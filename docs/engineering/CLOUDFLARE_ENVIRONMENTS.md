# VIGNO — Cloudflare Environments and Synchronization

## 1. Approved topology

The V1 architecture uses:

- Astro SSR Worker for public web rendering.
- Hono API Worker for versioned REST and domain use cases.
- Cloudflare Hyperdrive for Worker-to-managed-PostgreSQL connectivity.
- Neon PostgreSQL as preferred provider; Supabase PostgreSQL only by explicit decision.
- Cloudflare R2 for private originals, approved derivatives, and optional private evidence.
- Cloudflare Queues for durable media and email job dispatch.
- Cloudflare Containers for CPU/memory-intensive PDF and image processing.
- Cloudflare CDN/WAF/DNS for delivery and edge protection.

Keep the system a modular monolith. Separate Worker deployments are deployment boundaries, not permission to duplicate domain logic or create uncontrolled microservices.

## 2. Environment isolation

Maintain three isolated environments:

| Environment | Purpose | Data/resources |
|---|---|---|
| Local | Developer iteration | Local/test database, local or emulated storage/queues, mail sink |
| Staging | Production-like verification | Dedicated DB, buckets, queues, domain, sender, and secrets |
| Production | Real users | Separate protected resources and restricted credentials |

Never point local or staging code at production data or storage. Never reuse production secrets in lower environments.

## 3. Resource separation

Create distinct resources per environment. The following are logical names; actual Cloudflare IDs and binding names must be recorded from the repository configuration and account, never guessed.

### PostgreSQL and Hyperdrive
- Separate database or isolated branch for each environment.
- Separate Hyperdrive configuration and credentials.
- No database connection string in browser code.
- Hyperdrive is a connectivity/pooling layer, not a database replacement.
- Confirm region, connection limits, backup/PITR capabilities, and restore procedure.

### R2
Logical buckets:
- `vigno-source-private`: original uploads and unpublished source media.
- `vigno-derived-public`: approved, versioned reader derivatives and public covers.
- `vigno-private-evidence`: optional rights evidence and restricted administrative attachments.

Keep source/evidence private. Public delivery must expose only approved derivatives. Use opaque server-generated keys; never use user filenames as storage paths.

### Queues
Logical queues:
- `vigno-media-processing`
- `vigno-email-delivery`

Messages should contain identifiers and safe metadata, not binary files, passwords, raw reset/verification tokens, or large payloads. Define retry limits, exponential backoff, poison-message handling, and a dead-letter/failed-job strategy. Consumers must be idempotent.

### Containers
Use a dedicated, reproducible media-processing image. Pin dependencies and enforce:
- Non-root execution.
- CPU, memory, disk, page-count, and execution-time limits.
- Restricted outbound network.
- Isolated filesystem access.
- Safe temporary-file cleanup.
- Patched parser/decoder dependencies.

Containers are for heavy processing, not public upload endpoints or synchronous request-path work. Verify Workers Paid availability, limits, and cost before production use.

## 4. Binding contract

Expected logical binding categories include:
- Hyperdrive connection.
- R2 source, derivative, and evidence buckets.
- Queue producer/consumer bindings.
- Container binding.
- Optional image transformation, KV, or other services only when justified.

The exact binding identifiers must match `wrangler.toml`/`wrangler.jsonc` and application code. If a binding name changes, update the config, code, and this document in the same PR.

Do not hard-code account IDs, bucket IDs, database URLs, API tokens, or environment-specific values in source.

## 5. Configuration and secrets

- Commit `.env.example` with names and safe placeholders only.
- Validate required environment variables at startup.
- Keep secrets in Cloudflare's environment-specific secret store or the relevant provider secret manager.
- Record secret **names** and owning environment in deployment documentation; never record secret values.
- Do not print secrets in logs or error messages.
- Rotate a credential if it is exposed; do not merely delete the visible occurrence.

## 6. Queue and media lifecycle

1. API validates metadata and creates a scoped upload session.
2. Browser uploads to private R2.
3. API verifies object existence, byte size, checksum, and file signature.
4. API records the asset and enqueues a processing job.
5. Queue consumer claims the job idempotently.
6. Container processes the source under resource limits.
7. Derived objects are written with deterministic/versioned keys.
8. Orchestrator verifies outputs and updates PostgreSQL.
9. Admin previews and reviews the result.
10. Publication requires a separate authorized editorial action.

Processing success must never publish content automatically.

## 7. Cache policy

- Public catalog pages may use short-lived caching with safe invalidation.
- Public immutable derivative URLs may use long-lived caching when versioned.
- Auth, profile, library, progress, admin, upload-session, unpublished content, and private source responses must be private/no-store unless a reviewed alternative exists.
- Cache purge is not an authorization control.

## 8. Deployment and approval

- Use a reviewed PR and CI checks.
- Deploy to staging before production.
- Run migrations in a controlled release sequence.
- Verify health, queues, R2 privacy, media processing, email delivery, and rollback.
- Production deploy, DNS changes, secret rotation, resource deletion, and production migrations require explicit owner approval.
- Do not claim a deployment succeeded based only on a successful local build.

## 9. Required operational evidence

Record:
- Environment and deployment identifier.
- Worker versions and routes.
- Hyperdrive target identifier (not connection string).
- R2 bucket names/IDs.
- Queue names and retry/DLQ settings.
- Container image digest and resource limits.
- Migration version.
- Health-check results.
- Backup/restore evidence.
- Rollback instructions.
