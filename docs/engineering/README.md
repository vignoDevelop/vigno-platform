# Engineering Documentation

This directory defines how VIGNO is planned, implemented, reviewed, synchronized, and handed off across any combination of human contributors and AI development tools.

## Mandatory reading

1. Repository root `AGENTS.md`.
2. `SESSION_CONTINUITY.md`.
3. Latest relevant entry in `SESSION_LOG.md`.
4. Active task handoff under `handoffs/`.
5. The task-specific engineering contract below.

## Documents

| Document | Purpose |
|---|---|
| `AGENT_OPERATING_MODEL.md` | Task ownership, role separation, collaboration, and conflict prevention |
| `GIT_WORKFLOW.md` | Branch model, PR policy, current remote state, and reconciliation plan |
| `TASK_HANDOFF.md` | Handoff requirements and minimum information |
| `SESSION_CONTINUITY.md` | Mandatory procedure for account/tool/agent/session switching |
| `SESSION_LOG.md` | Append-only chronological project work log |
| `FRONTEND_FIGMA_CONTRACT.md` | Exact design-to-code requirements and Figma source |
| `FIGMA_MAPPING.md` | Figma page/frame/component to source-code mapping |
| `DESIGN_SYSTEM.md` | Extracted tokens, typography, components, and interaction rules |
| `FRONTEND_BACKEND_SYNC.md` | API contract and integration rules |
| `CLOUDFLARE_ENVIRONMENTS.md` | Environment separation, bindings, resource lifecycle, and deployment synchronization |
| `QUALITY_GATES.md` | Verification and review gates |
| `REPO_MAP.md` | Repository directory responsibilities |
| `OPEN_DECISIONS.md` | Decisions that require evidence or product-owner resolution |
| `handoffs/TEMPLATE.md` | Copyable task handoff template |

## Non-negotiable rules

- Do not encode a particular agent, vendor, account, or model in the permanent workflow.
- Assign work by capability and file scope, not by tool brand.
- One active writer per overlapping file set.
- Figma is the visual source of truth for frontend implementation.
- Backend contracts and migrations are the source of truth for data and API behavior.
- Cloudflare environment resources must never be mixed across dev, staging, and production.
- Every session switch requires a handoff and session-log update.
