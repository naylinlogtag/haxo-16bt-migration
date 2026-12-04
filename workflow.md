# Migration execution workflow

Read [AGENTS.md](AGENTS.md) first. Use [Git workflow](git-workflow.md) for branches and integration, [agent prompts](agent-prompts.md) for handoffs, and [verification](verification.md) for evidence and quality gates.

## One task per run

1. **Select and observe.** Read [PLANS.md](PLANS.md), [PROGRESS.md](PROGRESS.md) and [tasks/INDEX.md](tasks/INDEX.md). Resume active work first by default. Otherwise recheck dependencies and inputs for relevant `TODO` and `BLOCKED` tasks. Promote newly eligible tasks to `READY` when updating progress, then choose the first eligible task in milestone order. For selection-only requests, report proposed transitions without editing. Verify applicable repo instructions. While a full-task prerequisite is pending, use only the explicitly listed preparation slice and confirm its own inputs and scope. The parent task stays TODO or BLOCKED until full readiness. Record the slice and checkpoint in its task.
2. **Analyse legacy.** Trace the actual Link entry point, helpers, contracts, tests and edge cases using `$analyse-legacy`. Record evidenced behavior and unknowns. Load the task's pinned protocol or file reference when relevant.
3. **Plan.** Use `$plan-migration` to map the target boundaries, reusable components, files, parity, risks and verification. Record the plan in the task. Obtain any approval required by [AGENTS.md](AGENTS.md) before dependent work.
4. **Implement.** Use `$execute-migration` for an eligible, assigned task or an explicitly assigned preparation slice from the registry. Record the branch, base, working directory and file ownership. Use a worktree for dirty checkouts or parallel edits when needed. Apply only scoped changes and checkpoint as work proceeds.
5. **Verify.** Use `$verify-parity` and `$regression-testing`. Discover repo commands, compare outcomes against the spec, and record quality gate results, including pending physical work. A task enters `IN_REVIEW` when the diff is reviewable and evidence is available.
6. **Review independently.** Prefer a fresh reviewer agent or session via `$code-review`. Give the reviewer the task ID, base, same worktree, full diff and evidence. Include staged and untracked changes in the review. The implementer does not sign off their own independent review.
7. **Repair and recheck.** Reproduce each valid finding or failed check. Fix the root cause in scope, rerun affected checks and request re-review. As a default, stop after two attempts on the same blocker without new evidence or progress. Record the failure, attempts and next action. Continue unrelated checks where safe.
8. **Complete and hand off.** Resolve review findings, record evidence and reconcile status via `$update-progress`. With explicit approval, integrate locally and verify affected regressions. Mark `DONE` only when all required acceptance, gates and the task definition of done are satisfied. Record the next eligible task.

## Agent coordination

The primary agent assigns specialists and owns shared tracker files. Use Migration Architect and Legacy Analyst for independent design and tracing, Migration Developer for scoped implementation, Test Engineer for independent tests and Code Reviewer for read-only review. Skip extra roles when the primary agent can do the work efficiently. Share the task spec, expected result, exact working directory, relevant refs and permitted writes. Protect the same phone, logger, user account and mutable test environment from overlapping runs.

Start independent tracing, test preparation or review in parallel when their inputs are ready. Give parallel writers distinct file ownership and separate worktrees. If shared components or a dependency overlap, sequence the work. Compare diffs and findings before integration. If the custom profiles are unavailable, use a fresh read-only review session and the same handoff.

## Resume checkpoint

When a phase or status changes, or before yielding, record the task ID, phase, base and branch/worktree, changed areas, last verified commands and results, unresolved review items, blocker or awaiting approval, and the first concrete next action. Link durable evidence in the task and the corresponding summary in [PROGRESS.md](PROGRESS.md). A new session verifies the branch and worktree state before continuing. Keep `IN_REVIEW` while review can proceed with pending manual checks. Use `BLOCKED` when required progress cannot continue and name what would unblock it.
