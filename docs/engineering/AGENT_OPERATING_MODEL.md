# VIGNO — Agent-Agnostic Operating Model

## 1. Purpose

This document defines a stable collaboration model for any number or type of coding agents. Tools may change at any time. The workflow, ownership boundaries, repository contracts, and evidence requirements do not change with them.

Contributors are interchangeable execution workers—not independent product owners. Product scope and high-impact architectural decisions remain under the project owner's authority.

## 2. Work is assigned by capability

Use these responsibility classes as task labels, not as permanent identities:

| Responsibility | Owns | Must coordinate with |
|---|---|---|
| Product/specification | Requirements, acceptance criteria, unresolved product decisions | Owner, frontend, backend |
| Frontend | Astro routes, React UI, accessibility, visual fidelity, browser behavior | Design source, API owner |
| Backend | Hono routes, application services, domain rules, auth, integrations | Database owner, frontend |
| Data/migrations | Drizzle schema, SQL migrations, constraints, indexes, data integrity | Backend owner |
| Infrastructure | Wrangler, Workers, Hyperdrive, R2, Queues, Containers, CI/deployment configuration | Backend and data owners |
| Integration | Cross-layer contracts, end-to-end workflows, release readiness | All affected owners |
| Review/QA | Independent review, tests, regressions, security and design verification | Task owner |

One contributor may hold multiple responsibility classes when the task is small. A large task must have one named task owner and explicitly scoped collaborators.

## 3. Task record before implementation

Every non-trivial task starts with:

- Unique task ID.
- User-visible goal and measurable acceptance criteria.
- Relevant specification and Figma references.
- In-scope and out-of-scope paths.
- Dependencies and upstream contracts.
- One active owner.
- Intended base branch and starting SHA.
- Verification plan.
- Risks and approval requirements.

Use `handoffs/TEMPLATE.md`. A task without a clear owner or file scope must not begin implementation.

## 4. File ownership and parallel work

- A file or directory has one active writer at a time.
- Parallel work is allowed only across non-overlapping file scopes or after an interface contract is agreed.
- Shared types, API contracts, schema definitions, auth/session behavior, route configuration, and design tokens are coordination boundaries.
- Do not ask two agents to independently design the same API or edit the same migration.
- Before taking ownership, inspect `git status`, recent commits, and the active handoff.
- If another contributor has changed a file since the task's base SHA, stop and reconcile rather than overwriting.

Recommended parallel split for a feature:
1. Contract owner finalizes API and data shape.
2. Backend and frontend implement against the approved contract in separate scopes.
3. Integration owner verifies end-to-end behavior.
4. Reviewer checks the diff and acceptance evidence.

## 5. Contract-first synchronization

Before parallel frontend/backend implementation, agree on:

- HTTP method and route.
- Request and response schemas.
- Error envelope and status codes.
- Authentication and permission requirements.
- Pagination and filtering.
- Locale and time-zone behavior.
- Cache policy.
- Idempotency and retry behavior.
- Database entities and migration dependency.
- Loading, empty, error, partial-success, and forbidden UI states.

Record the contract in the backend API specification and the relevant OpenAPI definition. Do not let frontend mock types silently become the backend contract.

## 6. Implementation sequence

For a cross-layer feature, use this sequence unless the task handoff justifies another order:

1. Read the relevant product and architecture specifications.
2. Confirm design frames and states in Figma for visible UI.
3. Agree on domain and API contracts.
4. Confirm schema and migration impact.
5. Implement backend/domain and persistence behavior.
6. Implement frontend against the approved contract and Figma.
7. Integrate and run unit, integration, and browser tests.
8. Compare the rendered UI against Figma.
9. Review security, privacy, performance, and accessibility.
10. Update docs, mapping, task handoff, and session log.

## 7. Change control

A contributor may make routine, reversible implementation choices inside the approved architecture. Product behavior, core technology, auth ownership, database topology, data retention, permissions, public API compatibility, and production operations require a proposal and owner approval.

A proposal must state:
- Current approved behavior.
- Proposed change.
- Why it is necessary.
- Alternatives considered.
- Migration and compatibility impact.
- Security and operational impact.
- Tests and rollback plan.

## 8. Switching tools or accounts

A tool/account switch is a normal handoff, not a reset of project truth.

Before switching:
- Update the task handoff.
- Append to `SESSION_LOG.md`.
- Commit and push only when authorized and safe.
- Record uncommitted work and exact file paths.
- Record branch and commit SHAs.
- State the next action and blockers.

After switching:
- Read `AGENTS.md`, `SESSION_CONTINUITY.md`, latest log entry, and active handoff.
- Fetch the remote repository.
- Compare local and remote refs.
- Confirm the current task owner and scope.
- Continue only from verified state.

## 9. Required report

Every completed task reports:
- Summary.
- Changed paths.
- Branch and PR.
- Actual test commands and outcomes.
- Visual comparison evidence where relevant.
- Migration/API impact.
- Risks and limitations.
- Remaining approvals.
- Updated handoff/log locations.
