# VIGNO — Session and Account Continuity Protocol

## 1. Purpose

This protocol prevents loss of project state when a conversation ends, an account changes, a model/tool is replaced, or work moves between contributors.

The repository—not an individual account's chat history—is the durable project memory.

## 2. Mandatory start of every session

Before doing any project work:

1. Read root `AGENTS.md`.
2. Read this file.
3. Read the latest relevant entries in `SESSION_LOG.md`.
4. Read the active task handoff under `handoffs/`.
5. Fetch the remote repository and inspect branch, HEAD, status, and recent commits.
6. Compare the current workspace with the recorded handoff.
7. Confirm task ownership and file scope.

If the recorded SHA differs from the current remote, inspect the intervening commits before continuing.

## 3. Mandatory end of every session or account switch

Before handing off, the current contributor MUST:

1. Update the active task handoff.
2. Append a dated entry to `SESSION_LOG.md`.
3. Record branch, base SHA, latest commit SHA, and PR URL/number if any.
4. List every changed/added/deleted path.
5. State whether work is committed, pushed, or still local/uncommitted.
6. Record tests actually run, including failures and skipped checks.
7. Record decisions, open questions, risks, and approvals still required.
8. Record the exact next action in imperative language.
9. Ensure no secret or sensitive data was copied into the log.
10. If there is no active task, explicitly state that and identify the next queued task.

A session is not considered handed off until these updates are complete.

## 4. Switching accounts or tools

The next account/tool must not assume access to the previous account's local workspace or private conversation history.

The next contributor must:
- Pull the repository and verify remote state.
- Read the latest handoff and log.
- Reconstruct local work only from committed/pushed files or an explicitly transferred patch/artifact.
- Never assume an unpushed local change exists in the new account.
- Ask for the missing artifact if the handoff says work was local-only.

## 5. Append-only log policy

`SESSION_LOG.md` is chronological and append-only. Correct a previous entry by adding a new correction entry; do not silently rewrite history.

Keep entries concise but precise. Never log secrets, tokens, database URLs, private user data, or raw authentication payloads.
