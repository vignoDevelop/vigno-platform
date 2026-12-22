# VIGNO — System Architecture

## 1. Architectural style

Use a **Modular Monolith** for V1.

A modular monolith is one deployable application with explicit internal domain boundaries. It avoids early microservice complexity while keeping modules separable if future scale justifies extraction.

Do not create distributed services for every domain. Do not allow arbitrary cross-module database writes. Modules should expose application services or well-defined interfaces.

## 2. Logical architecture

```mermaid
flowchart TB
    Client[Web Client / Reader / Admin]
    CDN[CDN and Image Delivery]
    API[API / Application Layer]
    Auth[Identity and Access]
    Catalog[Catalog and Publishing]
    Reader[Reader and Progress]
    Library[Personal Library]
    Search[Search and Discovery]
    Media[Media Management]
    Admin[Administration and Audit]
    Notify[Notifications]
    DB[(PostgreSQL)]
    Object[(Object Storage)]
    Queue[Background Job Queue]
    Worker[Media / Email Workers]

    Client --> CDN
    Client --> API
    API --> Auth
    API --> Catalog
    API --> Reader
    API --> Library
    API --> Search
    API --> Media
    API --> Admin
    API --> Notify
    Auth --> DB
    Catalog --> DB
    Reader --> DB
    Library --> DB
    Search --> DB
    Media --> DB
    Admin --> DB
    Media --> Object
    Media --> Queue
    Queue --> Worker
    Worker --> Object
    Worker --> DB
    CDN --> Object
```

## 3. Proposed technology direction

These are recommendations, not immutable product decisions. Select the final stack after validating repository constraints, deployment costs, developer capability, and operational requirements.

| Concern | Recommended baseline | Notes |
|---|---|---|
| Web application | TypeScript web framework with server rendering | Next.js is a candidate; keep domain logic out of UI components |
| API | One primary backend API | FastAPI or TypeScript backend are candidates; do not run two competing business APIs without a concrete reason |
| Database | PostgreSQL | Relational integrity, transactions, indexes, JSONB only for genuinely flexible metadata |
| Object storage | S3-compatible object storage | Store originals and derivatives separately |
| CDN | CDN in front of public derivatives | Private originals must not become public through predictable URLs |
| Queue | Managed queue or database-backed job queue initially | Choose based on hosting and workload |
| Cache | Redis only when measured need exists | Do not add Redis as a default dependency |
| Search | PostgreSQL full-text search initially | External search engine only when relevance/scale requires it |
| Authentication | Secure session-based auth or trusted auth provider | Keep account and authorization model under VIGNO control |
| Observability | Structured logs, metrics, error tracking | Avoid logging secrets or sensitive content |

## 4. Module boundaries

### Identity and Access
Owns users, credentials or identity-provider mapping, sessions, role assignments, permissions, and account lifecycle.

### Profiles
Owns public profile fields and private user preferences. Does not own authentication credentials.

### Catalog
Owns series, localized metadata, volumes, chapters, genres, tags, creators, publishers, credits, and publication metadata.

### Publishing
Owns editorial workflow and publication transitions. It coordinates Catalog and Media but does not directly manipulate storage internals.

### Media
Owns upload sessions, source files, generated derivatives, processing jobs, validation, and storage references.

### Reader
Owns reader configuration, chapter page ordering, access checks, and reading progress.

### Library
Owns user-to-series relationships and reading statuses.

### Discovery
Owns public search queries, filters, and discovery ranking.

### Notifications
Owns notification preferences and delivery records. It reacts to domain events.

### Administration
Owns administrative workflows, audit views, system configuration, and privileged operations.

### Access Policy
A small boundary that answers whether a user may access a published resource. V1 policy is based on publication state and public availability. Future subscription or purchase rules must be added here, not scattered across reader queries.

## 5. Dependency rules

- UI calls application/API contracts; it must not query production database tables directly.
- Catalog may reference Media asset identifiers but must not manipulate object storage.
- Reader checks Access Policy before returning chapter content.
- Library references user and series identifiers; it must not duplicate catalog metadata.
- Discovery indexes only public, published content.
- Notifications consume events and must not be required for core publication transactions to succeed.
- Administration calls module services and records audit events.
- Media processing runs asynchronously and communicates status through durable job state/events.
- Commerce is not a V1 module. Do not introduce payment code into Catalog, Reader, or Library.

## 6. Data ownership

PostgreSQL is the source of truth for structured records and workflow state. Object storage is the source of truth for binary media. CDN is a delivery layer, not a storage authority.

A database record must never claim that a media asset is ready until the required object and derivatives have been verified.

## 7. Domain events

Use explicit events for cross-module side effects. Initial events may include:
- `user.registered`
- `user.email_verified`
- `series.published`
- `series.unpublished`
- `chapter.created`
- `chapter.processing_started`
- `chapter.processing_succeeded`
- `chapter.processing_failed`
- `chapter.published`
- `chapter.unpublished`
- `library.item_added`
- `reading.progress_updated`
- `report.created`
- `notification.requested`

Events should have unique IDs, event type, schema version, aggregate ID, occurred-at timestamp, and minimal payload. Do not put secrets or full media content in event payloads.

For reliable event delivery, use a transactional outbox or equivalent durable pattern. Do not rely on an in-memory callback after committing a database transaction.

## 8. Transactions and consistency

Use database transactions for:
- Publishing a chapter and changing its public visibility.
- Reordering a page set.
- Replacing a page while preserving chapter integrity.
- Assigning or revoking roles.
- Updating a user's reading progress and related last-read pointers where atomicity matters.

Do not hold database transactions open while uploading large files or running PDF/image processing.

## 9. Scalability path

Start with:
- One application deployment.
- One PostgreSQL database.
- Object storage.
- CDN.
- A worker process for media and email jobs.
- A queue appropriate to the selected host.

Scale in this order:
1. Add indexes and optimize slow queries.
2. Add CDN caching and image derivatives.
3. Add worker concurrency and queue monitoring.
4. Add caching for measured hot paths.
5. Introduce a dedicated search engine if PostgreSQL search becomes inadequate.
6. Extract a service only when independent scaling, team ownership, or reliability requirements justify it.

## 10. Environments

Maintain separate development, staging, and production environments. Each must have separate credentials, storage buckets, databases, and callback URLs. Production data must not be copied into development without a documented anonymization process.

## 11. Architecture constraints

- No microservices in V1 without explicit approval.
- No duplicate backend frameworks.
- No direct object-storage public bucket for private originals.
- No payment implementation in V1.
- No public creator upload portal in V1.
- No comments or ratings in V1.
- No database schema generated solely from a UI mockup.
