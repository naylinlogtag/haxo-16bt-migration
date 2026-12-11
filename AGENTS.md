# HAXO-16BT migration

Use this tracker to migrate the agreed Android and iOS HAXO-16BT behavior from LogTag Link to Cimsense Cloud UI. Preserve legacy behavior where required by the plan and record approved differences. Keep UI, API and verification work local.

## Start here

1. Use [the task index](tasks/INDEX.md) and [milestone plan](PLANS.md) to select a task. Resume from that task file and read only the prerequisites needed for readiness.
2. Read that task, [the execution workflow and flowchart](workflow.md#agentic-workflow-overview) and the relevant implementation repo's applicable `AGENTS.md` files and configuration. Apply [UI coding standards](coding-standards.md) or the [API guide](api-workflow.md).
3. Open the task's pinned Link sources and relevant target sources. Load the [firmware, simulator or LTD map](README.md#local-haxo-references) only for tasks that need them. Use [agent prompts](agent-prompts.md) to invoke the relevant skill.

## Repository locations

- **LogTag Link legacy reference** — `/Users/logtag/Documents/LogTag-Link`, branch `release/1.2.0`. Inspect it read-only using Git references so the current checkout stays in place. Use task-pinned commits for reproducible comparisons and record relevant differences found on the release branch.
- **Cimsense Cloud UI implementation** — `/Users/logtag/Documents/cimsense-cloud-ui`. Before starting each new UI migration goal or task, complete the [upstream preflight](git-workflow.md#upstream-preflight-for-new-ui-or-api-work). Create the task branch only after the local HAXO integration branch includes the freshly fetched `origin/main`. See [Git workflow](git-workflow.md) and the [native development commands](decisions.md#development-sign-in).

- **Cimsense Cloud API implementation** — `/Users/logtag/Documents/cimsense-cloud-api`. Apply the same upstream preflight against the API repository and follow the [API task guide](api-workflow.md).

## Engineering boundaries

- For HAXO screens, preserve the in-scope LogTag Link user flow and controls, but use Cimsense Cloud UI's components, colors, typography and design patterns. Follow [HAXO UI parity](coding-standards.md#haxo-ui-parity).

- Treat LogTag Link and the pinned firmware as read-only references. Implement app features in `cimsense-cloud-ui`. Use `cimsense-cloud-api` for the LTD import task or separately approved API changes. Treat the listener as reference-only in this plan.
- Stay within the assigned UI, API and test scope. Preserve other callers and user changes. Avoid unrelated refactoring, invented API or protocol behavior, silent feature removal, unverified behavior changes and disabled tests.
- Follow the [local Git guide](git-workflow.md). Before the final handoff for a completed UI goal, [remove any task worktrees you created for it](git-workflow.md#remove-task-worktrees-after-completion). Task authorization permits creating the missing default local integration branch and scoped task branch or worktree. Use [ADB for Android checks](verification.md#android-verification-with-adb). Commits, merges, pushes, publishing and deployments require explicit authorization. Protect credentials, tokens and confidential data. Keep sensitive sign-in material out of everyday agent context, commits, logs, prompts, and reports.

## Execution and completion

- Follow the [approval-first workflow](workflow.md#one-task-per-run): present the plan and wait for approval; implement with minimal checks; complete a focused self-review; wait for human physical acceptance; run full verification; obtain local merge authorization; then update progress.

- Use one agent for the entire task. Do not spawn or delegate. Follow the [focused check rules](workflow.md#one-agent-and-focused-checks) and reuse valid evidence.
- Obtain explicit approval for major architecture or scope changes, breaking API changes, firmware or protocol changes, persisted format changes, destructive work, production deployment and security-sensitive decisions. Continue routine in-scope work and record open technical questions.
- Use the [quality gates and hardware checklist](verification.md). Record actual commands, artifact locations and results. Separate simulated from physical verification. Update only the active task file for routine progress. Link screenshots and logs stored in the evidence folder; do not duplicate status in the index, progress report or Confluence.
- Mark `DONE` only after required acceptance, parity, checks, review, documentation and authorized local integration are complete. Leave missing evidence or approvals visible.
