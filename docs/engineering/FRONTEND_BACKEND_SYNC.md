# VIGNO — Frontend/Backend Contract and Synchronization

## 1. Source of truth

Backend behavior is defined by `docs/backend/` specifications and the implemented API contract/OpenAPI document. Figma defines visual behavior. Frontend code must satisfy both without inventing a third contract.

## 2. Contract-first rule

Before a frontend and backend task proceed in parallel, agree on:

- HTTP method and `/api/v1` route.
- Request schema and response schema.
- Error envelope, status codes, and validation behavior.
- Authentication and permission requirements.
- Resource ownership and visibility rules.
- Pagination, sorting, filtering, and maximum page size.
- Locale, language, timezone, and date serialization.
- Cache policy and invalidation behavior.
- Idempotency keys and retry behavior.
- Database entities and migration dependency.
- Loading, empty, success, error, partial-failure, and forbidden states.

Record the contract in the backend specification and OpenAPI source. Generate or share TypeScript API types from the contract where practical. Do not manually maintain contradictory copies.

## 3. Type boundaries

- Do not expose Drizzle table types directly as public API response types.
- Use explicit request/response DTOs.
- Validate requests on the server even when the frontend validates them.
- Treat all client-supplied IDs, roles, status fields, storage keys, and ownership claims as untrusted.
- Do not put secrets or privileged data in client bundles.
- Use stable enum/status values from the API contract.

## 4. Error and state mapping

The frontend must map backend outcomes to explicit UI states:
- `400`/validation: field-level or form-level feedback.
- `401`: unauthenticated state and approved login flow.
- `403`: permission-denied state; do not assume hidden controls are sufficient.
- `404`: not found without leaking private resource existence.
- `409`: conflict/stale state with safe recovery.
- `429`: rate-limit feedback and retry timing where provided.
- `5xx`/network failure: retryable error where safe; never show fake success.

Use the exact error envelope from `API_CONTRACTS.md`; do not create a competing format.

## 5. Authentication and authorization

- The backend owns session validation and permission checks.
- The frontend may use session/permission data to render navigation and controls, but every mutation must be authorized again on the server.
- Never trust client-provided role names or permission arrays for access control.
- Admin login is a separate route but uses the same account identity model described in the backend specification.
- Avoid duplicate user/session state stores that conflict with Better Auth.

## 6. Cache and data privacy

- Public catalog/approved immutable media may be cached according to backend policy.
- Account, profile, library, progress, admin, upload-session, and unpublished-content responses must not be publicly cached.
- Do not store private content or credentials in browser storage without an approved design.
- Ensure cache invalidation follows publication/unpublication and media replacement workflows.

## 7. Localization and reader behavior

- Separate interface locale from content language.
- Preserve backend language/edition identifiers.
- Do not infer that translations share chapter counts or page counts.
- Respect per-series/per-edition reading direction and layout rules.
- Store timestamps in UTC; localize only for presentation.
- Test RTL and LTR flows.

## 8. Upload synchronization

- The API creates and authorizes upload sessions.
- The browser uploads directly to the scoped R2 target only as described by the API contract.
- The server verifies object existence, size, checksum, and file signature.
- The browser must not mark media as ready or published.
- Queue processing state and editorial publication state are separate.
- Retries must be idempotent and must preserve page order.

## 9. Contract changes

Any API/schema change that affects both sides requires:
1. Updated specification/OpenAPI.
2. Backend implementation and tests.
3. Frontend type and state updates.
4. Migration if required.
5. End-to-end verification.
6. Updated task handoff and session log.

Do not merge one side of a breaking contract change while the other side remains incompatible.
