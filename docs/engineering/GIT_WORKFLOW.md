# VIGNO — Git Workflow and Branch Ownership

## 1. Branch roles

| Branch | Purpose | Rules |
|---|---|---|
| `main` | Stable, reviewed source of truth | PR-only integration; no direct feature work |
| `develop` | Integration branch for accepted in-progress work | Must be synchronized with `main` before normal feature work |
| Task branch | Isolated implementation or documentation change | One task owner; PR required |
| `bolt` | Existing historical branch | Do not assume it is active; do not delete without approval |

## 2. Branch naming

Use task-oriented names independent of whichever tool executes the work:

- `feature/<TASK-ID>-<short-slug>`
- `fix/<TASK-ID>-<short-slug>`
- `docs/<TASK-ID>-<short-slug>`
- `chore/<TASK-ID>-<short-slug>`
- `hotfix/<TASK-ID>-<short-slug>` (only for approved urgent fixes)

Do not use vendor names, model names, account names, or agent names in branch names.

## 3. Ownership rules

- One active task owner per task branch.
- One active writer per overlapping file scope.
- Contributors must fetch and inspect the remote before creating or updating a branch.
- Do not reuse another task's branch for unrelated work.
- Do not force-push or rewrite shared branch history.
- Do not delete remote branches without owner approval.
- Do not merge a PR to `main` without owner approval.
- Every PR must identify task ID, scope, tests, migration impact, and rollback considerations.

## 4. Verified repository snapshot — 2026-12-24

Repository: `vignoDevelop/vigno-platform`  
Default branch: `main`  
Visibility: public  
Repository metadata reports `admin`, `maintain`, `pull`, and `push` permissions for the linked identity. This metadata does not guarantee every GitHub App/API write endpoint is enabled.

Observed refs:
- `main`: `53e3f207aed0fae08114b6369efbf9c3f83892242c5efa09aba3898ef533a845`
- `develop`: `8d525b52f034b0b3b06f6f71a447c68d1bbe991aaa970ce81ab10e7fb203fe85`
- `bolt`: `aa0db3d015620a3333e7550e778e2928c5f48805ef20e333af42deffe210f911`

The `bolt` branch was the head of PR #1 (`Bolt`), which is closed and merged into `main`. Do not delete `bolt` as part of routine cleanup.

A GitHub compare of `main` (base) and `develop` (head) reported:
- `develop` is 6 commits ahead.
- `develop` is 4 commits behind.
- The branches have diverged.
- The merge base is `2d0cfa4d3807e12023a4e2c188d0fd0f406d1162027df85dc871a63762ae87df`.

The `main` tree contains the more complete V1 backend specification set. `develop` contains an older variant of several backend documents plus a root `AGENTS.md` and a longer README. Do not replace either branch wholesale.

Branch-protection API reads returned 403 in the inspected connector context; protection status is therefore **unknown**, not confirmed disabled.

## 5. Safe reconciliation plan

Until the branch divergence is resolved:

1. Treat `main` as the specification baseline because it contains the latest merged backend specification set.
2. Do not start new feature work from stale `develop`.
3. Create task branches from the latest `main` for documentation/workflow changes that must be reviewed against the current baseline.
4. Prepare a reconciliation PR from the updated `main` into `develop` only after the owner approves the merge strategy and the full diff has been reviewed.
5. Resolve differences by file and semantic content, not by blindly choosing one branch.
6. Preserve all unique work from `develop`, including its existing `AGENTS.md` and README material.
7. After reconciliation, verify `main` is an ancestor of `develop` or otherwise document the agreed branch model.
8. Resume feature branches from synchronized `develop`.

Do not merge `develop` into `main` merely to make the graph appear synchronized.

## 6. PR checklist

- [ ] Task ID and scope are clear.
- [ ] Base branch is current and correct.
- [ ] No unrelated or generated files are included.
- [ ] No secrets or private data are present.
- [ ] API/schema changes are coordinated.
- [ ] Tests and type checks are recorded.
- [ ] Figma screenshots/mapping are included for UI work.
- [ ] Migrations are reviewed and safe.
- [ ] Deployment/production impact is stated.
- [ ] Handoff and session log are updated.
- [ ] Human approval is obtained before merge.
