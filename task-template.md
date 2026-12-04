# Task ID and title

**Milestone and priority** — Link the [task registry](tasks/INDEX.md).

**Status and blockers** — Recorded in the registry.

**Required capabilities and inputs** — Name confirmed and pending inputs.

**Estimated complexity and parallel execution** — Record a planning estimate, dependencies and file or hardware ownership.

**Repository** — Name of the repository

**Requirements** — Rxx

**Depends on** — Link to task or name the dependency

## Context

Link the plan, governing decisions, reference revision and target repository instructions.

## Goal

Describe the user-facing outcome in one sentence.

## Scope

Name the operation, relevant code paths, and any constraints.

## UI pages

Name each new page, existing page section, dialog or control this task owns. State which other task owns related UI. If this task has no UI changes, name the consuming or tested screens.

## Implementation details

List the expected behavior, integration points and important edge cases.

## Code references

- LogTag Link source at the relevant commit. Explain which behavior to preserve or compare.
- Cimsense source on the target branch. Explain which existing code or conventions to reuse.
- Firmware, simulator or LTD source, if applicable.

## Acceptance checklist

- [ ] Describe a result a reviewer can verify.
- [ ] Record hardware checks separately for Android and iOS where required.

## Coding standards and local review

- [ ] Review the diff against the [Cimsense UI coding standards](coding-standards.md) or the [API task rules](api-workflow.md), as applicable.
- [ ] Record verification commands, outcomes, and reasons for pending checks. Resolve and record review findings before local integration.

## Verification strategy

List automated, simulator, integration and physical checks that apply. Record expected and observed results, executable commands or manual steps, and evidence type.

## Risks and edge cases

List relevant risks, failure paths and required approvals.

## Progress and decisions

- Phase, last verified action and next action
- Dependencies, review findings and outstanding manual checks
- Discoveries and links to decision records

## Definition of done

Specify the task's completion evidence and applicable [quality gates](verification.md#quality-gates). Confirm independent review and any authorized integration. Update the task registry and progress summary.

## Local handoff and evidence

- Base commit, task branch and worktree
- Commit SHA and Conventional Commit subject, or status of uncommitted changes
- Changed files and summary
- Code references used and behavior preserved or intentionally changed
- Coding-standard review outcome
- Commands and outcomes
- Android, iOS or simulator results and local evidence paths
- Review findings, pending checks and next action
