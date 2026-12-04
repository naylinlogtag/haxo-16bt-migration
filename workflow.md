# Migration execution workflow

Read [AGENTS.md](AGENTS.md) first. Use [Git workflow](git-workflow.md) for branches and integration, [the prompt sequence](agent-prompts.md#one-task-prompt-sequence) for starting a task and replying at human checkpoints, and [verification](verification.md) for evidence and quality gates.

## Agentic workflow overview

This is a human-in-the-loop workflow. The implementation and review agents gather evidence and assess the [quality gates](verification.md#quality-gates). **Human** nodes show when you provide a missing input, make an approval decision, or help with physical verification. Routine work within the agreed scope continues through the agent.

```mermaid
flowchart TD
    A["G1 · Agent checks task readiness"] --> B{"Inputs confirmed?"}
    B -->|Yes| D["G2 · Agent traces Link behavior and plans the change"]
    B -->|Human input needed| C["Human · Confirm missing access, hardware or requirements"]
    C --> A
    B -->|Blocked| W["Agent records blocker and resume point"]

    D --> P{"Plan needs explicit approval?"}
    P -->|No| E["Agent implements in the local task branch"]
    P -->|Yes| Q["Human · Approve, revise or hold the proposed decision"]
    Q -->|Approved| E
    Q -->|Revise| D
    Q -->|Hold| W

    E --> F["G3–G5 · Agent checks code quality, function and parity"]
    F --> G{"Required evidence ready?"}
    G -->|Failure found| H["Agent fixes and reruns affected checks"]
    H --> F
    G -->|Physical check needs help| I["Human · Run or assist with the required phone and logger checks"]
    I -->|Results available| F
    I -->|Unavailable| W
    G -->|Other evidence pending| W
    G -->|Yes| J["G6 · Independent reviewer checks the diff and evidence"]
    J -->|Findings to fix| H
    J -->|Exception proposed| X["Human · Explicitly accept the finding or request a fix"]
    X -->|Fix required| H
    X -->|Accepted and recorded| K
    J -->|Cleared| K["G7 · Agent checks traceability and presents merge evidence"]

    K --> L["Human · Authorize the local merge or hold it"]
    L -->|Approved| M["Integrate locally and verify affected regressions"]
    L -->|Hold| W
    M -->|Checks fail| W
    M -->|Required checks pass| N["Agent records integration evidence and marks DONE"]

    classDef human fill:#fff1cf,stroke:#8a5700,color:#2d1a00,stroke-width:2px
    class C,Q,I,X,L human
```

- **G1–G2 · Before implementation.** Confirm inputs the agent cannot verify. Approve any decision covered by the [project approval rules](AGENTS.md#execution-and-completion), including major scope or architecture changes, breaking API changes and destructive work.
- **G3–G5 · During verification.** Help with physical checks when needed. The task records the actual result for each required platform. Independent review can start while hardware evidence is pending. Missing evidence keeps the affected gate open and blocks completion.
- **G6–G7 · Before local integration.** Read the independent review and evidence summary. Explicitly accept any proposed exception you agree to, or ask for a fix. Authorize the local merge after the required evidence is available. The agent records the integration and regression results before marking `DONE`.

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
