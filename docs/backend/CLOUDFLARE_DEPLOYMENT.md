# VIGNO — Cloudflare Deployment Specification

**Status:** V1 deployment baseline  
**Target:** Cloudflare Workers platform with managed PostgreSQL

## 1. Cloudflare services

| Service | V1 use | Required? |
|---|---|---|
| DNS / CDN / WAF | Domain, TLS, caching, edge protection | Yes |
| Workers | Astro SSR, Hono API, job orchestration | Yes |
| R2 | Source files and generated reader media | Yes |
| Queues | Media and email job dispatch | Yes |
| Containers | PDF rasterization and image processing | Yes for production PDF support |
| Hyperdrive | PostgreSQL connection pooling | Yes |
| Images / image transformations | Responsive delivery and optimization | Recommended |
| Email Service | Transactional verification/reset/security mail | Optional based on account availability and deliverability |
| KV | Small non-authoritative cache/config only | Optional |
| Durable Objects | Coordination only if a measured workflow requires it | Not required initially |
| D1 | Not the primary V1 database | No |

## 2. Database provisioning

Create managed PostgreSQL in an EU region suitable for the initial audience. Neon is the preferred starting point; Supabase is acceptable. Choose a production tier with backups and enough compute/connection capacity. Create separate databases or isolated branches for development, staging, and production.

Create a Hyperdrive configuration pointing to the production database. Use the same approach for staging with separate credentials/configuration. Do not expose the database connection string to browser code.

## 3. R2 buckets

Create separate buckets:
- `vigno-source-private`
- `vigno-derived-public`
- `vigno-private-evidence` (only if rights evidence is retained)

Set CORS only for the actual VIGNO origins and required upload methods/headers. Use short-lived scoped upload authorizations. Keep source and evidence buckets private. Public bucket access must not make unreviewed content accessible. Use server-generated opaque keys and versioned derivative names.

## 4. Queues

Create at least:
- `vigno-media-processing`
- `vigno-email-delivery`

Configure retry limits and a failed/dead-letter handling strategy. Queue messages contain identifiers and safe metadata, not binary files, passwords, reset tokens, or large payloads. Jobs must be idempotent.

## 5. Containers

Create a dedicated media processor image with:
- PDF parser/rasterizer.
- Image decoder/encoder.
- Non-root execution.
- Explicit CPU, memory, disk, page-count, and execution-time limits.
- Restricted network access.
- Patched dependencies and reproducible builds.

The queue consumer/orchestrator invokes the container with a job ID and scoped object references. The container reads the private source, writes derived outputs, and returns a structured result. The orchestration layer validates outputs and updates PostgreSQL. Never expose the container directly as a public upload endpoint.

## 6. Email sender

First test whether Cloudflare Email Service is enabled for the account and supports arbitrary-recipient transactional sending for the intended plan. Verify sender domain and DNS authentication records, test Gmail and other mailbox delivery, inspect bounce/complaint handling, and verify rate/recipient limits. If any requirement fails, configure a transactional email provider through the same application adapter.

Email templates required for V1:
- Verify email.
- Reset password.
- Optional security/session notification.

Use a dedicated sender address on the VIGNO domain. Do not use a personal Gmail account as the sender. Gmail users can receive verification messages.

## 7. Worker bindings and secrets

Keep bindings/environment-specific values in Wrangler/Cloudflare configuration:
- Hyperdrive binding.
- R2 bucket bindings.
- Queue producer/consumer bindings.
- Container binding/entrypoint.
- Optional Images binding.
- Optional KV binding.

Secrets must be stored through Cloudflare secret management:
- Better Auth secret.
- Email provider credentials if needed.
- Any external integration credentials.
- Database credentials are managed through Hyperdrive configuration, not frontend environment variables.

Maintain `.env.example` with placeholder names only. Never commit actual secrets.

## 8. Deployment environments

### Local
- Local Astro/Workers development runtime.
- Local or isolated development PostgreSQL.
- Local R2/queue emulation where practical.
- Test email sink or provider sandbox.
- Never use production credentials.

### Staging
- Separate database, buckets, queues, email sender, and domain.
- Production-like migrations and media processing.
- Test account verification and PDF ingestion end-to-end.

### Production
- Protected deployment branch and human approval.
- Database backup verified.
- Rollback instructions documented.
- WAF/rate limits enabled.
- Observability and alerting enabled.
- No sample metrics represented as live.

## 9. Cache rules

- Public catalog pages may use short-lived edge caching with purge/revalidation on publication changes.
- Public immutable derivatives use long-lived cache headers and versioned URLs.
- Auth, profile, library, reading progress, admin, upload sessions, and unpublished content responses must be private/no-store unless a safe, explicit cache design is implemented.
- Cache purge is not an authorization mechanism.

## 10. Operational caveats

- Cloudflare Workers and Containers are usage/plan-limited; validate account plan limits and pricing before launch.
- Hyperdrive reduces connection overhead; it does not make an undersized PostgreSQL database infinitely scalable.
- R2 stores objects; it does not validate or process them.
- Email Service availability and beta status must be checked in the account before relying on it.
- Container processing is asynchronous; first-time provisioning and cold starts must be handled with job states and retries.
