# Handoff — VIGNO-DOCS-001: Repository operating system and specification reconciliation

**Status:** `blocked`  
**Last updated:** 2026-12-24  
**Task owner:** Current ChatGPT session  
**Collaborators:** None assigned  
**Next owner:** Any authorized repository maintainer/contributor

## 1. Goal

Establish an agent-neutral development operating system for VIGNO, reconcile engineering instructions with the approved V1 backend baseline, define exact Figma-to-code requirements, frontend/backend contracts, Cloudflare environment synchronization, Git ownership, quality gates, and mandatory session/account handoff.

## 2. Acceptance criteria

- [ ] Root `AGENTS.md` is added to the stable repository baseline.
- [ ] Engineering workflow and continuity documents are committed.
- [ ] Frontend is required to match the canonical Figma design exactly.
- [ ] Backend work is governed by the approved V1 specifications.
- [ ] Better Auth persistence mapping and other unresolved conflicts are explicitly gated.
- [ ] Cloudflare dev/staging/prod resources are documented as isolated.
- [ ] Git branches and task ownership are documented without tool/vendor-specific names.
- [ ] A mandatory task handoff and append-only session log are present.
- [ ] Backend index/manifest reference the new guardrail document.
- [ ] One-byte placeholder files are removed in the reviewed branch if no references exist.
- [ ] Documentation links and changed-file diff are verified.
- [ ] PR is opened against `main`; merge remains subject to owner approval.

## 3. Current state

- Phase: repository audit and documentation package preparation.
- Complete: repository read audit; branch divergence verified; main backend baseline and key contracts reviewed; local documentation package generated.
- Incomplete: GitHub branch creation and upload.
- Exact next action: restore GitHub connector write access, then create a task branch from latest `main` and apply this package.
- Blocker: GitHub API returned `403 Resource not accessible by integration` for `create_branch`.

## 4. Git state

- Repository: `vignoDevelop/vigno-platform`
- Intended branch: `chore/agent-operating-system`
- Base branch: `main`
- Base SHA: `53e3f207aed0fae08114b6369efbf9c3f83892242c5efa09aba3898ef533a845`
- `develop` SHA: `8d525b52f034b0b3b06f6f71a447c68d1bbe991aaa970ce81ab10e7fb203fe85`
- `bolt` SHA: `aa0db3d015620a3333e7550e778e2928c5f48805ef20e333af42deffe210f911`
- Working tree: local package only; no repository checkout changed.
- PR: none created for this task.
- Uncommitted remote work: none.
- Local package: `/mnt/data/VIGNO_Agent_Operating_System_v1.zip` (generated artifact; not uploaded to GitHub).

## 5. Design and frontend references

- Figma file URL: https://www.figma.com/design/Dm4kq3npIqSZYIaKFFabH3/Untitled?node-id=1-2
- Project alias: `VIGNO — Master Design System`.
- Canonical pages/frames/node IDs: pending authenticated inspection.
- Required artifacts: `docs/engineering/FIGMA_MAPPING.md`, `docs/engineering/DESIGN_SYSTEM.md`.
- No Figma changes were made.

## 6. Backend and data contracts

Reviewed key documents:
- `SPECIFICATION_INDEX.md`
- `DECISIONS.md`
- `ARCHITECTURE.md`
- `DATABASE_SCHEMA.md`
- `API_CONTRACTS.md`
- `AUTHENTICATION_AUTHORIZATION.md`
- `CLOUDFLARE_DEPLOYMENT.md`
- `EMAIL_SYSTEM.md`
- `ADMIN_CONTROL_CENTER.md`
- `ADMIN_MODERATION_AUDIT.md`
- `IMPLEMENTATION_ROADMAP.md`
- `V1_ACCEPTANCE_TESTS.md`
- `SECURITY_PRIVACY.md`
- `OPERATIONS_DEPLOYMENT_TESTING.md`
- `PRODUCT_REQUIREMENTS.md`
- `DESIGN_HANDOFF.md`
- `DOMAIN_MODEL.md`
- `CONTENT_CATALOG_PUBLISHING.md`
- `READER_MEDIA_PIPELINE.md`
- `SEARCH_DISCOVERY_LIBRARY.md`
- `MANIFEST.md`

Important reconciliation points:
- Better Auth table/session ownership must be proven before implementing identity persistence.
- Email provider activation remains deferred; no false production delivery success.
- Admin Control Center's broad vision must be mapped to real V1 API/data sources; advanced exports, campaigns, complex analytics, and provider operations remain deferred unless implemented and tested.
- API route groups need exact OpenAPI request/response and permission contracts before implementation.
- Cloudflare resource IDs/bindings must be read from actual config/account; never guessed.

## 7. Infrastructure impact

- No Cloudflare resources or secrets were changed.
- Logical environments/resources are documented in `CLOUDFLARE_ENVIRONMENTS.md`.
- Actual Wrangler binding names, IDs, queue retry/DLQ settings, and Container image digest remain pending repository/account inspection.

## 8. Verification evidence

| Check | Result | Evidence/notes |
|---|---|---|
| Repository metadata | Passed | `main` is default; repo metadata reports admin/push |
| Branch listing | Passed | `main`, `develop`, `bolt` |
| Main/develop comparison | Passed | `develop` 6 ahead / 4 behind |
| PR #1 | Passed | Closed and merged into `main` |
| Branch protection read | Blocked | Connector/API returned 403; status unknown |
| Create branch | Blocked | `403 Resource not accessible by integration` |
| Local package generation | Passed | ZIP created and path verified |
| Repository upload | Not run | No write permission confirmed |
| Markdown/link validation | Pending | Run after applying package to branch |
| Build/tests | Not applicable | Documentation-only task; no application code changed |

## 9. Decisions and rationale

- Use `main` as the current specification baseline because it contains the fuller V1 backend package.
- Do not blindly merge divergent `develop` into `main` or overwrite `develop`.
- Use task-oriented branch names and role-based ownership, not tool/vendor-specific agent names.
- Keep the backend specification intact and add a guardrail document for cross-document clarifications.
- Preserve the Figma source URL and require actual frame inspection before frontend implementation.

## 10. Risks and approvals

- GitHub write permission must be restored before remote changes.
- `develop` reconciliation requires a separate semantic diff review and owner approval.
- Branch protection is unknown due connector limitations.
- Better Auth mapping and Figma canonical page inventory remain open.
- Do not merge PR or deploy production without explicit approval.

## 11. Do not change

- Do not overwrite `main` directly.
- Do not reset, force-push, or delete `develop` or `bolt`.
- Do not remove existing backend specification files.
- Do not implement a second auth/session store.
- Do not invent Figma frames, design tokens, Cloudflare IDs, API schemas, or production resource values.
- Do not deploy or modify production infrastructure.

## 12. Resume instructions

1. Read root `AGENTS.md` and `docs/engineering/SESSION_CONTINUITY.md`.
2. Read the latest `SESSION_LOG.md` entry.
3. Read this handoff.
4. Re-check remote `main` and branch divergence; do not assume the recorded SHA is still HEAD.
5. Confirm GitHub App/connector repository **Contents: Read and write** permission and re-authorize if required.
6. Create `chore/agent-operating-system` from the latest `main`.
7. Apply the documentation package and review the full diff.
8. Open a PR to `main`; wait for owner approval before merge.



## Connector capability note

OpenAI's current Help Center guidance says the GitHub app in ChatGPT can read repositories but cannot directly push changes; direct editing/pushing is handled through Codex. The 403 observed in this task is consistent with that limitation. Do not retry write operations through the read-only connector or ask the owner to paste credentials.
