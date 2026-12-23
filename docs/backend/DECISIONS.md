# VIGNO — Architecture Decisions and Open Questions

**Status:** Approved V1 baseline, 2026-12-23.  
**Rule:** Confirmed decisions below override provisional recommendations in older notes.

## 1. Confirmed product decisions

| ID | Area | V1 decision | Status |
|---|---|---|---|
| P-001 | Content languages | Multi-language series metadata and language-specific chapter editions | Confirmed |
| P-002 | Accounts | One account per person; roles and permissions attach to that account | Confirmed |
| P-003 | Comments | Excluded | Confirmed |
| P-004 | Upload | Single and bulk images plus PDF source upload | Confirmed |
| P-005 | Rights | Record rights/source metadata; it is not legal verification | Confirmed |
| P-006 | Ratings/reviews | Excluded | Confirmed |
| P-007 | Publishing | Admin-only publishing | Confirmed |
| P-008 | Commerce | No payments, Premium, checkout, wallet, paid chapters, refunds, or payouts in V1 | Confirmed |
| P-009 | Reader | Page-based and vertical-scroll modes | Confirmed |
| P-010 | Categories | Architecture supports comics, manga, manhwa, manhua, webtoons, and graphic novels; rollout can be staged | Confirmed |
| P-011 | PDF | Accepted as source; converted to ordered page images | Confirmed |
| P-012 | Guest access | Public catalog and publicly published chapters can be browsed/read without registration | Confirmed |
| P-013 | Registration | Email/password registration, verification email, login, logout, reset password | Confirmed |
| P-014 | Admin | Admin panel must perform real backend operations through authorized APIs | Confirmed |
| P-015 | Admin login | Separate admin entry route, visually aligned with user login; no public admin signup | Confirmed |
| P-016 | Future entitlement | Domain boundary may support future entitlements, but V1 access is public publication access only | Confirmed |

## 2. Confirmed technology decisions

| ID | Layer | Decision | Rationale |
|---|---|---|---|
| T-001 | Frontend | Astro + React + TypeScript | SSR/SEO for catalog, React for interactive reader/admin |
| T-002 | Web hosting | Cloudflare Workers with official Astro Cloudflare adapter | Global edge deployment and direct bindings |
| T-003 | API | Hono + TypeScript on Cloudflare Workers | Lightweight, fast, Workers-native API |
| T-004 | Database | Managed PostgreSQL; Neon preferred, Supabase acceptable | Relational integrity and transaction support |
| T-005 | DB connectivity | Cloudflare Hyperdrive | Connection pooling and Worker connectivity |
| T-006 | ORM | Drizzle ORM with explicit SQL migrations | Typed relational access and migration control |
| T-007 | Media storage | Cloudflare R2 | Original and derivative object storage |
| T-008 | Jobs | Cloudflare Queues | Durable asynchronous processing |
| T-009 | Heavy processing | Cloudflare Containers | Isolated PDF/image processing runtime |
| T-010 | Authentication | Better Auth, subject to initial Cloudflare/Postgres compatibility spike | Avoid custom credential/session cryptography |
| T-011 | Email | Cloudflare Email Service if account is enabled and deliverability is validated; otherwise provider adapter | Transactional email without hard coupling |
| T-012 | Search | PostgreSQL full-text search initially | Avoid premature search infrastructure |
| T-013 | Cache | Cloudflare cache for public immutable content; no Redis in V1 | Simpler operations |
| T-014 | Monorepo | pnpm workspaces | Shared types and contracts |

## 3. Technology implementation gates

These are verification tasks, not reasons to postpone the whole project:
1. Prove Better Auth works in the selected Workers + PostgreSQL + Hyperdrive deployment.
2. Prove upload-session signing and browser-to-R2 upload from the intended domain.
3. Prove Queue-to-Container dispatch and a PDF with multiple pages.
4. Prove email sender-domain verification, test delivery, and bounce/error visibility.
5. Prove staging migrations, rollback strategy, and backup restoration.

If a selected library fails a gate, propose the smallest compatible alternative and document it before changing the stack.

## 4. V1 feature boundary

### Must work in V1
- Public home/discovery and catalog pages.
- Search, category/genre filters, recently updated and completed sections.
- Series details and chapter/edition selection.
- Guest reading of published public chapters.
- Page-based and vertical-scroll reader.
- Registration, login, logout, email verification, password reset.
- User profile, account settings, library, and reading progress.
- Admin login and permission-aware admin shell.
- Create/edit series, volumes, chapters, translations, credits, and rights metadata.
- Upload one image, multiple images, or a PDF source.
- Preview, reorder, retry failed pages, replace source/page, and publish/unpublish.
- User directory and safe account status actions where permissions allow.
- Audit logs for sensitive actions.
- Basic operational views based on real available telemetry.

### Deferred to later phases
- Premium memberships and paid access.
- Checkout, payment provider integration, orders, refunds, wallet, ledger, creator payouts.
- Paid chapter entitlements and subscription renewal.
- Comments, reviews, ratings, social feed, direct messaging.
- Creator self-publishing portal.
- Advanced personalized recommendations.
- Bulk campaigns and complex communication automation.
- Advanced analytics exports and custom report builder.
- Any external integration not configured and tested in the deployment.

### Admin capabilities that may be visible but unavailable
A future module may appear as `Planned` only if the product owner wants it shown. It must not look enabled, accept actions, or imply that a backend integration exists. Prefer hiding non-V1 modules entirely from the V1 navigation.

## 5. Open operational values

These are deployment configuration values, not architectural uncertainty:
- Maximum upload bytes per file.
- Maximum PDF page count and rendered dimensions.
- Queue retry count and dead-letter retention.
- Email sender name/address and domain.
- Database compute/connection tier.
- R2 lifecycle and backup/retention policy.
- Rate-limit thresholds.
- RPO/RTO targets.

Set these from provider plan limits, expected usage, and load tests. Do not invent unlimited values.

## 6. Explicitly rejected decisions

- MongoDB as the primary database.
- D1 as the primary source of truth for the V1 catalog.
- Client-only SPA as the only public rendering strategy.
- Direct PDF rendering as the primary reader.
- Custom-written password hashing/session cryptography.
- Gmail SMTP or a personal mailbox as the production transactional sender.
- Fake sample data presented as live operations.
- Commerce placeholders in V1.

## 7. Official technical references

- Astro on Cloudflare Workers: https://developers.cloudflare.com/workers/framework-guides/web-apps/astro/
- Astro Cloudflare adapter: https://docs.astro.build/guides/integrations-guide/cloudflare/
- Cloudflare Hyperdrive supported databases: https://developers.cloudflare.com/hyperdrive/reference/supported-databases-and-features/
- Hyperdrive PostgreSQL connection: https://developers.cloudflare.com/hyperdrive/examples/connect-to-postgres/
- Cloudflare R2 and Images guidance: https://developers.cloudflare.com/images/get-started/introduction/
- Cloudflare Containers: https://developers.cloudflare.com/containers/
- Cloudflare Queues: https://developers.cloudflare.com/queues/
- Cloudflare Email Service: https://developers.cloudflare.com/email-service/
