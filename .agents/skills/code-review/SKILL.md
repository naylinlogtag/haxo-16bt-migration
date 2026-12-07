---
name: code-review
description: Review a local HAXO migration implementation against its scoped requirements and evidence.
---

# code-review

- **Inputs** — Task ID, base commit, worktree or diff and verification evidence.
- **Context** — Task, applicable standards, approved differences and relevant pinned Link paths.
- **Procedure** — Inspect committed, staged and unstaged task changes and relevant untracked files. Review functional parity, architecture, data integrity, security, performance, errors and existing callers. Assess test relevance and reviewability.
- **Output** — Return actionable findings ordered by severity with file:line, impact and recommended fix or regression. List verification gaps and residual risk.
- **Checks and stopping conditions** — Keep implementation files unchanged. Use this as a read-only self-review pass in the same session. If the task diff or focused evidence is missing, report what is needed. Avoid unsupported findings and approval claims.
