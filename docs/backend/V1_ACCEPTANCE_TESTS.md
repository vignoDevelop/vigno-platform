# VIGNO — V1 Acceptance Tests

A release is not V1-ready until all blocking scenarios pass in staging.

## 1. Guest catalog and reader

- [ ] Guest can open home/discovery.
- [ ] Guest can search published series by localized title.
- [ ] Guest can filter by category, genre, language, and completion state where configured.
- [ ] Guest can open a published series detail page.
- [ ] Guest can see available chapter editions and select a language.
- [ ] Guest can read a published edition in page-based mode.
- [ ] Guest can read a published edition in vertical-scroll mode.
- [ ] Reader respects RTL/LTR/auto direction.
- [ ] Reader lazy-loads images and does not request the entire chapter at once.
- [ ] Guest cannot access draft, in-review, processing, or unpublished content through guessed IDs or direct API requests.

## 2. Registration and account

- [ ] User can register with email and password.
- [ ] Email intent is written to the outbox and delivery status is observable.
- [ ] Local development uses a mail sink without exposing development links in production.
- [ ] Production does not claim delivery when no provider is configured.
- [ ] When a provider is configured, verification email is sent through the transactional sender.
- [ ] Valid single-use verification token verifies the account.
- [ ] Expired or reused verification token is rejected safely.
- [ ] User can log in and log out.
- [ ] Password reset does not disclose whether an email exists.
- [ ] Reset token is single-use and expires.
- [ ] User can update allowed profile fields.
- [ ] User can delete their account through the approved workflow.
- [ ] Sessions can be revoked.
- [ ] Account-private API responses are never publicly cached.

## 3. Library and progress

- [ ] Registered user can add and remove a series from the library.
- [ ] Duplicate add requests are idempotent.
- [ ] User can set and change a reading status.
- [ ] Reading progress is stored per chapter edition.
- [ ] User can resume reading after refresh.
- [ ] User A cannot read or modify User B's library/progress.

## 4. Admin access and authorization

- [ ] Admin login is a separate route with the same VIGNO visual identity as user login.
- [ ] There is no public admin signup.
- [ ] Regular user cannot access admin APIs.
- [ ] Admin without a specific permission receives 403 for that action.
- [ ] Direct URL access does not bypass permission checks.
- [ ] Role/permission changes are audited.
- [ ] Privileged account MFA behavior is verified and accurately represented.

## 5. Catalog authoring and publishing

- [ ] Authorized content manager can create and edit a series.
- [ ] Admin can add localized metadata.
- [ ] Admin can create a volume (optional) and flexible chapter labels.
- [ ] Admin can create language-specific chapter editions.
- [ ] Page records belong to an edition, not directly to a chapter.
- [ ] Admin can add credits, publishers, genres, tags, and rights metadata.
- [ ] Rights metadata is not described as legal verification.
- [ ] Admin can preview a chapter edition before publication.
- [ ] Publish requires valid metadata, ready required pages, and publish permission.
- [ ] Unpublish is an explicit audited action.
- [ ] Processing success alone does not publish content.

## 6. Upload and processing

- [ ] Admin can upload one JPG/PNG/WebP image.
- [ ] Admin can upload multiple images in one batch.
- [ ] Page order is explicit and can be changed before publication.
- [ ] Admin can upload a PDF source.
- [ ] PDF is converted to ordered page images.
- [ ] Corrupt, encrypted, oversized, and unsupported files are rejected safely.
- [ ] Server validates file signature and actual decoded content.
- [ ] Original source remains private.
- [ ] Public reader receives only approved derivatives.
- [ ] Partial processing failure identifies failed pages.
- [ ] Retry does not duplicate pages or corrupt order.
- [ ] Admin can replace source or an individual page with audit history.
- [ ] Large processing work does not run synchronously in the API request.

## 7. Admin operations and audit

- [ ] Overview shows real counts/health or `Unknown`/`—`; no fabricated metrics.
- [ ] Upload batches show per-file status.
- [ ] Publishing queue separates editorial status from media-processing status.
- [ ] User actions require the right permission and confirmation.
- [ ] Sensitive actions include actor, target, timestamp, action, result, and reason where required.
- [ ] Audit logs redact credentials, tokens, and private content.
- [ ] Unimplemented modules are hidden or clearly unavailable.

## 8. Security and reliability

- [ ] Rate limits cover registration, login, password reset, search abuse, and upload session creation.
- [ ] SQL access is parameterized/ORM-safe.
- [ ] CORS is restricted to approved origins.
- [ ] Cookie/session settings are secure.
- [ ] CSRF protection is tested for cookie-authenticated mutations.
- [ ] Private R2 objects cannot be accessed through public URLs.
- [ ] CDN does not cache private/admin/user-specific responses.
- [ ] Worker and Container logs contain no secrets.
- [ ] Database backup can be restored in a drill.
- [ ] Failed queue jobs are visible and safely retryable.
- [ ] Staging deployment and rollback procedure are documented.

## 9. Performance

- [ ] Public pages have acceptable SSR response times under the agreed staging load.
- [ ] Reader uses responsive derivatives and lazy loading.
- [ ] Large chapters do not cause the browser to fetch all full-resolution pages immediately.
- [ ] Upload and PDF processing remain responsive while multiple jobs are queued.
- [ ] PostgreSQL query plans use expected indexes for catalog and progress queries.
- [ ] Load test documents the tested concurrency and observed limits; do not claim untested capacity.
