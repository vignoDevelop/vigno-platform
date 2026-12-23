> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — Reader and Media Pipeline

## 1. Reader goals

The Reader is a shared rendering system for all supported content categories. It must support:
- Page-based reading.
- Vertical-scroll reading.
- RTL and LTR reading direction.
- Language editions.
- Responsive desktop, tablet, and mobile layouts.
- Reading progress persistence.
- Lazy loading and efficient image delivery.
- Clear loading, error, and retry states.

The reader mode is a presentation choice. It must not change the underlying chapter/page domain model.

## 2. Page-based mode

Requirements:
- Display one page or a deliberate spread where the product design supports it.
- Provide previous/next navigation.
- Respect reading direction.
- Show progress such as page number and total pages.
- Support keyboard navigation on desktop.
- Support accessible controls for touch devices.
- Avoid forcing spreads on narrow screens.
- Preload a small number of adjacent pages, not the entire chapter.

Do not assume two-page spreads are always correct. Manga, comic issues, covers, and chapter-opening pages may require different behavior.

## 3. Vertical-scroll mode

Requirements:
- Display ordered pages in a continuous vertical flow.
- Lazy-load images near the viewport.
- Preserve stable page aspect ratio to reduce layout shift.
- Avoid loading all full-resolution assets immediately.
- Save approximate reading position safely.
- Restore position after navigation where possible.
- Provide an accessible fallback and loading state.

## 4. Reading direction

Supported values:
- `ltr`
- `rtl`
- `auto`

`auto` should resolve from series/edition metadata, not browser locale alone. Reading direction affects navigation order and controls; it does not mean text inside images is transformed.

## 5. Media source types

V1 upload inputs:
- JPEG/JPG
- PNG
- WebP
- AVIF if the processing stack supports it reliably
- PDF

SVG should not be accepted as arbitrary reader page input unless a separate sanitization policy is approved. Animated formats should be excluded from page uploads in V1 unless there is a product requirement.

## 6. Image upload pipeline

1. Admin requests upload session.
2. API checks permission, file count, declared size, and allowed extension.
3. Server creates private, short-lived upload destination.
4. Client uploads source file.
5. Server verifies object existence and actual byte size.
6. Server detects file type from bytes; do not trust filename or client MIME.
7. Server computes checksum.
8. Server validates image dimensions and decoding.
9. Server queues processing.
10. Worker creates required derivatives.
11. Worker stores derivatives and verifies them.
12. Database marks asset `ready` only after successful verification.
13. Admin previews and attaches assets to edition pages.

Use random storage keys, not user-supplied filenames. Keep source uploads private.

## 7. PDF ingestion strategy

### Recommended approach

Accept PDF as an upload source, but do not make direct PDF rendering the primary Reader implementation.

Convert each PDF page into a normalized page image during background processing. The Reader then displays all pages through the same page-image pipeline used for ordinary image uploads.

Benefits:
- One rendering implementation for images and PDFs.
- Consistent behavior across desktop and mobile browsers.
- Same lazy loading, CDN, responsive variants, and progress model.
- Predictable page order.
- Easier integration with vertical-scroll mode.
- Less dependency on browser-specific PDF behavior.

### Is PDF support excessively difficult?

No. Basic PDF page extraction/rasterization is achievable with mature server-side tools. The difficult part is building a safe, reliable ingestion pipeline around untrusted documents, high page counts, large dimensions, memory usage, timeouts, corrupted files, and retry behavior. It is a moderate media-processing feature, not a reason to reject PDF support.

### PDF processing workflow

1. Upload PDF to private quarantine/source storage.
2. Verify file signature and PDF parser compatibility.
3. Enforce file-size, page-count, page-dimension, and processing-time limits.
4. Reject encrypted/password-protected PDFs in V1 unless a controlled password workflow is explicitly designed.
5. Inspect metadata and reject unsupported/invalid documents.
6. Process in an isolated worker with CPU, memory, and time limits.
7. Render pages at a defined resolution/DPI policy.
8. Normalize orientation and color profile where practical.
9. Encode page images into the selected delivery formats.
10. Generate thumbnails and responsive variants.
11. Preserve page order.
12. Record source-to-derivative lineage.
13. Verify every output.
14. Mark the source job successful only when all required pages are ready.
15. Expose a preview to the admin for ordering and quality review.

### PDF policy decisions required before production

- Maximum source file size.
- Maximum page count.
- Maximum rendered page dimensions.
- Target render resolution/DPI.
- Whether blank pages are preserved.
- Whether the original PDF is retained and for how long.
- Whether text extraction/search is required.
- Whether password-protected PDFs are rejected.
- Whether mixed-size pages are allowed.

These values must be chosen from hosting limits and performance tests, not guessed.

### Direct PDF viewing

A native/browser PDF viewer or PDF.js-based viewer can be considered later for downloadable documents or special cases. It should not be the default comic reader path because it complicates consistent mobile UX, vertical scrolling, page-level progress, image optimization, and CDN behavior.

## 8. Derivative strategy

Potential derivatives:
- Thumbnail.
- Reader display size.
- High-resolution display size.
- Optional original source.

Use modern formats where supported and maintain a fallback strategy. Select quality and maximum dimensions through visual testing; do not upscale small sources.

Store metadata:
- Width and height.
- Format.
- Byte size.
- Checksum.
- Source asset ID.
- Processing version.
- Creation timestamp.

## 9. Storage layout

Use opaque keys such as:
`media/{asset-id}/source`
`media/{asset-id}/derivatives/{variant}.{format}`

Do not expose bucket credentials or allow users to choose arbitrary storage paths.

Public published derivatives may be delivered through CDN. Private source files, evidence files, and unpublished assets must remain private.

## 10. CDN and cache invalidation

- Cache immutable derivative URLs for long periods when URLs are versioned.
- Use versioned asset paths or content hashes.
- Unpublishing must prevent future authorized access even if an old URL exists; private or signed delivery may be needed for restricted assets.
- Do not rely on cache purge as the only access-control mechanism.
- Avoid publicly caching API responses that contain user-specific progress.

## 11. Upload and processing failure handling

Expose safe, actionable states:
- Upload failed.
- Unsupported format.
- File too large.
- Corrupt file.
- Processing failed.
- Some pages failed.
- Ready for review.

Store internal error codes and retry metadata. Avoid exposing stack traces or parser internals.

## 12. Security controls

- Validate file signatures, not just extensions.
- Process in isolated workers.
- Set CPU, memory, file-count, page-count, and timeout limits.
- Keep dependencies patched.
- Prevent path traversal and archive extraction attacks.
- Do not execute embedded scripts or active content.
- Do not serve untrusted originals inline from the application origin.
- Apply malware scanning where feasible and proportionate.
- Rate-limit upload-session creation.
- Require explicit permission for upload, replacement, and deletion.

## 13. Reading progress

Persist:
- User.
- Chapter edition.
- Page index or vertical position.
- Last-read timestamp.
- Completion state if supported.

Use debounced updates and avoid sending a request for every scroll event. Validate progress server-side. If pages are reordered or removed, reconcile stale progress safely.

## 14. Performance acceptance

Test:
- Large chapters.
- Slow networks.
- Long vertical pages.
- Mixed page dimensions.
- Mobile memory limits.
- PDF with many pages.
- Failed derivative generation.
- CDN cache hit/miss behavior.
- Resume after refresh and device change.

## 15. Cloudflare processing implementation

R2 stores source and derivative objects. The API creates scoped upload sessions; the browser transfers large files directly to R2. Cloudflare Queues dispatch durable processing jobs. A Cloudflare Container runs the PDF/image processing binary stack with explicit CPU, memory, disk, page-count, and time limits. The orchestration Worker records job state in PostgreSQL.

Never rasterize a large PDF synchronously in an API request or a normal request Worker. Container output is not trusted until every page is validated and written to R2. Partial failures must be visible and safely retryable.
