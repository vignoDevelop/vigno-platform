> **Implementation baseline — VIGNO V1 (2026-12-23):** This document is part of the approved V1 implementation specification. The technology and scope decisions in `DECISIONS.md` and `ARCHITECTURE.md` take precedence over older provisional wording in this document. Do not silently reintroduce deferred commerce or unsupported integrations.

# VIGNO — UI/UX Design Handoff

## 1. Purpose

This document translates product/backend constraints into design requirements. The design agent must create a coherent user experience without inventing features that are excluded from V1.

The UI/UX agent should read all specification documents, especially `PRODUCT_REQUIREMENTS.md`, `CONTENT_CATALOG_PUBLISHING.md`, `READER_MEDIA_PIPELINE.md`, and `AUTHENTICATION_AUTHORIZATION.md`.

## 2. Recommended visual direction

Start with a **Dark Editorial** visual direction, supported by a complete Light theme.

Rationale:
- Visual storytelling is image-dominant.
- Dark surfaces can make comic artwork feel immersive.
- Editorial typography and restrained controls help the catalog feel curated rather than like a generic dashboard.
- A Light theme improves comfort and accessibility for users who prefer it and for metadata-heavy admin tasks.

Do not use pure black everywhere. Use layered dark neutrals, readable contrast, restrained accent color, and clear surface hierarchy. Do not let decorative gradients compete with comic artwork.

Suggested starting palette for exploration (not final brand approval):
- Background: deep charcoal rather than absolute black.
- Elevated surfaces: slightly lighter charcoal.
- Primary text: warm near-white.
- Secondary text: neutral mid-gray with accessible contrast.
- Accent candidate A: `#4D88FF`.
- Accent candidate B: `#B020D5`.

Test the accent colors against text, buttons, focus rings, badges, and both themes. Do not use color as the only status indicator.

## 3. Global design system

Define:
- Color tokens for dark and light themes.
- Typography scale and font roles.
- Spacing scale.
- Border radius scale.
- Elevation/shadow tokens.
- Focus, hover, pressed, disabled, loading, and error states.
- Button hierarchy.
- Form controls.
- Dialogs and confirmations.
- Toast/notification patterns.
- Tables and filters for admin.
- Responsive breakpoints.
- Motion principles and reduced-motion behavior.

Use a small, consistent component system. Avoid one-off styles on every page.

## 4. Public application screens

### Home / Discovery
- Featured editorial content.
- Recently updated.
- Recently added.
- Category entry points.
- Continue reading for signed-in users.
- Clear search entry.
- Empty and loading states.

### Search results
- Search field.
- Filters and sorting.
- Result cards with cover, title, category, language availability, and concise metadata.
- No ratings or comment counts in V1.
- Empty/no-results state.

### Category and genre pages
- Clear title and description.
- Filters.
- Responsive content grid/list.
- Pagination or progressive loading.

### Series detail
- Cover.
- Localized title and description.
- Category and genres.
- Creator/publisher credits.
- Publication status.
- Language selector.
- Age rating/content warnings.
- Chapter/volume list.
- Add/remove library action for signed-in users.
- Start/continue reading action.
- No comment or rating section in V1.

### Reader
- Page-based mode.
- Vertical-scroll mode.
- Mode selector where applicable.
- Language edition selector.
- Chapter navigation.
- Reading progress.
- Reading direction-aware navigation.
- Loading, error, retry, and end-of-chapter states.
- Minimal chrome that can be shown/hidden where appropriate.
- Mobile gestures must have visible accessible alternatives.

### Personal library
- Reading status filters.
- Saved series.
- Continue reading.
- Empty state.
- Private by default.

### Profile and settings
- Profile details.
- UI language.
- Preferred content language.
- Theme preference.
- Session/security management.
- Account deletion request.

### Authentication
- Sign up.
- Login.
- Email verification.
- Forgot/reset password.
- Error and rate-limit states.
- Social login buttons only if those providers are actually configured.

## 5. Admin screens

### Admin overview
- Operational summary.
- Processing failures.
- Pending reviews.
- Recent actions.

### Series management
- Catalog table.
- Search/filter.
- Create/edit series.
- Localized metadata tabs or structured language editor.
- Rights metadata panel.
- Creator/publisher credits.
- Publication state.

### Chapter and edition management
- Chapter list and ordering.
- Language editions.
- Upload entry point.
- Processing status.
- Preview and reorder pages.
- Replace page.
- Review checklist.
- Publish/unpublish actions.

### Upload experience
Support both:
- Individual file upload.
- Bulk multi-file upload.
- PDF upload.

Show:
- Upload progress.
- Per-file processing status.
- Clear validation errors.
- Preview.
- Page count.
- Reorder controls.
- Retry.
- Confirmation before attaching/publishing.

### Users and roles
- User search.
- Account status.
- Role assignment only for authorized staff.
- Clear warning for privileged role changes.

### Reports and audit
- Report queue and status.
- Report details.
- Resolution actions.
- Audit log filters and details.

## 6. Required states

Every data-driven screen must design:
- Initial loading.
- Skeleton/loading where useful.
- Empty state.
- Error state.
- Partial failure.
- Success feedback.
- Disabled state.
- Permission-denied state.
- Offline/connection interruption where relevant.

Do not design only the ideal populated state.

## 7. Accessibility

- WCAG-oriented contrast.
- Keyboard navigation.
- Visible focus.
- Semantic heading hierarchy.
- Accessible form labels and errors.
- Screen-reader labels for icon-only controls.
- Reduced motion.
- Do not rely on color alone.
- Reader controls must be reachable and operable without gestures.

## 8. Brand assets and icons

- Prefer SVG for logos and interface icons when licensing and implementation permit.
- Use a consistent icon library for generic interface actions.
- Use official brand assets for third-party sign-in providers.
- Do not scrape arbitrary PNG files from search results.
- Store approved assets in the repository or a controlled asset directory.
- Record source and license/usage constraints for third-party assets.
- Do not hotlink logos from random external websites.
- Use text labels alongside unfamiliar provider icons.
- A provider logo must only be shown when that authentication provider is actually enabled.

## 9. Design deliverables

Before implementation, deliver:
1. Sitemap and navigation model.
2. User flows for guest, registered user, content manager, moderator, and admin.
3. Low-fidelity wireframes for all screens above.
4. High-fidelity key screens.
5. Design tokens and component library.
6. Responsive variants.
7. Reader interaction prototype.
8. Admin upload/review prototype.
9. Accessibility notes.
10. Asset inventory with source/license notes.
11. A screen/state matrix mapping each design to backend requirements.

## 10. Design constraints

- Do not invent comments, ratings, purchases, wallets, or creator self-publishing.
- Do not make the Reader image layout depend on PDF as a special UI mode.
- Do not show admin controls to unauthorized users.
- Do not treat metadata entry as legal verification.
- Do not hard-code one language or one reading direction.


## Mandatory Admin Control Center Reference

The admin interface must be designed against `ADMIN_CONTROL_CENTER.md`. Treat it as a first-class V1 product surface and central operations console, not a basic CRUD dashboard. Include its complete information architecture, role-aware navigation, operational overview, content and media workflows, user and permission management, moderation, analytics, system configuration, security, operations, and audit requirements. Do not present future-only commerce or community capabilities as implemented.

## 10. Implementation alignment

Design screens must map to the V1 API capability matrix. Keep the Admin Login visually consistent with User Login while retaining a separate administrative route. Hide deferred commerce, public creator tools, comments, ratings, and unimplemented operational integrations. Show loading, empty, error, partial failure, unauthorized, and retry states for real upload/publishing workflows.
