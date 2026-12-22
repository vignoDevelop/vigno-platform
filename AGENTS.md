# VIGNO — AI Development Operating Guidelines

Version: 1.0

## 1. Project Overview

VIGNO is a digital platform for discovering, reading, and exploring visual storytelling.

Content categories:
- Western Comics
- Manga
- Manhwa
- Webtoons
- Independent and Original Comics

The goal is to build a modern, scalable, responsive, and high-quality visual storytelling platform.

The product is intended for an international audience.

## 2. Role of AI Development Tools

This repository may be developed using multiple AI development tools, including:

- Lovable
- Bolt
- Other AI coding agents

These tools are development workers, not independent project owners.

Their responsibilities include:
- Implementing approved requirements.
- Improving existing code.
- Building UI components and application features.
- Identifying technical problems.
- Suggesting architectural improvements.
- Maintaining project consistency.

The Project Owner has final authority over product decisions and architectural approvals.

## 3. Mandatory Repository Inspection

Before making any changes:

1. Inspect the repository structure.
2. Read this AGENTS.md file.
3. Read the README.md file.
4. Inspect relevant existing components and source files.
5. Check existing dependencies and configurations.
6. Understand the current implementation before modifying it.

Never assume the project is empty or that a requested feature does not already exist.

Never replace existing project architecture without approval.

## 4. Source of Truth and Synchronization

GitHub is the primary source of truth.

- All approved code and documentation must be reflected in GitHub.
- Do not treat temporary AI workspace changes as the final project state.
- Never overwrite newer changes from another development tool.
- Check the current repository state before implementing changes.
- Preserve existing work and maintain compatibility with the current codebase.

If the repository and an AI tool's local workspace are out of sync, identify the differences before proceeding.

## 5. Task Execution Workflow

Every development task must follow this workflow:

### Step 1 — Understand
- Identify the exact task.
- Read relevant documentation.
- Inspect affected files.
- Identify dependencies and potential side effects.

### Step 2 — Plan
- Define the implementation approach.
- Identify files that need modification.
- Identify potential risks.
- Keep the implementation focused on the requested task.

For major architectural changes, present the proposed approach for approval before implementation.

### Step 3 — Implement
- Follow existing project conventions.
- Reuse existing components and utilities when appropriate.
- Avoid duplicated logic.
- Keep components modular and maintainable.
- Avoid unnecessary dependencies.

### Step 4 — Verify
- Check for syntax and build errors.
- Run relevant tests when available.
- Verify affected functionality.
- Check responsive behavior when UI is involved.
- Check for regressions in existing functionality.

### Step 5 — Report
Provide a clear summary containing:
- What was implemented.
- Files created or modified.
- Important technical decisions.
- Tests performed and their results.
- Known issues or limitations.
- Anything requiring Project Owner approval.

Never claim that something was tested or completed unless it was actually verified.

## 6. Frontend and UI/UX Standards

VIGNO must provide a polished, consistent, and professional user experience.

All UI implementations should prioritize:

- Responsive layouts.
- Consistent spacing and typography.
- Reusable components.
- Clear visual hierarchy.
- Accessibility.
- Loading, empty, and error states.
- Smooth and predictable interactions.

Avoid:
- Unnecessary visual complexity.
- Inconsistent component styling.
- Random colors and typography.
- Placeholder interfaces presented as finished features.
- Rebuilding existing components without a valid reason.

When modifying an existing interface, preserve established design decisions unless the task explicitly requests a redesign.

Do not invent new branding elements or change approved visual identity without permission.

## 7. Backend and Data Integrity

- Follow existing API contracts and database schemas.
- Do not invent endpoints or database fields.
- Validate untrusted inputs.
- Handle errors explicitly.
- Keep business logic separate from presentation logic.
- Avoid exposing sensitive information to the client.
- Never use mock data as a substitute for production integration without clearly identifying it.

Database schema changes must be documented and reviewed.

Never perform destructive database operations without explicit authorization.

## 8. Architecture and Technology Decisions

Do not independently change:

- Frameworks.
- Database technologies.
- Authentication providers.
- Storage providers.
- Deployment architecture.
- Core application structure.

Before introducing a major dependency or changing an architectural decision:

1. Explain why the change is necessary.
2. Describe its benefits and disadvantages.
3. Identify migration and compatibility risks.
4. Wait for Project Owner approval.

Prefer the simplest maintainable solution that satisfies the requirements.

## 9. Security and Privacy

- Never commit API keys, passwords, tokens, or private credentials.
- Use environment variables for sensitive configuration.
- Never expose server-side secrets in frontend code.
- Apply appropriate authentication and authorization checks.
- Follow the principle of least privilege.
- Do not disable security mechanisms to bypass implementation problems.
- Never introduce insecure authentication shortcuts.

Keep `.env` files and other sensitive configuration out of Git.

## 10. Copyright and Content Licensing

VIGNO must respect intellectual property rights.

- Do not assume third-party comics are available for redistribution.
- Support original, authorized, and properly licensed content.
- Do not implement unauthorized content distribution.
- Preserve licensing and attribution information where required.

## 11. Git and Collaboration Rules

Branch strategy:

- `main`: Stable and approved production-ready code.
- `develop`: Main integration branch.
- `feature/*`: Individual development tasks.

Rules:

- Never force-push without explicit authorization.
- Never delete branches without approval.
- Never merge into `main` without Project Owner approval.
- Avoid unrelated file modifications.
- Use descriptive commit messages.
- Keep changes small and reviewable.

When multiple AI tools are used, each tool must avoid overwriting changes made by another tool.

## 12. Handling Ambiguity and Conflicts

If requirements are unclear:

- Ask for clarification.
- Do not invent major product requirements.
- Do not silently choose between conflicting architectural decisions.

If existing code conflicts with a requested change:

- Explain the conflict.
- Identify possible solutions.
- Recommend the safest approach.
- Request approval when the decision affects architecture or product behavior.

## 13. Documentation Requirements

Keep documentation synchronized with actual implementation.

Important project changes must be reflected in the relevant documentation.

Do not document planned features as completed features.

Do not invent implementation details.

## 14. Definition of Done

A task is complete only when:

- The requested functionality has been implemented.
- Existing functionality has not been unnecessarily broken.
- Relevant verification has been performed.
- Changes are documented where necessary.
- Remaining limitations are reported.
- No unauthorized architectural decisions have been introduced.

---

## Core Development Principle

Understand the existing project first.

Plan before making significant changes.

Implement only what is required.

Verify before reporting completion.

Preserve the project's architecture, consistency, and long-term maintainability.




Before making any changes to this project, read and follow the instructions in AGENTS.md and README.md.

Treat the GitHub repository as the source of truth. Inspect the existing codebase before implementing anything.

Do not modify unrelated files, introduce major dependencies, or change the approved architecture without permission.

Follow the required task workflow: understand, plan, implement, verify, and report.

If any requirement is unclear or conflicts with the existing architecture, ask for clarification before making significant changes.
