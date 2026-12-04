---
name: update-progress
description: Reconcile HAXO task status, verification evidence and resume state after a phase, review or blocker changes.
---

# update-progress

- **Inputs** — Task ID, current branch or evidence location, last result and next action.
- **Context** — Task checkpoint, tasks/INDEX.md, PROGRESS.md and verification results. Load decisions by section only when needed.
- **Procedure** — Verify actual state before updating. Update task evidence first, then evaluate prerequisite evidence and update registry status and summary. Promote to READY only after required inputs are confirmed. Link approved decisions and risks when changed. Distinguish incomplete manual checks from implementation state.
- **Output** — Return reconciled status, blocker or pending evidence, last verified result and the first concrete next action.
- **Checks and stopping conditions** — Do not infer acceptance from generated code. Keep task DONE only when gates, independent review and authorized integration are evidenced. Leave inconsistent or missing inputs open.
