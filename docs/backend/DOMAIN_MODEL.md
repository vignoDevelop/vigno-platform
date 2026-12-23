> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Domain Model

## 1. Core aggregate structure

```mermaid
erDiagram
    USER ||--o{ USER_ROLE : has
    ROLE ||--o{ USER_ROLE : assigned
    ROLE ||--o{ ROLE_PERMISSION : grants
    PERMISSION ||--o{ ROLE_PERMISSION : included
    SERIES ||--o{ SERIES_TRANSLATION : has
    SERIES ||--o{ VOLUME : groups
    SERIES ||--o{ CHAPTER : contains
    VOLUME ||--o{ CHAPTER : groups
    CHAPTER ||--o{ CHAPTER_EDITION : has
    CHAPTER_EDITION ||--o{ CHAPTER_PAGE : displays
    MEDIA_ASSET ||--o{ CHAPTER_PAGE : supplies
    SERIES ||--o{ SERIES_GENRE : classified
    GENRE ||--o{ SERIES_GENRE : used
    SERIES ||--o{ SERIES_TAG : tagged
    TAG ||--o{ SERIES_TAG : used
    SERIES ||--o{ SERIES_CREDIT : credited
    CREATOR ||--o{ SERIES_CREDIT : receives
    USER ||--o{ LIBRARY_ITEM : owns
    SERIES ||--o{ LIBRARY_ITEM : saved
    USER ||--o{ READING_PROGRESS : tracks
    CHAPTER ||--o{ READING_PROGRESS : position
```

## 2. User and authorization concepts

### User
Represents one human account. Public profile fields and private account fields must be separated logically and protected by authorization.

### Role
A named group of permissions, such as `moderator`, `content_manager`, or `admin`.

### Permission
A specific action such as `content.chapter.publish`.

### UserRole
Join record assigning a role to a user. Role assignments must include who granted them and when.

A role name is not sufficient authorization by itself. Every privileged endpoint must verify the required permission.

## 3. Catalog concepts

### Series
The top-level work. It contains stable identity, category, canonical language, publication status, reading defaults, age classification, and relationships to genres, tags, creators, publishers, and rights records.

### SeriesTranslation
A localized representation of user-facing series metadata. Do not duplicate the whole Series row for each language.

### Volume
Optional grouping. A series may have no volumes. Chapters may belong directly to the series or to a volume.

### Chapter
A readable publication unit. It may represent a manga chapter, a comic issue, a webtoon episode, or another equivalent unit.

### ChapterTranslation
Localized chapter title/summary. Chapter page assets may be language-specific if translated lettering changes the artwork.

### ChapterPage
An ordered display entry. It references a media asset and stores the sequence position. It is not the binary file itself.

### MediaAsset
A logical record for a source or derivative file. A PDF source may produce many page derivatives. One uploaded image may produce several responsive variants.

## 4. Flexible publication structure

Do not require every Series to have a Volume. Do not require every Chapter to have a Volume. Do not hard-code a fixed chapter numbering scheme.

Use:
- `series_id` as required parent for a chapter.
- `volume_id` as nullable.
- `sort_order` as a stable ordering field.
- Optional display labels such as `chapter_number_label` and `issue_number_label`.
- A unique constraint appropriate to the chosen ordering model, not an assumption that all labels are numeric.

## 5. Multi-language model

A Series has a canonical/original language and one or more localized metadata rows.

A Chapter has a language edition or translation relationship. There are two valid patterns:
1. **Metadata-only localization:** same chapter pages, different title/summary.
2. **Distinct visual edition:** different page assets for a translated edition.

Recommended model: introduce a `chapter_editions` concept if visual pages can differ by language. A Chapter is the logical publication unit; an Edition represents the language-specific reader content. This prevents a single page list from being incorrectly shared across translated artwork.

Suggested hierarchy:
- Series
- Series translations
- Chapter
- Chapter editions (language, publication state, release date)
- Edition pages
- Media assets

If V1 launches with metadata-only localization, the schema should still avoid making later edition support impossible. The exact edition model is specified in `DATABASE_SCHEMA.md`.

## 6. Rights metadata

Rights information is metadata, not a verified license service.

Record:
- Source or acquisition channel.
- Claimed rights holder.
- Publisher or licensor, if applicable.
- License type/claim.
- Territory, if supplied.
- Start/end dates, if supplied.
- Evidence reference or internal note.
- Internal review state.
- Reviewer and review timestamp.

Never display a “verified” legal badge merely because fields are populated. Public display must be explicitly configured and reviewed. Admin publication approval is a separate workflow from legal verification.

## 7. Publication and processing states

Publication state and media processing state must be independent.

Series publication states:
- `draft`
- `in_review`
- `published`
- `hiatus`
- `completed`
- `cancelled`
- `archived`

Chapter edition publication states:
- `draft`
- `in_review`
- `ready`
- `published`
- `unpublished`
- `archived`

Media processing states:
- `pending`
- `uploading`
- `queued`
- `processing`
- `ready`
- `failed`
- `rejected`

A chapter must not become publicly readable until the edition is publishable and every required page asset is ready.

## 8. User library and progress

Library item:
- One user saves one series.
- One current status per user/series.
- Optional user note can be considered later; do not expose it publicly.
- Unique constraint on `(user_id, series_id)`.

Reading progress:
- User, chapter edition, last page or vertical position, last read timestamp.
- Unique constraint on `(user_id, chapter_edition_id)`.
- Progress must be validated against current page count.
- A page reorder or replacement must not leave progress pointing to a nonexistent page.

## 9. Explicitly excluded domain concepts in V1

Do not create active V1 domain workflows for:
- Comments.
- Ratings/reviews.
- Cart.
- Orders.
- Payment methods.
- Payment transactions.
- Wallet.
- Ledger.
- Subscription billing.
- Refunds.
- Creator payouts.
- Creator self-service publishing.

Future commerce should use an access/entitlement policy boundary and a separately designed financial domain.


## 10. Canonical edition/page relationship

A `Chapter` is a logical publication unit. A `ChapterEdition` is a language-specific readable edition and owns the ordered `ChapterPage` records. The canonical relationship is:

`Series -> Chapter -> ChapterEdition -> ChapterPage -> MediaAsset`

A chapter may have multiple language editions. A page must belong to exactly one chapter edition. Reading progress is keyed by `(user_id, chapter_edition_id)`. Never attach pages directly to `Chapter`; doing so would mix translated artwork and break edition isolation.
