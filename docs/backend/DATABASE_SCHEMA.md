> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Database Schema Specification

## 1. Database principles

- PostgreSQL is the recommended relational database.
- Use UUID primary keys for externally addressable domain entities.
- Use `timestamptz` for timestamps.
- Store timestamps in UTC; localize only in presentation.
- Use foreign keys and database constraints for integrity.
- Use explicit status columns with validated values (native enums or constrained text; choose one convention consistently).
- Use soft deletion only where restoration/audit requirements justify it.
- Do not use JSONB as a substitute for relational modeling.
- Store binary files in object storage, never as large database blobs.
- Avoid cascading deletion of published content or audit records.
- Add `created_at` and `updated_at` to mutable entities.
- Add `created_by`/`updated_by` where administrative traceability matters.

## 2. Identity tables

### `users`
- `id UUID PK`
- `email CITEXT UNIQUE NOT NULL` (or normalized email plus unique index)
- `email_verified_at TIMESTAMPTZ NULL`
- `username CITEXT UNIQUE NOT NULL`
- `display_name VARCHAR(80) NOT NULL`
- `avatar_asset_id UUID NULL`
- `bio VARCHAR(500) NULL`
- `account_status VARCHAR(24) NOT NULL DEFAULT 'active'`
- `preferred_ui_locale VARCHAR(16) NOT NULL`
- `preferred_content_language VARCHAR(16) NULL`
- `created_at`, `updated_at`
- `deleted_at TIMESTAMPTZ NULL`

Do not store plaintext passwords. If authentication is external, store provider subject identifiers in a separate identity table.

### `user_identities`
- `id UUID PK`
- `user_id UUID FK users`
- `provider VARCHAR(40) NOT NULL`
- `provider_subject VARCHAR(255) NOT NULL`
- `created_at`
- Unique `(provider, provider_subject)`

### `user_sessions`
If using application-managed sessions:
- `id UUID PK`
- `user_id UUID FK`
- `session_token_hash TEXT UNIQUE NOT NULL`
- `created_at`, `last_seen_at`, `expires_at`
- `revoked_at`
- `ip_hash` or minimized security metadata where justified
- `user_agent_summary VARCHAR(255) NULL`

Never store raw session tokens.

### `roles`
- `id UUID PK`
- `key VARCHAR(64) UNIQUE NOT NULL`
- `name VARCHAR(100) NOT NULL`
- `description TEXT NULL`
- `is_system BOOLEAN NOT NULL DEFAULT false`

### `permissions`
- `id UUID PK`
- `key VARCHAR(120) UNIQUE NOT NULL`
- `description TEXT NOT NULL`

### `role_permissions`
- `role_id UUID FK roles`
- `permission_id UUID FK permissions`
- Composite PK `(role_id, permission_id)`

### `user_roles`
- `user_id UUID FK users`
- `role_id UUID FK roles`
- `granted_by UUID FK users NULL`
- `granted_at TIMESTAMPTZ NOT NULL`
- `revoked_at TIMESTAMPTZ NULL`
- Composite key or partial unique index to prevent duplicate active assignment.

## 3. Catalog tables

### `series`
- `id UUID PK`
- `slug CITEXT UNIQUE NOT NULL`
- `category VARCHAR(32) NOT NULL` — e.g. `comic`, `manga`, `manhwa`, `manhua`, `webtoon`, `independent`
- `canonical_language VARCHAR(16) NOT NULL`
- `publication_status VARCHAR(24) NOT NULL`
- `reading_layout_default VARCHAR(24) NOT NULL` — `page`, `vertical`, `reader_choice`
- `reading_direction VARCHAR(8) NOT NULL` — `ltr`, `rtl`, `auto`
- `age_rating VARCHAR(32) NULL`
- `cover_asset_id UUID NULL`
- `first_published_at TIMESTAMPTZ NULL`
- `last_published_at TIMESTAMPTZ NULL`
- `is_featured BOOLEAN NOT NULL DEFAULT false`
- `created_by`, `updated_by`
- `created_at`, `updated_at`, `archived_at`

### `series_translations`
- `id UUID PK`
- `series_id UUID FK series`
- `language_code VARCHAR(16) NOT NULL`
- `title VARCHAR(240) NOT NULL`
- `description TEXT NULL`
- `short_description VARCHAR(500) NULL`
- `seo_title VARCHAR(240) NULL`
- `seo_description VARCHAR(320) NULL`
- `created_at`, `updated_at`
- Unique `(series_id, language_code)`

### `volumes`
- `id UUID PK`
- `series_id UUID FK series`
- `sort_order INTEGER NOT NULL`
- `volume_label VARCHAR(80) NULL`
- `created_at`, `updated_at`
- Unique `(series_id, sort_order)`

### `chapters`
Logical chapter identity:
- `id UUID PK`
- `series_id UUID FK series`
- `volume_id UUID FK volumes NULL`
- `sort_order NUMERIC(12,4) NOT NULL`
- `chapter_label VARCHAR(80) NULL`
- `chapter_kind VARCHAR(24) NOT NULL` — `chapter`, `issue`, `episode`, `special`, `one_shot`
- `created_at`, `updated_at`, `archived_at`

### `chapter_editions`
Language-specific reader edition:
- `id UUID PK`
- `chapter_id UUID FK chapters`
- `language_code VARCHAR(16) NOT NULL`
- `publication_status VARCHAR(24) NOT NULL`
- `processing_summary_status VARCHAR(24) NOT NULL`
- `title VARCHAR(240) NULL`
- `summary TEXT NULL`
- `reading_direction VARCHAR(8) NULL` — override series default if necessary
- `release_at TIMESTAMPTZ NULL`
- `published_at TIMESTAMPTZ NULL`
- `created_by`, `updated_by`
- `created_at`, `updated_at`
- Unique `(chapter_id, language_code)` unless multiple editions of one language are a confirmed requirement.

### `chapter_pages`
- `id UUID PK`
- `chapter_edition_id UUID FK chapter_editions`
- `media_asset_id UUID FK media_assets`
- `page_index INTEGER NOT NULL` (zero- or one-based; choose one convention globally)
- `display_label VARCHAR(40) NULL`
- `created_at`, `updated_at`
- Unique `(chapter_edition_id, page_index)`
- Check `page_index >= 0` if zero-based.

Use a transaction when reordering pages. A temporary offset or deferrable constraint may be needed to avoid transient uniqueness conflicts.

## 4. Media tables

### `media_assets`
- `id UUID PK`
- `owner_user_id UUID FK users NULL`
- `asset_kind VARCHAR(32) NOT NULL` — `source_image`, `source_pdf`, `page_image`, `thumbnail`, `avatar`, `cover`, `other`
- `source_asset_id UUID FK media_assets NULL` — derivative lineage
- `storage_provider VARCHAR(40) NOT NULL`
- `storage_bucket VARCHAR(120) NOT NULL`
- `storage_key TEXT UNIQUE NOT NULL`
- `original_filename VARCHAR(255) NULL` (untrusted display metadata)
- `mime_type VARCHAR(120) NOT NULL`
- `file_size_bytes BIGINT NOT NULL`
- `width INTEGER NULL`
- `height INTEGER NULL`
- `page_count INTEGER NULL`
- `checksum_sha256 CHAR(64) NOT NULL`
- `processing_status VARCHAR(24) NOT NULL`
- `visibility VARCHAR(16) NOT NULL` — `private`, `public`
- `created_at`, `updated_at`
- `deleted_at TIMESTAMPTZ NULL`

### `media_processing_jobs`
- `id UUID PK`
- `media_asset_id UUID FK media_assets`
- `job_type VARCHAR(40) NOT NULL`
- `status VARCHAR(24) NOT NULL`
- `attempt_count INTEGER NOT NULL DEFAULT 0`
- `max_attempts INTEGER NOT NULL`
- `started_at`, `completed_at`
- `last_error_code VARCHAR(80) NULL`
- `last_error_safe_message TEXT NULL`
- `created_at`, `updated_at`

Do not store raw stack traces or sensitive infrastructure details in user-visible errors.

## 5. Taxonomy and credits

### `genres`, `tags`
- `id UUID PK`
- `key CITEXT UNIQUE NOT NULL`
- `created_at`, `updated_at`

### `genre_translations`, `tag_translations`
- `id UUID PK`
- `genre_id` or `tag_id` FK
- `language_code VARCHAR(16) NOT NULL`
- `label VARCHAR(100) NOT NULL`
- Unique `(entity_id, language_code)`

### `series_genres`, `series_tags`
- Composite PK `(series_id, genre_id/tag_id)`

### `creators`
- `id UUID PK`
- `slug CITEXT UNIQUE NOT NULL`
- `display_name VARCHAR(180) NOT NULL`
- `bio TEXT NULL`
- `created_at`, `updated_at`

### `publishers`
- `id UUID PK`
- `slug CITEXT UNIQUE NOT NULL`
- `name VARCHAR(180) NOT NULL`
- `description TEXT NULL`
- `created_at`, `updated_at`

### `series_credits`
- `id UUID PK`
- `series_id UUID FK series`
- `creator_id UUID FK creators`
- `credit_role VARCHAR(64) NOT NULL`
- `sort_order INTEGER NOT NULL DEFAULT 0`

### `series_publishers`
- `series_id UUID FK series`
- `publisher_id UUID FK publishers`
- `relationship_type VARCHAR(40) NULL`
- Composite PK `(series_id, publisher_id)`

Creator and publisher records are catalog metadata in V1. They are not publishing accounts.

## 6. Rights metadata

### `content_rights_records`
- `id UUID PK`
- `series_id UUID FK series`
- `claimed_rights_holder VARCHAR(240) NULL`
- `source_type VARCHAR(80) NULL`
- `source_reference TEXT NULL`
- `license_claim VARCHAR(120) NULL`
- `territories TEXT[] NULL` or normalized territory table if querying becomes necessary
- `valid_from DATE NULL`
- `valid_until DATE NULL`
- `evidence_storage_key TEXT NULL` (private; never expose publicly by default)
- `internal_notes TEXT NULL`
- `review_status VARCHAR(24) NOT NULL DEFAULT 'unreviewed'`
- `reviewed_by UUID FK users NULL`
- `reviewed_at TIMESTAMPTZ NULL`
- `created_by UUID FK users`
- `created_at`, `updated_at`

`review_status` must not be named or displayed as legal certification. Suggested values: `unreviewed`, `needs_information`, `reviewed_for_publication`, `rejected`, `expired`. Product/legal review must define exact semantics.

## 7. Library and reading progress

### `library_items`
- `id UUID PK`
- `user_id UUID FK users`
- `series_id UUID FK series`
- `status VARCHAR(24) NOT NULL`
- `added_at TIMESTAMPTZ NOT NULL`
- `updated_at`
- Unique `(user_id, series_id)`

### `reading_progress`
- `id UUID PK`
- `user_id UUID FK users`
- `chapter_edition_id UUID FK chapter_editions`
- `last_page_index INTEGER NULL`
- `vertical_position_ratio NUMERIC(8,7) NULL`
- `last_read_at TIMESTAMPTZ NOT NULL`
- `completed_at TIMESTAMPTZ NULL`
- `updated_at`
- Unique `(user_id, chapter_edition_id)`

Do not store both page index and vertical position as authoritative simultaneously. Define the active position representation based on reader mode and reconcile on mode changes.

## 8. Notifications, reports, audit

### `notifications`
- `id UUID PK`
- `user_id UUID FK users`
- `type VARCHAR(80) NOT NULL`
- `payload JSONB NOT NULL` (strictly validated schema; no arbitrary HTML)
- `read_at TIMESTAMPTZ NULL`
- `created_at`

### `user_reports`
- `id UUID PK`
- `reporter_user_id UUID FK users NULL`
- `target_type VARCHAR(40) NOT NULL`
- `target_id UUID NOT NULL`
- `reason_code VARCHAR(64) NOT NULL`
- `details TEXT NULL`
- `status VARCHAR(24) NOT NULL`
- `assigned_to UUID FK users NULL`
- `resolved_at TIMESTAMPTZ NULL`
- `created_at`, `updated_at`

Polymorphic target references cannot use a normal FK. Validate target existence in the application and consider separate typed target columns if referential integrity is required.

### `audit_logs`
- `id UUID PK`
- `actor_user_id UUID FK users NULL`
- `action VARCHAR(120) NOT NULL`
- `target_type VARCHAR(64) NOT NULL`
- `target_id UUID NULL`
- `request_id VARCHAR(80) NULL`
- `ip_metadata_hash TEXT NULL`
- `before_summary JSONB NULL`
- `after_summary JSONB NULL`
- `created_at`

Audit logs should be append-only for application roles. Do not record passwords, tokens, private keys, or full sensitive payloads.

## 9. Indexes

At minimum:
- Unique indexes for normalized email, username, slug, provider subject.
- `series(publication_status, category)`.
- `series(first_published_at DESC)` where useful.
- `series_translations(language_code, title)`; add trigram/full-text indexes only after query design.
- `chapters(series_id, sort_order)`.
- `chapter_editions(chapter_id, language_code)`.
- `chapter_editions(publication_status, release_at)`.
- `chapter_pages(chapter_edition_id, page_index)`.
- `library_items(user_id, updated_at DESC)`.
- `reading_progress(user_id, last_read_at DESC)`.
- `media_assets(checksum_sha256)`.
- `media_processing_jobs(status, created_at)`.
- `notifications(user_id, read_at, created_at DESC)`.
- `audit_logs(target_type, target_id, created_at DESC)`.

Validate every index against actual query plans; avoid speculative indexes that slow writes unnecessarily.

## 10. Integrity and deletion rules

- Do not cascade-delete published series into permanent data loss.
- Archive catalog records by default.
- Deleting a user must follow a documented retention/anonymization policy.
- Media deletion must check all references and derivative lineage.
- A page cannot reference a failed or rejected asset when the chapter edition is published.
- A published edition must have at least one valid page unless a future content type explicitly permits text-only editions.
- Page order must be unique within an edition.
- A chapter's volume, if present, must belong to the same series.
- Validate language codes against a supported locale registry.

## 11. Migration requirements

- All schema changes use versioned migrations.
- Never edit a migration already applied to shared environments.
- Include backfill strategy for non-null columns added to populated tables.
- Use expand-and-contract for risky production changes.
- Test migrations against realistic data volume.
- Include rollback notes; some data transformations may not be fully reversible.

## 12. V1 schema clarifications

The canonical content relation is `chapters -> chapter_editions -> chapter_pages`. `chapter_pages` MUST reference `chapter_edition_id`, never a direct chapter foreign key. Keep unique `(chapter_edition_id, page_index)` and stable explicit ordering.

The schema MUST also support:
- Upload batches and per-file upload state, including original filename as display metadata only.
- Idempotent media processing jobs with attempt count, safe error code, and correlation ID.
- Email delivery records with provider message ID, type, status, and timestamps; never persist raw verification/reset secrets in delivery logs.
- Permission grants with grantor, timestamp, and optional reason.
- Audit events with actor, target, action, reason where required, and before/after snapshots with secrets redacted.
- Chapter revision history sufficient to identify changed metadata/pages and the administrator responsible.

Do not store image/PDF bytes in PostgreSQL. Store object keys and verified metadata only. Avoid storing signed URLs; generate them when needed.
