---
name: execute-migration
description: Implement or repair one approved Cimsense HAXO migration task in its local branch or worktree.
---

# execute-migration

- **Inputs** — Task ID, scope, base or worktree and any approved plan or findings.
- **Context** — AGENTS.md, task, workflow, progress and target repo standards.
- **Procedure** — Use the canonical workflow. Check the worktree for user changes, implement in scope, and checkpoint progress. For a preparation slice, verify its own inputs and assignment. Keep the parent task status tied to full readiness. Run the applicable parity and regression checks. Return at review when handoff is ready.
- **Output** — Update the task with the diff summary, evidence, remaining verification and the next concrete action.
- **Checks and stopping conditions** — Task authorization permits scoped local branch and worktree setup. Obtain explicit approval for commits, merges, pushes, deployments and other external mutations. Do not invent contracts. Follow the workflow repair limit and report unresolved blockers. Completion requires review and required evidence.
