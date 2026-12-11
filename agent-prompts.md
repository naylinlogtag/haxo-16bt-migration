# Agent prompts

Use these prompts from the tracker root with [AGENTS.md](AGENTS.md). Replace placeholders with real task IDs, local paths and SHAs. Keep credentials out of prompts.

## One-task prompt sequence

Start with the first prompt in a Codex session opened at the tracker root. Keep that session for replies, fixes and verification. Use each checkpoint prompt only when it applies.

### 1. Start or resume the task

```text
Read AGENTS.md and workflow.md. Resume the recorded checkpoint or pick the next
eligible task. Investigate the task, Link behavior, Cimsense code, dependencies
and test requirements. Identify the owning repo and any API companion. For API
work, read api-workflow.md and use the API integration branch and test gates.
Present the implementation plan and wait for my approval.
Do not start implementation before I approve.
```

### 2. Reply at the human checkpoints

| Checkpoint | Example reply |
| --- | --- |
| Plan | Approve this plan. Implement it locally and run only minimal checks before self-review. |
| Self-review | Review your diff against Link parity and fix the findings. |
| Physical acceptance | I tested the build. Make these adjustments, or: I approve. Run full verification. I will provide physical results and screenshots. |
| Local integration | I authorize the local merge of this reviewed and verified task. Record the result and update progress. |

Use one agent and no separate review session. If resuming, pick up from the last recorded approval rather than treating the next approval as implied.

## Standalone prompts

Use these when you want a specific phase, a fresh reviewer, or a progress summary.

| Use | Prompt |
| --- | --- |
| Analyse the project | Read AGENTS.md and PLANS.md. Use `$analyse-legacy` on the relevant reference flows. Summarize architecture, parity risks and open questions without edits to application files. |
| Select next task | Read AGENTS.md, the task index and the relevant task statuses. Recheck TODO and BLOCKED prerequisites. Report proposed READY transitions and the first eligible task, or the exact blocking inputs. Do this as selection only. |
| Plan a task | Read AGENTS.md and the spec for <task ID>. Use `$plan-migration` and record the affected files, parity baseline, risks, checks and approval needs. Stop at the plan. |
| Execute M1-01 or another task | Use AGENTS.md and `$execute-migration` for <task ID>. Start only after human plan approval. Implement the approved scope and run minimal checks, then self-review the diff. Wait for human physical acceptance before full verification. |
| Execute independent tasks | Read AGENTS.md and the registry. Apply `$execute-migration` to the eligible tasks <IDs>. Before delegating, assign separate worktrees and non-overlapping files. Keep shared hardware and integration sequential. |
| Verify parity | Read AGENTS.md and <task ID>. Use `$verify-parity` to compare the observed behavior with the pinned Link baseline. Update evidence and record unverified cases and approved differences. |
| Self-review | Use AGENTS.md and `$code-review` on <task ID>, <worktree>, <base SHA> and its evidence. Review the local diff and report severity, file/line and missing checks. Leave application files untouched. |
| Repair a failure | Use AGENTS.md and `$execute-migration` on <task ID>. Fix the agreed finding in the same worktree. Rerun only affected focused checks and review the fix. |
| Resume interrupted work | Read AGENTS.md and <task ID>. Use `$update-progress` to verify the recorded state against the worktree. Resume the next action only with the current scope and authorization. |
| Review milestone completion | Read AGENTS.md and PLANS.md. Use `$verify-parity` and `$update-progress` to reconcile the milestone with task, evidence and review status. List remaining exit criteria. |
| Final regression | Read AGENTS.md and QA-01. Use `$regression-testing` and the R01–R16 matrix. Record actual results and clearly label physical checks still needed. |
| Progress report | Read AGENTS.md and use `$update-progress` for the registry, active task evidence and next eligible work. Report completed, blocked and pending verification separately. |
