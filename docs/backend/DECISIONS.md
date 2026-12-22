# VIGNO — Architecture Decisions and Open Questions

## 1. Confirmed product decisions

| ID | Area | Decision | Status |
|---|---|---|---|
| P-001 | Content languages | Multi-language works and metadata | Confirmed |
| P-002 | Accounts | One account per person; roles are assigned to that account | Confirmed |
| P-003 | Comments | No comments in V1 | Confirmed |
| P-004 | Upload | Individual and bulk upload | Confirmed |
| P-005 | Rights | Rights/source metadata is recorded; metadata is not legal verification | Confirmed |
| P-006 | Ratings | Deferred to a later phase | Confirmed |
| P-007 | Publishing | Admin-only publishing in V1 | Confirmed |
| P-008 | Revenue | Free V1; commerce is future scope | Confirmed |
| P-009 | Reader modes | Page-based and vertical-scroll support | Confirmed |
| P-010 | Categories | Architecture supports target categories; rollout can be phased | Confirmed |
| P-011 | PDF | PDF is an accepted upload source; preferred Reader output is page images | Recommended baseline |

## 2. Architecture recommendations (not yet technology approvals)

| ID | Recommendation | Rationale |
|---|---|---|
| A-001 | Modular monolith | Avoid premature distributed-system complexity |
| A-002 | PostgreSQL | Strong relational integrity for catalog and user data |
| A-003 | Object storage for media | Binary files do not belong in relational rows |
| A-004 | CDN for reader derivatives | Efficient global image delivery |
| A-005 | Background worker for media | PDF/image processing must not block API requests |
| A-006 | PostgreSQL search initially | Avoid operating a search cluster before need is proven |
| A-007 | Redis only when needed | Reduce infrastructure and operational cost |
| A-008 | One primary backend API | Avoid split business logic |
| A-009 | Dark Editorial plus Light theme | Image-focused reading with accessible alternative |
| A-010 | SVG/official provider assets | Consistent quality and licensing control |

## 3. Open technical decisions

These require repository/deployment evaluation before implementation:
- Final frontend framework.
- Final backend framework and language.
- Authentication provider versus application-managed auth.
- Hosting provider and region.
- Object storage provider.
- Queue implementation.
- Email provider.
- CDN configuration.
- PDF rendering library/toolchain.
- Image derivative formats and quality settings.
- Search engine beyond PostgreSQL, if needed.
- UI component library and typography.

## 4. Open product/policy decisions

These should be answered before the corresponding feature is implemented:
- Which languages/locales are supported at launch?
- Can one chapter have multiple editions in the same language?
- Exact language fallback behavior.
- Whether series can be published with incomplete translations.
- Exact age-rating taxonomy and content-warning policy.
- Public visibility of rights metadata.
- Required rights metadata by source type.
- Whether PDF originals are retained after conversion.
- PDF size/page-count/resolution limits.
- Whether password-protected PDFs are rejected (recommended for V1).
- Whether guest reading progress is stored locally only or not stored.
- Whether reports are available to guests.
- Email notification scope for V1.
- Data retention periods and deletion exceptions.
- Whether scheduled publication is required for initial launch.
- Whether admin MFA is mandatory at launch (strongly recommended).

## 5. Explicit non-goals for V1

- Comments.
- Ratings and reviews.
- Paid chapters.
- Subscription billing.
- Wallet or stored balance.
- Payment gateway integration.
- Orders, refunds, and payouts.
- Creator self-publishing portal.
- Direct PDF viewer as the primary Reader.
- Microservices.
- AI recommendation engine.

## 6. Decision process

For each new decision:
1. State the problem.
2. List viable options.
3. Explain trade-offs and operational impact.
4. Recommend one option.
5. Obtain product-owner approval.
6. Record the decision here.
7. Update affected documents and tests.

No AI agent may silently convert an open question into a confirmed decision.
