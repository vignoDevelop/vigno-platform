# VIGNO — Task Handoff Standard

Every substantial task must have one current handoff file under `docs/engineering/handoffs/`, named `<TASK-ID>.md` and based on `handoffs/TEMPLATE.md`.

## Mandatory fields

1. Task ID, title, status, owner, collaborators.
2. User goal and acceptance criteria.
3. Current phase and exact next action.
4. Repository, branch, base SHA, latest known commit SHA.
5. Changed, added, deleted, and uncommitted paths.
6. Relevant Figma file/page/frame/node references.
7. Relevant backend specification and API contract.
8. Database/migration status.
9. Cloudflare resource/binding/environment impact.
10. Commands actually run and exact results.
11. Decisions made and rationale.
12. Open questions, blockers, risks, and approval requirements.
13. What must not be changed.
14. Instructions for the next contributor.

## Handoff quality

A handoff is not a vague summary. It must allow a different contributor—possibly using a different tool or account—to resume without private conversation history.

Do not mark a task complete if its handoff, session log, or verification evidence is stale.
