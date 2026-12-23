> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — API Contracts

## 1. API style

Recommended baseline: versioned REST API with JSON payloads and an OpenAPI specification.

Base path: `/api/v1`

Use consistent naming, pagination, filtering, validation, and error formats. API contracts must be independent of the UI framework.

## 2. General conventions

- JSON request and response bodies unless binary upload is explicitly required.
- UUIDs for entity identifiers.
- ISO 8601 timestamps in UTC.
- Explicit locale/language fields.
- Cursor pagination for large or frequently changing lists; offset pagination may be used for small admin tables.
- Maximum page size must be enforced server-side.
- Never trust user-supplied role, owner ID, publication state, storage key, or permission claims.
- Use idempotency keys for operations that may be retried, especially upload finalization and publication commands.
- Use request/correlation IDs for tracing.

## 3. Error envelope

Recommended shape:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "The request contains invalid fields.",
    "request_id": "opaque-request-id",
    "details": [
      {
        "field": "language_code",
        "code": "UNSUPPORTED_LANGUAGE",
        "message": "This language is not supported."
      }
    ]
  }
}
```

Do not return stack traces, SQL errors, object-storage credentials, or internal infrastructure details.

## 4. Public endpoints

### Catalog
- `GET /series`
- `GET /series/{seriesIdOrSlug}`
- `GET /series/{seriesId}/chapters`
- `GET /chapters/{chapterEditionId}`
- `GET /genres`
- `GET /categories`
- `GET /languages`

Public responses must include only published content and fields approved for public display.

### Search
- `GET /search?q=...`
- `GET /search/suggestions?q=...`

Search must enforce the same visibility rules as catalog endpoints.

## 5. Account endpoints

- `POST /auth/register`
- `POST /auth/login`
- `POST /auth/logout`
- `POST /auth/refresh` only if token-based auth is selected
- `POST /auth/verify-email`
- `POST /auth/forgot-password`
- `POST /auth/reset-password`
- `GET /me`
- `PATCH /me`
- `GET /me/sessions`
- `DELETE /me/sessions/{sessionId}`
- `DELETE /me` (account deletion request; policy-controlled)

Do not reveal whether an email address is registered in password-reset responses.

## 6. Library and progress

- `GET /me/library`
- `POST /me/library`
- `PATCH /me/library/{seriesId}`
- `DELETE /me/library/{seriesId}`
- `GET /me/reading-progress`
- `PUT /me/reading-progress/{chapterEditionId}`

Progress update example:

```json
{
  "last_page_index": 12,
  "vertical_position_ratio": null,
  "reader_mode": "page"
}
```

The server validates the position against the chapter edition's current page count. The client cannot submit another user's ID.

## 7. Admin catalog endpoints

- `POST /admin/series`
- `PATCH /admin/series/{seriesId}`
- `POST /admin/series/{seriesId}/translations`
- `POST /admin/series/{seriesId}/volumes`
- `POST /admin/series/{seriesId}/chapters`
- `PATCH /admin/chapters/{chapterId}`
- `POST /admin/chapter-editions`
- `POST /admin/chapter-editions/{editionId}/submit-review`
- `POST /admin/chapter-editions/{editionId}/publish`
- `POST /admin/chapter-editions/{editionId}/unpublish`
- `POST /admin/series/{seriesId}/archive`

Publishing and unpublishing must be command-style operations with explicit permission checks, precondition validation, and audit events.

## 8. Media upload endpoints

Preferred flow:
1. `POST /admin/media/upload-sessions`
2. Server validates requested upload metadata and creates a short-lived upload authorization.
3. Client uploads directly to private object storage using a signed URL or equivalent.
4. `POST /admin/media/upload-sessions/{sessionId}/complete`
5. Server verifies object existence, size, checksum, and detected file type.
6. Server queues processing.
7. `GET /admin/media/{assetId}` returns safe processing status.
8. `POST /admin/chapter-editions/{editionId}/pages` attaches ready page assets.
9. `PATCH /admin/chapter-editions/{editionId}/pages/reorder` changes order transactionally.

For bulk upload, create one batch session with per-file status and a stable client order. Never trust filenames as page order without explicit deterministic rules and preview confirmation.

## 9. Reports and admin endpoints

- `POST /reports`
- `GET /admin/reports`
- `PATCH /admin/reports/{reportId}`
- `GET /admin/audit-logs`
- `GET /admin/users`
- `PATCH /admin/users/{userId}/status`
- `POST /admin/users/{userId}/roles`
- `DELETE /admin/users/{userId}/roles/{roleId}`

Role changes require a dedicated permission and must be audited.

## 10. API security

- Authentication and authorization are separate checks.
- Every admin endpoint checks granular permissions.
- Enforce rate limits on authentication, search suggestions, reports, and upload-session creation.
- Validate request bodies with schemas.
- Restrict CORS to known application origins.
- Protect cookie-based auth against CSRF.
- Use secure, HttpOnly, SameSite cookies where applicable.
- Do not place long-lived secrets in browser code.
- Prevent IDOR by deriving ownership from authenticated identity and checking every target resource.
- Do not expose private storage keys in public API responses.

## 11. Cache behavior

- Public published catalog responses may be cached.
- User-specific library and progress responses must be private and non-shared.
- Admin responses must not be publicly cached.
- Publishing/unpublishing must invalidate affected catalog, search, and CDN cache entries.
- Cache keys must include locale and any relevant filter dimensions.

## 12. API documentation and compatibility

- Generate and maintain OpenAPI.
- Add examples for success and failure.
- Mark deprecated fields and endpoints before removal.
- Avoid breaking changes without versioning or a migration period.
- Contract tests must verify response shape and authorization behavior.

## 13. V1 API implementation baseline

All routes use `/api/v1`. The API Worker is implemented with Hono and TypeScript. Validate inputs with Zod, persist relational data through Drizzle/PostgreSQL, and return a request/correlation ID.

Minimum route groups:
- `GET /health/live`, `GET /health/ready`
- `GET /catalog/series`, `GET /catalog/series/{slug}`, `GET /catalog/series/{seriesId}/chapters`
- `GET /catalog/chapters/{chapterId}/editions`
- `GET /reader/editions/{editionId}/pages`
- `GET /search`
- `POST /auth/sign-up`, `POST /auth/sign-in`, `POST /auth/sign-out`, `POST /auth/verify-email`, `POST /auth/forgot-password`, `POST /auth/reset-password`
- `GET/PATCH /me`, `GET/POST/DELETE /me/library`, `GET/PUT /me/progress`
- `/admin/series`, `/admin/chapters`, `/admin/editions`, `/admin/media`, `/admin/upload-batches`, `/admin/publishing`, `/admin/users`, `/admin/roles`, `/admin/audit`
- `GET /admin/jobs` and retry/cancel commands only when the acting user has the relevant permission.

The exact request/response schemas must be documented in OpenAPI and tested. These route groups are a minimum contract map; do not implement a route until its authorization, validation, and response shape are specified. Admin commands must call domain services and create audit records.


## 14. Email-related API behavior

The auth API must support verification and reset flows independently of the selected email vendor:
- Request verification/resend with rate limits and generic responses.
- Consume a single-use verification token.
- Request password reset with a generic response that does not reveal account existence.
- Consume a single-use reset token.
- Return explicit safe states such as `verification_required`, `verified`, `delivery_unavailable`, or `token_expired` where appropriate.

Never return provider credentials, raw tokens in production responses, provider stack traces, or sensitive delivery payloads. Development-only verification links must be impossible to enable in production.
