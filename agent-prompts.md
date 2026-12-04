# Agent prompts

Use these prompts from the tracker root with [AGENTS.md](AGENTS.md). Replace placeholders with real task IDs, local paths and SHAs. Keep credentials out of prompts.

## One-task prompt sequence

Start with the first prompt in a Codex session opened at the tracker root. Keep that session for replies, fixes and verification. Use each checkpoint prompt only when it applies.

### 1. Start or resume the task

```text
Read AGENTS.md and follow workflow.md for one task. Use <task ID>
or select the next eligible task if I did not specify one. Resume
the recorded checkpoint if that task is already active.

Check readiness, create missing local branches and a task worktree
as described in git-workflow.md, then plan, implement and verify
within scope. Prefer ADB for Android checks. Request independent review
when ready. If a reviewer agent is
unavailable, give me the task file, worktree, base SHA and evidence
for a fresh review session.

Update the task and PROGRESS.md. Pause for missing inputs, required
approvals or physical tests you cannot perform. Keep all work local.
Stop before committing or merging and ask for the relevant approval.
```

### 2. Reply at the human checkpoints

| When | What to paste |
| --- | --- |
| **G1 · Missing input** | Confirmed for <task ID>: <branch, environment, access or hardware details>. Recheck readiness and record anything still missing. |
| **G2 · Approval needed** | I approve <specific decision and scope> for <task ID>. Record the decision and proceed within that scope. |
| **G4–G5 · Physical result** | For <task ID>, on <phone/OS>, build <build>, logger <serial/firmware>, I ran <check>. Result: <observed behavior>. Evidence: <local path>. Record this result and leave other required checks open. |
| **G6 · Review found a problem** | Fix <finding ID or file and line> in the same task worktree. Rerun affected checks and request re-review. Update the evidence. |
| **G6 · Review proposes an exception** | I explicitly accept <specific finding and reason> for <task ID>. Record the decision and identify any required check still open. |
| **G7 · Local commit or merge** | I authorize <local commit or local merge> for <task ID> on <task branch>. For a merge, use <integration branch> after verifying the required evidence and review. Run affected post-merge checks and update the task and PROGRESS.md. |
| **Any gate · Hold** | Hold <task ID> at <gate>. Record the reason, branch or worktree, last verified result and next action in the task and PROGRESS.md. |

If Codex asks for independent review in a fresh session, use **Independent review** below. Bring the findings back to the implementation session. When returning after an interruption, use **Resume interrupted work** with the same task ID and worktree. G7 approval applies to the operation you name. Give separate approval for any further Git action.

## Standalone prompts

Use these when you want a specific phase, a fresh reviewer, or a progress summary.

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
