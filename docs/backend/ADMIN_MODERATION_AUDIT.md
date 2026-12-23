> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Admin, Moderation, and Audit

## 1. Admin application

The admin console is a privileged area of the same VIGNO account system. It is not a separate identity database.

The UI should be operationally clear and optimized for content management tasks, not styled as a second consumer product.

## 2. Admin sections

V1 admin navigation should include:
- Overview/dashboard.
- Series catalog.
- Chapters and editions.
- Media library and upload batches.
- Publishing queue/review.
- Users and roles.
- Reports.
- Genres, tags, and categories.
- Creators and publishers metadata.
- Rights metadata.
- Audit log.
- System settings (restricted).

Only show sections that the signed-in admin is authorized to use.

## 3. Dashboard

Useful operational metrics:
- Draft series count.
- Editions awaiting review.
- Media jobs processing/failed.
- Recently published chapters.
- Open reports.
- Recent administrative actions.

Avoid vanity metrics that do not support an operational decision.

## 4. Content management UX

Required capabilities:
- Search and filter catalog.
- Draft creation.
- Localized metadata editor.
- Volume/chapter ordering.
- Rights metadata entry.
- Individual and bulk upload.
- PDF ingestion status.
- Page preview and reorder.
- Replace page.
- Review checklist.
- Publish/unpublish/archive.
- Revision history.

Destructive actions require confirmation and clear consequences. High-risk actions should require a reason and create an audit event.

## 5. Moderation

Comments are not part of V1, so do not build comment moderation screens.

V1 moderation may cover:
- User reports about a series/chapter.
- Copyright or rights concerns.
- Inappropriate metadata or cover imagery.
- User account abuse.
- Spam or suspicious activity.

Report statuses:
- `open`
- `triaged`
- `in_review`
- `resolved`
- `rejected`
- `closed`

Exact workflow and report reason taxonomy should be finalized before implementation.

## 6. User administration

Authorized staff may:
- Search users.
- View limited account metadata.
- Suspend/reactivate accounts.
- Revoke sessions.
- Assign/revoke roles when permitted.
- Review account reports.

Never expose passwords, session tokens, reset tokens, or unnecessary personal data in admin views.

## 7. Audit events

Audit at minimum:
- Role grants/revocations.
- User suspension/reactivation.
- Series publication/unpublication/archive.
- Chapter edition publication/unpublication.
- Rights metadata review changes.
- Media replacement/deletion.
- System setting changes.
- Report resolution.
- Account deletion actions.

Audit record fields:
- Actor.
- Action.
- Target.
- Timestamp.
- Request/correlation ID.
- Safe before/after summary.
- Reason where required.

Audit logs must be append-only for normal application roles. Restrict access to audit data.

## 8. Review checklist

Before publishing a series:
- Required metadata present.
- Localizations checked.
- Category and genres correct.
- Cover is ready.
- Age rating and warnings reviewed.
- Rights metadata recorded and internally reviewed according to policy.
- Publication status approved.

Before publishing a chapter edition:
- Correct series and language.
- Correct chapter label and order.
- Page count correct.
- No missing pages.
- Page order previewed.
- All media assets ready.
- Reader direction/layout checked.
- Release date checked.
- Required permissions present.

## 9. Admin safety

- Deny by default.
- Use granular permissions.
- Require MFA for privileged accounts where supported.
- Re-authenticate for high-risk operations.
- Rate-limit sensitive actions.
- Log failed authorization attempts where useful.
- Prevent a user from granting themselves privileges.
- Protect against CSRF and session fixation.

## 10. V1 audit requirements

Audit at minimum: login/security events relevant to staff, role and permission changes, user suspension/reactivation, content create/edit/delete, source replacement, page reorder, publish/unpublish, bulk operations, and exports if enabled. Record actor, target, action, timestamp, result, request ID, and reason where required. Redact credentials, tokens, private source contents, and sensitive personal data.
