# Agent prompts

Use these prompts from the tracker root with [AGENTS.md](AGENTS.md). Replace placeholders with real task IDs, local paths and SHAs. Keep credentials out of prompts.

| Use | Prompt |
| --- | --- |
| Analyse the project | Read AGENTS.md and PLANS.md. Use `$analyse-legacy` on the relevant reference flows. Summarize architecture, parity risks and open questions without edits to application files. |
| Select next task | Read AGENTS.md, PLANS.md, PROGRESS.md and tasks/INDEX.md. Recheck TODO and BLOCKED prerequisites. Report proposed READY transitions and the first eligible task, or the exact blocking inputs. Do this as selection only. |
| Plan a task | Read AGENTS.md and the spec for <task ID>. Use `$plan-migration` and record the affected files, parity baseline, risks, checks and approval needs. Stop at the plan. |
| Execute M1-01 or another task | Use AGENTS.md and `$execute-migration` for <task ID>. Confirm eligibility and the local base. Scope the work to the spec, follow the UI/API rules and record the worktree and evidence. Stop at review pending any required approval or manual check. |
| Execute independent tasks | Read AGENTS.md and the registry. Apply `$execute-migration` to the eligible tasks <IDs>. Before delegating, assign separate worktrees and non-overlapping files. Keep shared hardware and integration sequential. |
| Verify parity | Read AGENTS.md and <task ID>. Use `$verify-parity` to compare the observed behavior with the pinned Link baseline. Update evidence and record unverified cases and approved differences. |
| Independent review | Use AGENTS.md and `$code-review` on <task ID>, <worktree>, <base SHA> and its evidence. Review the local diff and report severity, file/line and missing checks. Leave application files untouched. |
| Repair a failure | Use AGENTS.md and `$execute-migration` on <task ID>. Fix the agreed finding in the same worktree. Rerun affected checks with `$regression-testing` and request re-review if needed. |
| Resume interrupted work | Read AGENTS.md, PLANS.md, PROGRESS.md and <task ID>. Use `$update-progress` to verify the recorded state against the worktree. Resume the next action only with the current scope and authorization. |
| Review milestone completion | Read AGENTS.md and PLANS.md. Use `$verify-parity` and `$update-progress` to reconcile the milestone with task, evidence and review status. List remaining exit criteria. |
| Final regression | Read AGENTS.md and QA-01. Use `$regression-testing` and the R01–R16 matrix. Record actual results and clearly label physical checks still needed. |
| Progress report | Read AGENTS.md and use `$update-progress` for the registry, active task evidence and next eligible work. Report completed, blocked and pending verification separately. |
