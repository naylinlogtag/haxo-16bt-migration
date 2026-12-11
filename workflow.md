# Migration execution workflow

Read [AGENTS.md](AGENTS.md) first. Use [Git workflow](git-workflow.md) for branches and integration, [the prompt sequence](agent-prompts.md#one-task-prompt-sequence) for starting a task and replying at human checkpoints, and [verification](verification.md) for evidence and quality gates.

## Agentic workflow overview

The human owns plan approval, physical acceptance, and local merge authorization. Those are separate decisions.

```mermaid
flowchart TD
    A["Agent investigates and present the implementation plan"] --> B{"Human approves plan?"}
    B -->|Revise| A
    B -->|Approve| C["Implement locally and run minimal checks"]
    C --> D["Agent self-reviews code and Link parity"]
    D -->|Findings| E["Fix and rerun focused checks"]
    E --> D
    D -->|Clear| F{"Human tests on physical devices"}
    F -->|Adjust| E
    F -->|Approve| G["Agent runs full verification; human provides physical screenshots"]
    G -->|Code changes needed| E
    G -->|All required checks pass| H{"Human authorizes local merge?"}
    H -->|Authorize| I["Merge locally, recheck affected regressions and update progress"]
```

## One task per run

1. **Investigate and present the plan (G1–G2).** Read the active task and its checkpoint. Consult the index and prerequisite statuses only as needed. Check dependencies, readiness, the actual Link behavior, pinned references, Cimsense integration points and existing tests. Present the proposed changes, parity expectations, risks, minimal checks, full verification and hands-on scenarios. **Stop and wait for explicit plan approval before implementation.**
2. **Implement and run minimal checks.** Implement the approved scope locally. Run only a diff check and focused checks needed to catch obvious issues and make the change reviewable. Do not run the full verification pass yet.
3. **Self-review and fix (G6).** The same agent reviews the task diff against the approved plan, Link parity and Cimsense standards. Include relevant untracked files. Fix findings and rerun only affected focused checks. Record that this was self-review, not independent review.
4. **Hand off for human physical acceptance.** Give the user the tested build or install instructions, the physical scenario checklist and expected outcomes. The user tests on the devices, requests adjustments or approves. For code adjustments, repeat focused checks and self-review before returning the revised build to the user. **Wait for human acceptance before running full verification.**
5. **Run full verification (G3–G5).** After human acceptance, the agent runs all required automated, build, simulator, integration and parity checks for the task. The user performs the required hands-on physical checks and captures screenshots; agents may help collect logs and organize the supplied evidence. Reuse the user's earlier physical checks if they cover the checklist on the unchanged build and have evidence. Keep any missing check pending. If verification requires a code fix, return to review and re-confirm affected physical behavior with the user.
6. **Request local merge authorization and update progress (G7).** Present the final review and verification evidence. Obtain explicit authorization before the local merge, and before any commit not already authorized. Merge locally, rerun affected regressions, save evidence outside the task worktree, and remove the worktree according to the Git guide. Update only the task file. Mark `DONE` only after the required checks and integration pass.

## UI and API work in the same task

Identify the owning repo during planning. Use the [shared Git preflight](git-workflow.md#upstream-preflight-for-new-ui-or-api-work) in each affected repo. The UI and API each have a local `feat/haxo-16bt-support` integration branch based on their own `origin/main`. Use separate task branches and worktrees for cross-repo changes, and record both base commits. Copy only the ignored local settings needed for testing, such as the UI login prefill or API Development settings.

When UI work depends on an API change, present the contract, affected repositories, order of work and verification in the plan. Obtain explicit approval for API changes before implementing them. Verify the API contract in a local or authorized test environment before relying on it for integrated UI acceptance. Keep the same checkpoints for minimal checks, self-review, applicable hands-on acceptance, full verification and authorized local integration. Use [API-specific checks](api-workflow.md) for server work and record separate evidence for each repo. For native tests against the local API, follow the [physical iPhone setup](api-workflow.md#run-the-local-api-with-a-physical-iphone). For an API-only task, agree on the applicable acceptance test, such as a real fixture import or a signed-in API flow.

**M2-01 has an API companion.** The profile API must allow HAXO-16BT profile creation and updates while preserving BLE-only deployment. Verify that every HAXO setting and all four alarm slot intents round-trip before closing M2-01. Keep this work separate from API-01 LTD import. See the [M2-01 API checkpoint](tasks/M2-01-profiles.md#api-companion).

## One agent and focused checks

- Use one agent for investigation, planning, implementation, self-review, verification and handoff. Do not spawn sub-agents or open a separate review session for the normal workflow. Use high reasoning only during implementation and low reasoning for other phases where the setting can be changed.
- Start from the saved checkpoint. Read only the task and directly relevant files. Batch independent reads and keep command output focused. Reuse the plan, evidence and prior results rather than repeating them.
- Before physical acceptance, run only a diff check and the smallest targeted check needed for the change. In full verification, run task-required checks not already evidenced on the same code, build and environment. Rerun checks only if their inputs changed, a result is missing, or the task explicitly requires a post-merge run. For documentation-only changes, review the diff and run `git diff --check`; skip app tests, lint and builds.
- Keep one checkpoint with decisions, results, evidence links and the next action. Update only the active task file at handoff or when status, evidence or a blocker changes.

## Resume checkpoint

When a phase or status changes, or before yielding, record the task ID, phase, base and branch/worktree, changed areas, last verified commands and results, unresolved review items, blocker or awaiting approval, and the first concrete next action. Link durable evidence from the active task file. Compile a cross-task summary from task files only when requested; update Confluence only on request. A new session verifies the branch and worktree state before continuing. Keep `IN_REVIEW` while review can proceed with pending manual checks. Use `BLOCKED` when required progress cannot continue and name what would unblock it.
