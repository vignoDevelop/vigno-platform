> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Product Requirements

## 1. Product definition

VIGNO is a multi-category digital platform for reading visual storytelling. The platform must accommodate different publication traditions without forcing every title into one rigid structure.

Supported content families:
- Western comics and graphic novels.
- Manga.
- Manhwa and manhua.
- Webtoons and vertical-scroll comics.
- Independent and creator-owned visual works.

The system must distinguish a content category from its reading layout. A manga may be page-based; a webtoon is commonly vertical; a title must not be locked to a category-specific reader implementation.

## 2. Product principles

1. Reader experience is a first-class domain, not a generic image gallery.
2. Content metadata must be language-aware.
3. Source files and reader-ready derivatives must be separate.
4. Publishing permissions must be explicit and enforced server-side.
5. Admin publishing is the only V1 publishing route.
6. The platform must not claim legal rights merely because metadata was entered.
7. Free V1 must not contain fake payment flows, placeholder checkout, or simulated wallets.
8. Future features must be isolated behind clear domain boundaries, not prematurely implemented.
9. Accessibility, responsive behavior, and performance are baseline requirements.
10. Every important admin action must be traceable.

## 3. V1 user types

### 3.1 Guest
Can:
- Browse public catalog.
- View published series and chapter details.
- Search and filter public content.
- Read content that is publicly accessible.
- View creator/publisher credits and rights metadata that are approved for public display.

Cannot:
- Save reading progress across devices.
- Maintain a personal library.
- Access account settings or admin routes.

### 3.2 Registered user
Can:
- Do everything a guest can do.
- Maintain profile and preferences.
- Save series to a personal library.
- Maintain reading status and reading progress.
- Resume reading.
- Manage sessions and account security.
- Submit a content/report issue if this feature is enabled by the product owner.

Cannot:
- Publish content.
- Publish or upload chapters to the public catalog without an explicitly assigned administrative permission.
- Access admin APIs without a separately granted role and permission.

### 3.3 Moderator
Can only perform moderation actions explicitly granted by permissions, such as reviewing reports or hiding content temporarily. Moderator is not automatically a content publisher or system administrator.

### 3.4 Content Manager
Can manage catalog metadata, upload assets, prepare chapters, review processing results, and publish only when the relevant permission is granted.

### 3.5 Admin
Can manage users, catalog, publishing, moderation, and platform settings according to granted permissions.

### 3.6 Super Admin
Reserved for a very small trusted set of operators. Can manage role assignments and high-risk system settings. This role must not be granted through public signup.

## 4. Account model

VIGNO uses one account per person. A person does not create separate reader and admin identities. The same account can have multiple roles, but:
- Role assignment is controlled by authorized administrators.
- Permissions are evaluated on the server for every protected operation.
- UI visibility is not an authorization control.
- Privileged actions should require recent authentication; MFA is strongly recommended for privileged accounts.
- Admin interfaces must be clearly separated from public user experiences.

## 5. Multi-language content

A series may have:
- One or more available languages.
- A canonical/original language.
- Localized titles and descriptions.
- Localized chapter titles and summaries.
- Language-specific publication availability.
- Different page assets per language when the translated artwork itself differs.

Do not assume that every language version has identical chapter counts, page counts, or release dates. Model language editions explicitly where content differs.

The interface language and content language are separate preferences.

## 6. V1 functional requirements

### Catalog
- Create, edit, review, publish, unpublish, archive, and restore series.
- Support optional volumes.
- Support chapters/issues without requiring a volume.
- Support alternate titles and localized metadata.
- Support categories, genres, tags, creators, publishers, and credits.
- Support status, age classification, content warnings, release dates, and reading direction.
- Support rights metadata and internal review status.

### Reader
- Page-based reading.
- Vertical-scroll reading.
- RTL and LTR direction.
- Page ordering and page numbering.
- Desktop, tablet, and mobile layouts.
- Keyboard navigation where appropriate.
- Touch gestures must not be the only navigation method.
- Resume progress and restore last read position for signed-in users.
- Guests may read without persistent cross-device progress.

### Library
- Add/remove a series.
- Reading statuses: `reading`, `completed`, `plan_to_read`, `on_hold`, `dropped`.
- Update status.
- Continue reading.
- Store last-read chapter and page/position.
- Avoid exposing private library data publicly by default.

### Upload
- Upload one image/page.
- Upload multiple images/pages.
- Upload a PDF as a chapter source.
- Preview and reorder pages.
- Replace a page without silently changing unrelated page order.
- Track processing independently from publication.
- Reject unsupported, malformed, or unsafe files.
- Allow retry after recoverable processing failures.

### Search and discovery
- Search series by localized title and alternate title.
- Filter by category, genre, language, status, and publication state where appropriate.
- Sort by supported catalog fields.
- Never expose drafts or unpublished chapters in public results.

### Community
- Comments are explicitly excluded from V1.
- Ratings and reviews are deferred.
- Do not create comment or rating tables merely as unused placeholders.

### Commerce
- V1 is free.
- No checkout, wallet, payment, refund, subscription billing, or payout implementation.
- Content access must be mediated by an access/entitlement boundary so future paid access can be introduced without rewriting the reader.

## 7. Non-functional requirements

- Responsive and accessible user interface.
- Secure-by-default API.
- Consistent API error format.
- Database migrations must be reversible where practical.
- Background processing for expensive media work.
- Idempotent upload finalization and publication operations.
- Structured logs with correlation/request IDs.
- Monitoring for API errors, queue failures, and media processing latency.
- Automated backups and tested restoration.
- CDN caching for public reader assets.
- No secrets in source control.
- No direct public exposure of private source uploads.

## 8. Acceptance criteria

A V1 release is not acceptable unless:
- A guest can browse and read a published work.
- A registered user can maintain a library and resume reading.
- Admins can create and publish a series and chapters.
- Both individual and bulk upload workflows work.
- A PDF can be ingested and converted into ordered reader pages.
- Page-based and vertical reader modes work with the same chapter data.
- Multi-language metadata can be stored and selected.
- Unpublished content is not publicly accessible through guessed IDs or URLs.
- Unauthorized users cannot call admin endpoints successfully.
- Processing failures are visible and recoverable.
- Audit events exist for sensitive admin operations.
- Automated tests cover access control, publication visibility, page ordering, and progress persistence.


## 9. V1 launch behavior and future boundary

The site MUST allow guests to browse and read published public chapters. Account creation is optional for public reading; registration unlocks library, cross-device progress, and account settings. Email verification is required before protected account operations.

The first release is a working free reading platform. Premium, paid access, checkout, payment processing, refunds, wallet, and creator payouts are deferred. The domain may reserve a future entitlement boundary, but V1 authorization must not pretend that payment entitlements exist.
