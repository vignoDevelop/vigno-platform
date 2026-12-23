> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Operations, Deployment, and Testing

## 1. Environments

Maintain:
- Local development.
- Shared staging.
- Production.

Each environment has separate:
- Database.
- Object storage bucket.
- Secrets.
- Auth callback URLs.
- CDN configuration.
- Email provider credentials.
- Monitoring configuration.

Do not use production credentials in local development.

## 2. Deployment principles

- Git repository is the source of truth.
- `main` contains approved stable changes.
- `develop` is the integration branch if that workflow remains in use.
- Use pull requests and human review.
- Protect production deployment behind explicit approval.
- Build once and promote the same artifact where the platform allows.
- Keep migrations coordinated with application releases.
- Document rollback steps.

## 3. Configuration

Maintain:
- `.env.example` with names and safe placeholders only.
- Environment variable documentation.
- Startup validation for required settings.
- No secret defaults in production.
- Feature flags for controlled rollout of risky functionality.

## 4. Background jobs

Jobs may include:
- Image derivative generation.
- PDF rasterization.
- Thumbnail generation.
- Email delivery.
- Search indexing.
- Cache invalidation.

Requirements:
- Durable queue or job persistence.
- Retry policy with backoff.
- Maximum attempts.
- Dead-letter or failed-job visibility.
- Idempotent processing.
- Job correlation IDs.
- Operational dashboard or logs.
- Ability to retry a failed job safely.

Do not retry permanent failures indefinitely.

## 5. Observability

Logs:
- Structured JSON where possible.
- Request ID and job ID.
- Severity level.
- Module and operation.
- Safe error code.
- No passwords, tokens, or private content.

Metrics:
- API latency and error rate.
- Database connection saturation.
- Queue depth and job age.
- Media processing duration and failure rate.
- Upload rejection rate.
- Storage usage.
- CDN/cache behavior where available.

Alerts:
- Sustained API failure.
- Database unavailable.
- Queue backlog beyond threshold.
- Media processing failure spike.
- Backup failure.
- Storage capacity or quota risk.

## 6. Backup and recovery

Before launch, define RPO and RTO. Test restoration, not merely backup creation. Include database and object storage recovery in the plan.

## 7. Testing strategy

### Unit tests
- Domain state transitions.
- Permission evaluation.
- Page ordering.
- Localization fallback.
- Rights metadata validation.
- Progress validation.

### Integration tests
- Database constraints.
- Upload-session lifecycle.
- Object storage verification.
- Media job processing.
- PDF conversion.
- Publication transaction and outbox.
- Cache invalidation.

### API tests
- Authentication.
- Authorization.
- Validation errors.
- Pagination.
- Public visibility.
- IDOR prevention.
- Rate limits.

### End-to-end tests
- Guest browse and read.
- Register, verify, and login.
- Add series to library.
- Resume reading.
- Admin creates series.
- Admin uploads individual images.
- Admin bulk uploads images.
- Admin uploads PDF and reviews generated pages.
- Admin publishes chapter edition.
- Unpublished content is inaccessible.

### Visual and accessibility tests
- Mobile reader.
- Desktop reader.
- RTL and LTR.
- Keyboard navigation.
- Contrast.
- Focus states.
- Reduced motion.
- Loading/error/empty states.

## 8. Release gates

Do not release unless:
- Critical tests pass.
- Migrations are reviewed.
- Secrets are not present in the repository.
- Admin permissions are tested.
- Unpublished content is inaccessible.
- Upload processing is stable.
- Backup and restore have been tested.
- Monitoring and error reporting are active.
- Rollback procedure is documented.

## 9. Cloudflare V1 operations

Deploy web/API/media orchestration as Workers and the heavy parser as a Container. Use Cloudflare Queues for asynchronous jobs and R2 for objects. Use Hyperdrive for PostgreSQL connectivity. Keep local, staging, and production resources separate. Do not use production R2 buckets, database credentials, or email sender credentials during local development.

Release checks must verify actual queue consumption, container processing, R2 object privacy, database backup/restore, email delivery, and rollback behavior. The dashboard must show `Unknown` when a provider health integration is absent rather than fabricate a healthy status.
