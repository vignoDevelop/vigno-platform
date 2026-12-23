> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO Admin Control Center Specification

**Status:** Required product and architecture specification  
**Scope:** V1 foundation, with explicitly separated future capabilities  
**Primary concept:** A centralized operations and governance interface for the entire VIGNO platform.

## 1. Product Objective

The VIGNO Admin Control Center is the platform's central command environment. It must allow authorized staff to operate, configure, monitor, protect, and maintain the platform without routinely accessing the database, hosting console, or storage provider directly.

The Control Center is not merely a content CRUD interface. It is an administrative application with:
- A unified operational overview.
- Domain-specific management workspaces.
- Fine-grained authorization.
- Safe bulk and high-impact operations.
- Traceable administrative actions.
- System health and background-job visibility.
- Configuration governance and controlled emergency actions.

The interface must expose only capabilities supported by the backend and the acting administrator's permissions. A visible control is never proof of authorization; the server must enforce every permission.

## 2. Scope and Release Boundaries

### 2.1 V1 capabilities

V1 must provide:
- Dashboard and operational overview.
- Content, series, volume, chapter, page, translation, and publishing management.
- User account lookup and lifecycle management.
- Role and permission assignment for authorized administrators.
- Media asset and processing-job management.
- Moderation and report handling, including copyright/rights-related reports.
- Basic platform analytics and operational metrics.
- In-app and email notification template/configuration management, where supported.
- Global platform settings and feature flags.
- Security events and session management.
- Immutable or tamper-evident audit history.
- Service health, job queues, backup status, and maintenance controls.
- Administrative exports with permission checks and audit records.

V1 must respect confirmed product decisions:
- Publishing is performed by VIGNO administrators and authorized staff, not by self-service creator accounts.
- Reader comments/discussions are disabled.
- Rating/review functionality is deferred.
- Content may be uploaded as images or PDF; PDFs are processed into reader-compatible page assets.
- Multiple work languages are supported.
- Revenue and commerce are future scope; no operational wallet, checkout, payment, refund, or payout controls should appear as active V1 features.

### 2.2 Future capabilities

The architecture may reserve navigation or extension points for:
- Creator and publisher portals.
- Community and review management.
- Subscriptions, paid chapters, orders, payments, refunds, wallet, ledger, and creator payouts.
- Advanced recommendation controls.
- Advanced experimentation and feature rollout.
- Multi-region operations.

Future-only areas must be clearly marked as unavailable or omitted from V1. Do not display fake controls that imply an unimplemented feature works.

## 3. Information Architecture

Recommended primary navigation:

1. **Overview**
2. **Content**
   - Series
   - Volumes
   - Chapters / Issues
   - Translations
   - Genres and Tags
   - Creators and Credits
   - Publishers
   - Publishing Queue
   - Scheduled Releases
   - Content Revisions
   - Rights Metadata
3. **Users**
   - User Directory
   - User Details
   - Account Status
   - Sessions
   - Roles and Permissions
   - Administrative Staff
4. **Media**
   - Asset Library
   - Upload Jobs
   - PDF Processing
   - Failed Jobs
   - Storage Usage
   - Asset Integrity
5. **Moderation**
   - Reports
   - Copyright / Rights Reports
   - Review Queue
   - Decisions and Case History
   - Blocked / Restricted Content
6. **Analytics**
   - Platform Overview
   - Reading Activity
   - Content Performance
   - Search Analytics
   - User Growth and Retention
   - Operational Metrics
7. **Communications**
   - In-app Notifications
   - Email Templates
   - Delivery Logs
   - Announcement Management
8. **System**
   - General Settings
   - Feature Flags
   - Localization Settings
   - Reader Configuration
   - Upload Limits and Policies
   - Maintenance Mode
   - Integrations
9. **Security**
   - Security Overview
   - Login and Session Events
   - Admin Access
   - Permission Changes
   - Security Alerts
10. **Operations**
    - Service Health
    - Background Jobs
    - Queue Monitoring
    - Error Events
    - Backups
    - Data Exports
    - Maintenance Actions
11. **Audit Log**
12. **Help / Documentation**

Navigation must be permission-aware. A user without access to a module should not see its navigation entry, and direct URL access must still be denied by the backend.

## 4. Global Control Center Shell

Every admin page should share a consistent application shell:
- Persistent sidebar with collapsible groups.
- Top bar with global search, environment indicator, notifications, current admin identity, and account menu.
- Breadcrumbs showing the current location.
- Page title, concise description, and contextual primary action.
- Consistent filter, sorting, pagination, and table behavior.
- Clear loading, empty, error, partial-failure, and permission-denied states.
- Responsive behavior for laptop and tablet; complex data tables may use a documented compact layout on narrow screens.
- Keyboard navigation and visible focus indicators.
- Confirmation dialogs for destructive or high-impact actions.
- No reliance on color alone to communicate status.

The UI must visually distinguish production from staging/development environments. Destructive actions must be especially clear when operating in production.

## 5. Overview Dashboard

The dashboard should be configurable by permission and role. It should show operationally useful information, not decorative vanity metrics.

### 5.1 Core widgets
- Current platform status.
- Registered users and recent signups.
- Active users over selected time windows, if analytics collection is enabled.
- Published series and chapters.
- Drafts awaiting review.
- Scheduled publications.
- Uploads and media-processing jobs by state.
- Failed or stalled jobs.
- Recent reports and unresolved moderation cases.
- Recent administrative actions.
- Storage consumption and growth.
- API and application error rate.
- Database connectivity/health indicator.
- Email delivery health.
- Backup freshness and last successful backup.
- Security alerts requiring attention.

### 5.2 Dashboard behavior
- Date-range selector with explicit timezone.
- Role-specific widget visibility.
- Drill-down links from each metric to the relevant filtered workspace.
- Clear distinction between live operational data and delayed analytics.
- Display data freshness timestamps.
- Avoid exposing personal or sensitive user data in aggregate widgets.
- Do not claim a service is healthy if its health signal is unknown or stale.

## 6. Global Search and Quick Actions

### 6.1 Global search
Search across entities the administrator is authorized to view:
- Users by username, email, or internal ID.
- Series by title, alias, or internal ID.
- Chapters by title, number, or internal ID.
- Creators and publishers.
- Media assets by asset ID or original filename.
- Reports and audit events, subject to permission.

Search results must be grouped by entity type, permission-filtered, paginated or capped, and must not reveal hidden records through snippets or counts.

### 6.2 Quick actions
Examples:
- Create a series.
- Create a chapter.
- Open publishing queue.
- Review failed media jobs.
- Review pending reports.
- Open a user record.
- View system health.
- Enable maintenance mode.

Quick actions must call the same authorized application services as their full workspace equivalents. They must not bypass validation, audit, or workflow rules.

## 7. Content Control

The Content workspace must provide complete administrative lifecycle control over catalog records.

### 7.1 Supported operations
- Create, edit, preview, publish, unpublish, archive, and restore eligible records.
- Manage series metadata and localized titles/descriptions.
- Manage genres, tags, aliases, creators, publisher credits, and publication status.
- Manage volumes and chapter/issue ordering.
- Upload images individually or in batches.
- Upload PDF source files and inspect processing results.
- Reorder, replace, remove, and preview chapter pages.
- Review content before publication.
- Schedule publication and cancel or reschedule it.
- Inspect revision history and compare revisions.
- Record rights/license metadata and supporting evidence references.
- View content-related audit history.

### 7.2 Publishing workflow
Recommended state separation:

**Editorial state**
- Draft
- In Review
- Approved
- Published
- Unpublished
- Archived

**Processing state**
- Not Required
- Queued
- Processing
- Ready
- Failed
- Cancelled

Processing completion must not automatically imply editorial approval. Publication must be blocked when required validation fails, required pages are missing, or the acting user lacks the publish permission.

### 7.3 Bulk operations
Support carefully scoped bulk actions such as:
- Archive selected records.
- Change selected metadata values.
- Assign genres/tags.
- Schedule or unpublish eligible content.
- Retry eligible failed processing jobs.

Before execution, show the selected record count, exact action, expected impact, and any skipped records. For high-impact actions, require a second confirmation and an operation summary. Use idempotency keys and background jobs for large batches.

## 8. User and Staff Management

### 8.1 User directory
Provide filters for:
- Account status.
- Registration date.
- Email verification status.
- Role or permission group.
- Recent activity, where collected.
- Report or restriction status.

### 8.2 User detail view
Display only data necessary for administration:
- Account identifiers and profile fields.
- Account state and verification state.
- Assigned roles.
- Session list and relevant security events.
- Account creation and last relevant activity timestamps.
- Administrative action history.
- Reports or restrictions, where authorized.

### 8.3 Account lifecycle actions
Possible actions:
- Suspend or reinstate an account.
- Apply or remove a time-bounded restriction.
- Revoke sessions.
- Trigger a password-reset flow without exposing the password.
- Request email re-verification.
- Process an account deletion request under the privacy policy.

Every action must require the relevant permission and a reason where the action affects access or account status. The UI must explain whether an action is reversible and whether it notifies the user.

Administrators must never be able to view plaintext passwords, authentication secrets, recovery codes, or private tokens.

## 9. Roles and Permission Management

Use role-based access control with permission checks at the server-side application boundary. Roles are permission bundles, not hard-coded UI identities.

Suggested built-in roles:
- **Super Admin:** platform governance and emergency authority.
- **Admin:** broad platform administration, excluding explicitly restricted super-admin operations.
- **Content Manager:** catalog and publishing operations.
- **Moderator:** reports and moderation actions.
- **Analyst:** read-only analytics access.
- **Support:** narrowly scoped user-support access, without unrestricted access to sensitive account data.

The system should support custom roles where safe.

Example permission namespace:
- `dashboard.view`
- `content.series.read`
- `content.series.create`
- `content.series.update`
- `content.chapter.upload`
- `content.chapter.publish`
- `content.chapter.unpublish`
- `media.asset.read`
- `media.job.retry`
- `users.read`
- `users.suspend`
- `users.session.revoke`
- `roles.read`
- `roles.manage`
- `reports.read`
- `reports.resolve`
- `settings.read`
- `settings.update`
- `security.events.read`
- `audit.read`
- `operations.maintenance.enable`
- `operations.backup.read`
- `operations.export.create`

Permission design requirements:
- Deny by default.
- Enforce authorization on every API endpoint and background administrative command.
- Prevent privilege escalation through self-assignment.
- Restrict assignment of Super Admin permissions to an explicitly authorized process.
- Consider separation of duties for role changes and other high-risk operations.
- Log permission and role changes with actor, target, reason, timestamp, and before/after state.
- Invalidate or refresh authorization caches after permission changes.
- Avoid relying on hidden buttons as a security control.

## 10. Media and PDF Operations

The Media workspace must expose:
- Original uploaded asset metadata.
- Asset type, size, checksum, dimensions/page count where applicable.
- Processing state and processing attempts.
- Derived page assets and thumbnails.
- Storage location identifiers, without exposing credentials or private storage keys.
- Validation and conversion errors.
- Retry, cancel, or quarantine actions where safe.
- Orphaned asset detection and controlled cleanup.

PDF-specific admin tools:
- Display PDF processing status and page count.
- Preview rendered pages before publication.
- Detect encrypted, malformed, oversized, or unsupported PDFs.
- Report pages that failed to render.
- Allow an authorized manager to replace the source PDF or selected page assets.
- Preserve source-to-derived-asset relationships.
- Never serve untrusted original PDFs inline from the same privileged origin without appropriate content-type and isolation controls.

Asset deletion must check references. Prefer soft deletion or quarantine first; permanent deletion should be delayed, audited, and blocked while referenced by published content unless a deliberate replacement workflow is used.

## 11. Moderation and Rights Administration

Even with comments disabled in V1, the platform needs moderation for:
- User reports about content or accounts.
- Copyright and licensing complaints.
- Suspected impersonation or misleading metadata.
- Spam or abuse involving profiles or other enabled user-generated fields.
- Content safety and age-rating concerns.

A moderation case should include:
- Case ID and category.
- Reporter and target references, with privacy-aware display.
- Submission time and current state.
- Assigned reviewer.
- Evidence references.
- Internal notes with restricted visibility.
- Decision, reason, and timestamps.
- Appeal or follow-up state if the policy supports it.

Rights metadata in V1 is recorded as metadata and evidence references; it is not equivalent to independent legal verification. The UI must not label a work as legally verified unless a documented review process has actually established that status.

## 12. Analytics and Reporting

V1 analytics should focus on metrics the platform can collect reliably:
- Reading starts and completion/progress events.
- Series and chapter views.
- Search queries and zero-result searches.
- Library additions and reading-status changes.
- Registration and account activity.
- Content performance by time range.
- Reader errors and media delivery failures.

Requirements:
- Define each metric and its event source.
- Show timezone and date boundaries.
- Distinguish unique users from total events.
- Avoid presenting estimates as exact counts.
- Apply retention and privacy policies.
- Restrict row-level exports to authorized roles.
- Support CSV export only with permission, audit record, and reasonable limits.

Do not collect unnecessary sensitive data. Analytics must not become a covert user-surveillance feature.

## 13. Communications and Notifications

Authorized staff may:
- Inspect notification templates.
- Edit approved template content.
- Preview localized templates.
- Send test messages to controlled destinations.
- Inspect delivery state and provider errors.
- Create platform announcements if the feature is enabled.

Bulk messaging must require a dedicated permission, audience preview, rate limits, suppression/unsubscribe compliance where applicable, and a final confirmation. Delivery logs must avoid storing unnecessary message secrets or sensitive content.

## 14. System Configuration and Feature Flags

Provide typed, validated settings rather than an unrestricted key/value editor for critical configuration.

Potential settings:
- Platform name and public metadata.
- Supported languages and default locale.
- Reader defaults and allowed reading modes.
- Upload file types and size/page limits.
- Publication and scheduling policies.
- Maintenance banner and maintenance mode.
- Registration availability.
- Email notification switches.
- Feature flags.

Each setting should have:
- Stable key.
- Type and validation rules.
- Description and impact.
- Default value.
- Current value.
- Last modified by and timestamp.
- Change history.
- Whether restart/redeployment is required.

Secrets must not be editable or readable through ordinary settings screens. Manage secrets through the deployment secret manager or provider environment configuration.

Feature flags must support safe enable/disable, role or cohort targeting only if implemented, and audit history. Critical flags should have explicit impact descriptions.

## 15. Security Center

The Security workspace should include:
- Recent authentication failures and suspicious patterns.
- Administrative login events.
- Session inventory and revocation.
- Role and permission changes.
- Sensitive administrative actions.
- MFA status for privileged staff.
- Security alerts and their resolution state.

Privileged accounts should require MFA. Consider step-up authentication for high-risk actions such as changing roles, exporting sensitive data, or enabling emergency controls.

Never expose passwords, session tokens, API keys, OAuth secrets, backup credentials, or raw authentication factors.

## 16. Operations and System Health

The Operations workspace should provide read-only health visibility and narrowly controlled operational actions.

### 16.1 Health checks
- Application/API availability.
- Database connectivity and latency.
- Object storage connectivity.
- CDN or media delivery signal, where measurable.
- Background worker heartbeat.
- Queue depth and oldest job age.
- Email provider connectivity and delivery failures.
- Scheduled task status.
- Backup freshness and last successful completion.

Health states should include Healthy, Degraded, Unavailable, and Unknown. A failed health probe must not be hidden by a stale success indicator.

### 16.2 Background jobs
Show:
- Job type and safe identifier.
- Queue and state.
- Created/started/completed timestamps.
- Attempt count.
- Safe error summary.
- Related entity reference.
- Retry eligibility.

Retry and cancellation must be idempotent and permission-controlled. Do not expose stack traces or secrets to roles that do not need them.

### 16.3 Maintenance and emergency controls
Potential controls:
- Enable/disable maintenance mode.
- Pause new uploads.
- Pause publication processing.
- Disable a specific feature through a feature flag.
- Pause a failing job type.
- Revoke selected sessions.
- Display a platform-wide incident notice.

Every emergency action must show scope, impact, expiry or rollback path, and confirmation. Actions should be reversible where technically possible. Do not provide a generic one-click destructive control for the entire database or storage bucket.

### 16.4 Backups and exports
V1 may display backup status and links/identifiers from the infrastructure provider if an integration exists. Actual backup creation, restoration, and infrastructure-level recovery must not be simulated in the application.

Restoration is a high-risk operational procedure and should require a documented runbook, authorized operator, and out-of-band safeguards.

## 17. Audit Logging

Audit logging is a foundational requirement, not an optional feature.

Record at minimum:
- Actor identity and effective role/permissions.
- Action name.
- Target entity type and ID.
- Timestamp in UTC.
- Request/correlation ID.
- Outcome.
- Reason or ticket/reference when required.
- Before/after values for relevant fields, with sensitive values redacted.
- Source context such as admin interface or approved automation.

Audit records must be append-only from the application perspective. Ordinary administrators must not be able to edit or delete audit entries. Protect audit storage from routine application mutation and define retention policy.

Audit high-risk actions including:
- Role and permission changes.
- Account suspension and reinstatement.
- Content publication and removal.
- Rights decisions.
- Settings and feature-flag changes.
- Bulk operations.
- Data exports.
- Session revocation.
- Maintenance and emergency controls.

## 18. High-Risk Action Safety

Classify actions by impact:

**Low risk:** read-only views, ordinary filters, previews.

**Medium risk:** metadata edits, assigning tags, retrying a safe job.

**High risk:** publishing/unpublishing, suspending users, bulk updates, changing permissions, exporting personal data, enabling maintenance mode.

**Critical risk:** granting Super Admin, changing authentication/security policy, destructive data operations, restoring backups, permanent deletion of large asset sets.

Controls should scale with risk:
- Permission check.
- Clear impact summary.
- Reason field where appropriate.
- Confirmation step.
- Step-up authentication for critical actions.
- Idempotency and concurrency protection.
- Audit event.
- Result summary and partial-failure reporting.
- Rollback or compensating action when possible.

For operations affecting many records, provide a dry-run/preview where practical.

## 19. API and Backend Design Requirements

The Control Center must use the same domain services and business rules as public application workflows. Avoid a separate admin-only implementation that duplicates catalog or publishing logic.

Backend requirements:
- Dedicated admin API namespace or clearly separated admin routes.
- Central authorization policy service.
- Typed request/response contracts.
- Pagination, filtering, sorting, and bounded query limits.
- Rate limits for sensitive and expensive endpoints.
- Idempotency for bulk and retry operations.
- Optimistic concurrency or version checks for conflicting edits.
- Background execution for large operations.
- Correlation IDs across API, job, and audit records.
- Consistent error codes and safe error messages.
- Explicit transaction boundaries for multi-record changes.

Admin APIs must never trust client-provided role names, user IDs, ownership claims, or permission flags without server-side validation.

## 20. Admin Data Model Additions

The database design should account for at least these entities or equivalent structures:

- `admin_roles`
- `permissions`
- `role_permissions`
- `user_roles` (or a unified role assignment table)
- `admin_audit_logs`
- `admin_action_reasons` where normalized reasons are useful
- `moderation_cases`
- `moderation_case_events`
- `system_settings`
- `system_setting_revisions`
- `feature_flags`
- `background_jobs` or a job-provider reference model
- `admin_announcements` if announcements are enabled
- `data_export_jobs`
- `security_events`
- `admin_saved_views` only if saved filters are included

Do not create a second user identity table for administrators. VIGNO uses one account identity model with role-based permissions. Administrative capabilities are assigned to selected accounts.

Some operational state belongs in infrastructure providers rather than PostgreSQL. The database should store safe references and status snapshots, not pretend to own external infrastructure state.

## 21. UI/UX Quality Requirements

The Control Center should feel like a professional operations console:
- Dense but readable information layout.
- Strong information hierarchy.
- Consistent tables, filters, status chips, and detail panels.
- Fast navigation and keyboard-friendly workflows.
- Clear destructive-action styling without excessive alarm colors.
- Persistent context for filters and selected entities where appropriate.
- Useful empty states that explain the next action.
- No fake data in production UI.
- No decorative charts without a defined metric.
- Accessible contrast, labels, focus, and screen-reader semantics.
- Responsive layouts with intentional behavior rather than simply shrinking desktop tables.

Recommended visual direction: Dark Editorial foundation with a complete Light theme. Use neutral surfaces for most of the interface, one primary accent, and semantic colors only for real statuses and warnings. The admin interface may be more information-dense than the public reader experience while retaining VIGNO's visual identity.

## 22. Acceptance Criteria

The Admin Control Center is not ready for release unless:
1. Every V1 module has a documented route, permission set, and API contract.
2. Every administrative mutation is authorized server-side.
3. High-risk actions have confirmation and audit coverage.
4. Role changes cannot be used for privilege escalation.
5. Content publishing follows the defined editorial and processing states.
6. Image and PDF jobs expose actionable status and safe error information.
7. Bulk operations report successes, failures, and skipped records.
8. User account actions respect privacy and deletion policies.
9. System health clearly distinguishes unknown from healthy.
10. Settings are typed, validated, and versioned.
11. Audit records cannot be changed through ordinary admin interfaces.
12. The interface includes loading, empty, error, partial-success, and denied states.
13. Future commerce and comments features are not falsely represented as active V1 functionality.
14. Admin actions are tested for authorization, concurrency, idempotency, and audit behavior.
15. A documented operational runbook exists for critical actions.

## 23. Open Implementation Decisions

The following must be selected during technical design, not guessed by the UI agent:
- Whether admin routes live under `/admin` in the same web app or a separately deployed admin frontend.
- Exact API framework and route conventions.
- Audit storage strategy and retention period.
- MFA provider and step-up authentication mechanism.
- Health-check integrations for hosting, database, storage, CDN, and email.
- Whether announcements and data exports are included in the first V1 release.
- Which analytics events are collected and their retention periods.
- Which critical actions require dual approval.

The UI agent must surface these decisions and must not invent provider integrations or claim infrastructure control that the backend cannot perform.

## 24. V1 backend capability matrix

The admin must be a working client of the Hono API, not a static dashboard mockup. V1 release-critical modules are:
- Overview using real health/job/catalog counts only; unknown values remain `Unknown` or `—`.
- Catalog and series management.
- Chapter/edition management and localized metadata.
- Media library, upload batches, PDF processing, page preview and ordering.
- Publishing review, publish/unpublish.
- User directory and limited account actions.
- Roles/permissions for authorized administrators.
- Audit log.
- Basic settings limited to implemented feature flags and upload policy.

Advanced exports, campaign messaging, complex analytics, infrastructure control, and provider-specific operations are deferred unless the backend integration is implemented and tested. A UI control without a real authorized API operation must be hidden or explicitly disabled with a reason.

Admin login is a separate route and access boundary, but must visually match the normal VIGNO login system. No public admin signup.
