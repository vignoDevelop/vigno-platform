> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Security and Privacy Requirements

## 1. Security objectives

Protect:
- User accounts and sessions.
- Private profile and library data.
- Unpublished content.
- Original media and rights evidence.
- Admin functions.
- Database and storage credentials.
- Operational infrastructure.

Security is a release requirement, not a post-launch enhancement.

## 2. Threat model

Consider at minimum:
- Account takeover.
- Credential stuffing and brute force.
- Session theft.
- Broken access control / IDOR.
- Privilege escalation.
- Malicious file upload.
- Parser vulnerabilities in image/PDF processing.
- Storage bucket exposure.
- CDN cache leakage.
- SQL injection.
- Cross-site scripting.
- CSRF.
- SSRF in any URL-fetching feature.
- Spam and automated abuse.
- Data loss and accidental destructive admin actions.
- Dependency and supply-chain vulnerabilities.

## 3. Authentication controls

- Secure password hashing.
- Email verification.
- Rate limiting.
- Single-use reset tokens.
- Secure session cookies.
- Session revocation.
- MFA for privileged users.
- Security notifications.
- Generic account recovery responses.

## 4. Authorization controls

- Deny by default.
- Server-side permission checks.
- Resource ownership checks.
- No trust in client-supplied role or owner fields.
- Separate public and admin response serializers.
- Verify publication visibility on every content access path.
- Test guessed IDs and direct media URLs.

## 5. File security

- Validate file signatures and decode content.
- Enforce size, dimension, page-count, and processing-time limits.
- Use isolated workers for PDF/image processing.
- Keep originals private.
- Generate opaque storage keys.
- Do not serve untrusted originals inline from the main application origin.
- Patch processing libraries.
- Restrict worker filesystem and network access.
- Store safe error codes, not raw parser output in user-facing messages.

## 6. Web application controls

- Parameterized queries/ORM-safe access.
- Output encoding and sanitization.
- Content Security Policy where feasible.
- CSRF protection for cookie-authenticated mutations.
- Strict CORS allowlist.
- Security headers.
- Request size limits.
- Rate limiting.
- Input validation.
- SSRF protection if remote URL ingestion is ever added.

## 7. Secrets management

- Never commit `.env` files or secrets.
- Use environment-specific secret stores.
- Rotate exposed credentials immediately.
- Keep service keys server-side.
- Use least-privilege storage credentials.
- Separate development, staging, and production credentials.
- Do not paste secrets into AI prompts or issue trackers.

## 8. Privacy principles

- Collect only data needed for product functionality and security.
- Explain data collection in a privacy notice.
- Keep reading history private by default.
- Avoid unnecessary behavioral tracking.
- Define retention periods.
- Support account access/deletion workflows subject to approved legal obligations.
- Do not expose private reports or rights evidence publicly.
- Minimize IP/device metadata and define retention.

## 9. Data retention

The following require explicit policy approval:
- User account records after deletion.
- Security and audit logs.
- Upload source files.
- Failed upload files.
- PDF originals after successful conversion.
- Reports and rights evidence.
- Backups and backup expiry.

Do not implement arbitrary retention periods without product/legal approval.

## 10. Backup and recovery

- Automated database backups.
- Point-in-time recovery if supported and justified.
- Object-storage versioning or equivalent protection for critical media.
- Documented recovery procedure.
- Periodic restore drills.
- Defined recovery point objective (RPO) and recovery time objective (RTO) before production.
- Protect backups with access control and encryption.

## 11. Security testing

Required:
- Dependency scanning.
- Secret scanning.
- Authorization tests.
- Upload validation tests.
- API rate-limit tests.
- CSRF/XSS checks appropriate to the architecture.
- Storage privacy checks.
- Backup restore tests.
- Admin privilege escalation tests.

Do not claim security certification based solely on passing automated scans.

## 12. Cloudflare-specific controls

- Use scoped R2 upload authorization and private source buckets.
- Validate upload completion server-side; never trust browser MIME type or object key.
- Restrict Container network access and run parsers with resource limits.
- Use Cloudflare secrets for Worker credentials and separate secrets by environment.
- Configure strict CORS, secure cookies, CSRF defenses appropriate to cookie auth, and rate limits for authentication and upload endpoints.
- Ensure CDN cache rules cannot expose user-specific API responses or private originals.
- Treat Cloudflare logs and observability as sensitive; redact credentials and tokens.
