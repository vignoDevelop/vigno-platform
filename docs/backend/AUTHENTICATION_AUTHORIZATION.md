> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Authentication and Authorization

## 1. Account model

One person has one VIGNO account. The same account may act as a reader and, if explicitly authorized, as a moderator or administrator.

Do not create separate reader/admin accounts by default. Do not expose a public role-selection field during signup.

## 2. Registration and login

Required flows:
- Email registration.
- Email verification.
- Login and logout.
- Password reset.
- Password change.
- Session listing and revocation.
- Account status enforcement.
- Account deletion request.
- Optional social identity linking if approved later.

Security requirements:
- Use a modern password hashing algorithm through a trusted implementation.
- Enforce reasonable password length and breached-password controls where available.
- Rate-limit login, registration, verification, and password reset.
- Use generic responses for account-recovery requests to reduce account enumeration.
- Never log passwords, reset tokens, access tokens, or session secrets.
- Verification and reset tokens must be random, short-lived, single-use, and stored hashed.
- Notify the account owner of security-sensitive changes.

## 3. Sessions

Prefer secure server-managed sessions for a browser-first application unless the selected architecture has a justified alternative.

Cookie requirements:
- `HttpOnly`
- `Secure` in production
- Appropriate `SameSite`
- Narrow path/domain scope
- Rotation after login and privilege changes
- Server-side revocation

Provide a session management page showing safe device/session summaries. Do not expose raw IP addresses or sensitive fingerprint data without a clear need.

## 4. Roles

Suggested initial roles:
- `user`
- `moderator`
- `content_manager`
- `admin`
- `super_admin`

Roles are bundles of permissions, not hard-coded UI identities. A user may hold more than one role.

## 5. Permission naming

Use resource-action keys, for example:
- `catalog.series.read`
- `catalog.series.create`
- `catalog.series.update`
- `catalog.series.archive`
- `catalog.chapter.create`
- `catalog.chapter.update`
- `catalog.chapter.review`
- `catalog.chapter.publish`
- `catalog.chapter.unpublish`
- `media.upload`
- `media.delete`
- `users.read`
- `users.suspend`
- `reports.read`
- `reports.resolve`
- `roles.assign`
- `settings.update`
- `audit.read`

Keep permission keys stable and documented.

## 6. Authorization enforcement

- Deny by default.
- Check permission in the application/service layer and, where useful, at the route boundary.
- Never rely on hidden buttons or frontend route guards.
- Verify resource-level access, not only broad role membership.
- Prevent privilege escalation through mass assignment.
- Do not accept `role`, `is_admin`, `owner_id`, or `published` from ordinary user update payloads.
- Log role grants, revocations, suspensions, and high-risk content actions.

## 7. Admin security

- Require MFA for privileged accounts before production launch if supported by the selected auth stack.
- Require recent re-authentication for high-risk actions such as role changes, account deletion, and critical settings.
- Use a separate admin route area and a clear visual indication of admin context.
- Consider IP/device risk signals, but do not use them as the sole security control.
- Keep a documented emergency access procedure with auditability.

## 8. Account states

Suggested states:
- `pending_verification`
- `active`
- `suspended`
- `deactivated`
- `deletion_pending`

Define allowed transitions and user-visible messaging. A suspended user must not regain access by merely refreshing a session.

## 9. Account deletion

Deletion must be a controlled workflow:
1. Confirm account ownership.
2. Explain consequences.
3. Revoke active sessions.
4. Apply the approved retention policy.
5. Delete or anonymize personal data where legally and operationally appropriate.
6. Preserve only records that must be retained for security, legal, or audit reasons.
7. Ensure library/progress data is deleted or anonymized according to policy.

The exact retention periods require legal/product approval; do not invent them in code.

## 10. Testing

Test:
- Guest cannot access user resources.
- User cannot access another user's library/progress.
- User cannot call admin endpoints.
- Moderator can perform only granted moderation actions.
- Content manager cannot assign roles unless explicitly permitted.
- Revoked sessions stop working.
- Suspended accounts cannot use existing sessions.
- Role changes are audited.
- Missing permission results in a consistent 403 response.

## 11. V1 implementation decision

Use Better Auth for credential/session lifecycle with PostgreSQL persistence, after validating its Cloudflare Workers compatibility in the first technical spike. VIGNO's own permission tables remain authoritative for admin authorization. Never infer permissions from a frontend role label.

Registration flow: create account -> send verification email -> verify single-use token -> allow protected account functions. Public catalog reading remains available without an account. Password reset responses must not disclose whether an account exists. Admin entry is a separate route with the same VIGNO visual identity as user login; there is no public admin registration.

MFA is required for privileged staff where the chosen auth configuration supports it. If the integration cannot enforce MFA, document the gap and do not claim MFA is active.


## 12. Email delivery dependency

Account verification and password reset use the provider-independent subsystem defined in `EMAIL_SYSTEM.md`. Auth use cases create an email intent through the application service; they must not call a vendor SDK. Provider integration is deferred, so production must not claim delivery or silently mark an unverified account as verified. Local development may use a mail sink. Production registration and password reset must be enabled only when the configured delivery path has passed end-to-end tests, unless the product owner explicitly approves a documented temporary policy.
