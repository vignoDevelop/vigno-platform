> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Search, Discovery, and Personal Library

## 1. Search scope

V1 search should cover:
- Localized series titles.
- Alternate titles.
- Creator names.
- Publisher names.
- Optional chapter labels where useful.
- Genres and tags as filters.

Search must return only content that is public and published.

## 2. Search implementation

Start with PostgreSQL full-text search and normalized lookup fields. Add trigram indexes for typo tolerance only where useful and benchmarked.

Do not add a dedicated search service before the product has demonstrated a need. If search later requires advanced relevance, synonyms, typo tolerance, or high-volume faceting, evaluate a dedicated search engine.

## 3. Language-aware search

- Search should consider the selected UI/content language.
- Search canonical and alternate titles.
- Avoid assuming that the user's interface language equals the work's original language.
- Return language metadata in results.
- Normalize case and Unicode consistently.
- Define how diacritics and transliteration are handled.

Transliteration and cross-script matching are product decisions that should be tested with actual target-language queries.

## 4. Filters

Potential V1 filters:
- Category.
- Genre.
- Language availability.
- Publication status (public-facing statuses only).
- Completion status.
- Release/update recency.
- Content rating, if product policy permits.

Do not expose internal editorial states such as draft, in-review, or processing to public users.

## 5. Sorting

Supported sort modes should be explicit and documented, for example:
- Recently updated.
- Recently published.
- Alphabetical.
- Popularity only if a trustworthy metric is defined.

Do not invent a popularity score without defining its data source and abuse controls.

## 6. Discovery pages

The design should support:
- Home/discovery.
- Category landing pages.
- Genre/tag landing pages.
- Search results.
- Recently updated.
- Recently added.
- Completed works.
- Featured selections managed by Admin.

A featured list must be editorially managed in V1 unless an algorithm is explicitly approved.

## 7. Personal library

A signed-in user can:
- Add a series.
- Remove a series.
- Set one reading status.
- View saved series.
- Filter by status.
- Continue reading.

Statuses:
- `reading`
- `completed`
- `plan_to_read`
- `on_hold`
- `dropped`

The server enforces one library record per user/series. Repeated add requests must be idempotent.

## 8. Reading history and progress

- Store progress per chapter edition.
- Provide a continue-reading view.
- Do not expose reading history publicly by default.
- Define whether completed chapters remain in history.
- Do not store detailed scroll telemetry beyond what is needed to resume reading.
- Respect account deletion and privacy policies.

## 9. Recommendations

Advanced personalized recommendations are deferred. V1 may use transparent editorial collections and simple deterministic sections. Do not label arbitrary sorting as AI recommendations.

## 10. SEO and public indexing

Public series and chapter pages should have:
- Stable canonical URLs.
- Localized metadata.
- Appropriate title and description.
- Open Graph/social preview metadata.
- Canonical/hreflang strategy where localized pages exist.
- Sitemap inclusion rules.
- No indexing for admin, account, private library, draft, or unpublished pages.

Do not index private or unpublished media URLs.

## 11. Analytics boundaries

Collect only analytics that support product operation and improvement. Define event names, retention, and privacy notice before implementation. Do not collect unnecessary fine-grained reading behavior.

## 12. V1 implementation baseline

Use PostgreSQL full-text search and indexed normalized fields first. Public search must exclude draft, review, processing, archived-private, and otherwise unpublished content. Public catalog pages should be SSR-rendered through Astro for crawlability; user-specific library and progress responses must never be publicly cached.
