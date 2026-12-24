# VIGNO — Quality and Release Gates

## 1. General gates

A PR is not ready until:
- [ ] Scope matches an approved task.
- [ ] Current base branch and diff are verified.
- [ ] No unrelated changes or secrets are included.
- [ ] TypeScript type checking passes.
- [ ] Lint and formatting checks pass where configured.
- [ ] Relevant unit and integration tests pass.
- [ ] Build succeeds.
- [ ] Documentation and handoff are updated.
- [ ] Known failures and skipped checks are disclosed.

Do not invent scripts. Inspect `package.json` and actual workspace configuration before running commands.

## 2. Frontend gates

- [ ] Exact Figma frames and component references are mapped.
- [ ] Rendered screenshots are compared at matching viewports.
- [ ] Responsive behavior is checked.
- [ ] RTL and LTR are checked.
- [ ] Loading, empty, error, disabled, and permission states are covered.
- [ ] Keyboard navigation and focus visibility are checked.
- [ ] Reduced-motion behavior is respected.
- [ ] No console errors or failed network requests remain unexplained.
- [ ] Images use the intended assets, crop, and responsive delivery.

## 3. Backend/API gates

- [ ] API route and DTO match the approved contract.
- [ ] Server-side validation exists.
- [ ] Authentication and authorization are tested.
- [ ] Ownership and publication visibility are tested.
- [ ] Pagination limits are enforced.
- [ ] Error envelope and status codes are consistent.
- [ ] Idempotency/retry behavior is tested where applicable.
- [ ] Logs redact credentials and private content.
- [ ] Cache behavior does not expose private data.

## 4. Database gates

- [ ] Drizzle schema and SQL migration agree.
- [ ] Foreign keys, uniqueness, indexes, and deletion rules are reviewed.
- [ ] Migration applies to a clean database.
- [ ] Migration applies to a representative existing database.
- [ ] Rollback or forward-recovery is documented.
- [ ] No destructive data change is hidden in a routine migration.
- [ ] No production migration occurs without owner approval.

## 5. Cloudflare gates

- [ ] Correct environment bindings are selected.
- [ ] Hyperdrive points to the intended environment.
- [ ] R2 source/evidence objects remain private.
- [ ] Queue retry and failed-job behavior are tested.
- [ ] Container resource limits and isolation are tested.
- [ ] Worker secrets are configured outside source control.
- [ ] Private responses are not cached publicly.
- [ ] Staging deployment and rollback are verified.

## 6. Security gates

- [ ] Secret scan/dependency scan run where configured.
- [ ] IDOR and privilege-escalation cases are tested.
- [ ] Rate limits are tested for auth and upload flows.
- [ ] CORS and cookie/CSRF behavior are checked.
- [ ] File signatures and decoded content are validated.
- [ ] Private media and unpublished content cannot be fetched anonymously.
- [ ] Audit events exist for sensitive operations.

## 7. Release evidence

The PR description or attached report must list exact commands and outcomes. A green local build is not a production deployment. A successful test suite is not a security certification. Unknown provider health must be reported as unknown, not healthy.
