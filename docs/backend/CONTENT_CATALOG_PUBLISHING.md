> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Content Catalog and Publishing

## 1. Scope

V1 publishing is performed by authorized VIGNO staff only. Creator and publisher entities are catalog metadata and credits, not self-service publishing accounts.

## 2. Series metadata

Required or strongly recommended fields:
- Stable slug.
- Category.
- Canonical language.
- Localized title and description.
- Alternate titles.
- Cover asset.
- Publication status.
- Reading layout default.
- Reading direction.
- Genre and tags.
- Creator credits and roles.
- Publisher relationships.
- Age rating.
- Content warnings where applicable.
- First publication date and last publication date.
- Rights metadata.
- Internal notes, not publicly exposed.

Avoid forcing all metadata to be mandatory. Define required fields per publication category only when there is a real editorial need.

## 3. Chapter structure

A series may contain:
- Chapters.
- Issues.
- Episodes.
- Specials.
- One-shots.

Use a flexible chapter kind and display label. Do not assume all chapters are numbered with integers.

Volumes are optional. Chapter ordering must be explicit and stable.

## 4. Localization and editions

A series supports multiple metadata languages. Chapter metadata can also be localized.

Where translated artwork differs, create a language-specific chapter edition with its own page list. Do not overwrite the original language's pages when adding a translation.

The UI must let readers select an available language edition. If a requested language is unavailable, the product must define a clear fallback (for example, show available editions rather than silently mixing languages).

## 5. Rights metadata workflow

The admin form should capture:
- Rights holder claim.
- Source/acquisition method.
- Publisher/licensor.
- License claim or rights basis.
- Territory and dates where known.
- Internal evidence reference.
- Internal notes.
- Review status and reviewer.

Important distinction:
- `metadata recorded` means information was entered.
- `reviewed for publication` means an authorized internal reviewer completed the platform's process.
- Neither state should be described as a legal guarantee unless a separate legal process supports that claim.

A series should not be publishable until required rights metadata fields and internal editorial checks are complete. The exact required fields depend on the source type and must be approved by the product owner/legal reviewer.

## 6. Series workflow

1. Create draft series.
2. Add localized metadata.
3. Add category, genres, tags, and credits.
4. Add rights metadata.
5. Upload cover.
6. Validate required fields.
7. Submit for internal review.
8. Approve and publish.
9. Update, place on hiatus, complete, cancel, or archive as appropriate.

All state transitions must be explicit commands, not arbitrary status updates from a generic PATCH endpoint.

## 7. Chapter edition workflow

1. Create chapter.
2. Create language edition.
3. Upload individual pages, bulk image set, or PDF source.
4. Wait for media processing.
5. Review page count, order, dimensions, and previews.
6. Correct page sequence or replace invalid pages.
7. Validate metadata and rights readiness.
8. Submit for review.
9. Publish at once or schedule for a future time if scheduling is enabled.
10. Unpublish or archive with a reason when necessary.

A chapter edition must not publish while media processing is pending, failed, rejected, or incomplete.

## 8. Bulk upload

Support:
- Multiple image files.
- One PDF source.
- A batch containing supported image files, subject to a clear policy.
- Drag-and-drop.
- Upload progress.
- Per-file error reporting.
- Preview.
- Explicit ordering confirmation.
- Reordering before publication.
- Retry of failed files.

Filename sorting may be offered as a convenience, but the final order must be visible and confirmable. Natural sort should handle names such as `page-2` and `page-10` correctly. Do not rely on operating-system upload order.

## 9. Revision history

For important editorial changes, preserve:
- Who changed the record.
- When it changed.
- Which fields changed.
- Previous and new safe values.
- Reason, where required.

For page replacement, retain enough lineage to diagnose the change and restore a prior asset if policy permits. Do not keep deleted copyrighted content indefinitely without a retention rationale.

## 10. Publication safety

Before publish:
- Confirm all required localized fields.
- Confirm the selected edition language.
- Confirm page count and ordering.
- Confirm every page asset is ready.
- Confirm cover is ready.
- Confirm publication date/time rules.
- Confirm rights metadata review requirements.
- Confirm age rating/content warning requirements.
- Confirm actor has `catalog.chapter.publish`.

On publish:
- Commit state change transactionally.
- Write audit event.
- Emit `chapter.published` through a durable outbox.
- Invalidate relevant catalog/search/CDN caches.
- Notify subscribers only if notification preferences and product rules permit.

## 11. No V1 comments or ratings

Do not show comment counts, review sections, rating stars, or empty community widgets in the V1 UI. Do not add unused schema for these features. A later phase must define abuse controls, moderation, rating integrity, and privacy before implementation.

## 12. V1 publishing rule

A chapter edition is publishable only when required metadata is valid, every required page is ready, the edition has an explicit stable order, and the acting administrator has the publish permission. Media processing success is not editorial approval. Publishing and unpublishing are explicit audited commands.
