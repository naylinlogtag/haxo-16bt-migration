# Local Git guide

## Branches

Use lowercase, hyphenated branch names. This project reuses Conventional Commit types as branch prefixes. Conventional Commits defines commit messages. The branch pattern below is the migration project's convention.

- **Integration branch** — `feat/haxo-16bt-support`, created from updated `origin/main`.
- **Task branch** — `<type>/<task-id>-<short-summary>`, with the task ID in lowercase. Use the type that best describes the work, such as `feat`, `fix`, `test`, `docs`, or `refactor`.
- **Examples** — `feat/m1-01-native-ble-firmware` for the first feature and `fix/m1-03-reject-incomplete-trip` for a trip decoder fix.

| Branch | Purpose |
| --- | --- |
| `origin/main` | Latest upstream starting point |
| `feat/haxo-16bt-support` | Your local integration branch, created from an updated `origin/main` |
| `feat/m1-01-native-ble-firmware` | Example local task branch, created from the integration branch |
| Next `<type>/<task-id>-<short-summary>` branch | Created from the integration branch after accepted work is integrated |

## Upstream preflight for new UI or API work

Before starting each new Cimsense migration goal or task, run this preflight in the repository that owns it. The UI and API repositories each keep their own local `feat/haxo-16bt-support` integration branch. It applies even when the local integration branch already exists. Do not create the new task branch from a stale integration tip.

1. Run `git fetch origin` to refresh `origin/main`. If the fetch fails, report the error and use the available approval path. Do not treat a cached ref as current.
2. If `feat/haxo-16bt-support` does not exist, create it with `git branch feat/haxo-16bt-support origin/main`. This preserves the current checkout and local edits. If it exists, check it with `git merge-base --is-ancestor origin/main feat/haxo-16bt-support`. Exit code 0 means the branch already includes the fetched upstream tip; exit code 1 means it needs syncing. Diagnose other errors before continuing.
3. If syncing is needed, obtain explicit authorization for the local merge unless it has already been granted. Use a clean checkout of the integration branch. If it can fast-forward, run `git merge --ff-only origin/main`. If the branches have diverged, merge `origin/main` into the integration branch without rewriting the existing HAXO commits. Resolve conflicts and run the affected regression checks before using the merged tip. Do not reset or rebase the integration branch to catch up.
4. Recheck ancestry and record the fetched `origin/main` SHA and the integration tip SHA. Create the new task branch from that verified tip. If authorization or a conflict blocks the sync, record the blocker instead of branching from the stale tip.

Routine task authorization covers fetching, creating a missing local integration branch and creating a scoped task branch or worktree. This preflight does not require rebasing an in-progress task branch.

Use a separate worktree for parallel changes, a dirty checkout or isolation when it helps. A clean, dedicated checkout can serve a serial task. This example assumes the integration branch exists and the example path is free.

```sh
mkdir -p /Users/logtag/Documents/mine/haxo-ui-worktrees
git worktree add -b feat/m1-01-native-ble-firmware \
  /Users/logtag/Documents/mine/haxo-ui-worktrees/haxo-m1-01 \
  feat/haxo-16bt-support
```

Record the base commit when creating the task branch. For review, run `git status --short` and `git diff <base-commit>` in the task worktree. Check any untracked files listed by Git separately. After approval, integrate the task locally from a clean checkout of `feat/haxo-16bt-support`. Use `git merge --ff-only <task-branch>` when the task can fast-forward. If the base moved, review the divergence and resolve it before integration. Start the next task from the updated integration branch.

Keep all migration branches, commits, diffs, and evidence local. Fetching upstream is for refreshing the base. A task alone does not authorize commits, merges, pushes, PRs, publishing, issue updates or deployments. Obtain explicit user authorization for each applicable Git or deployment action. Use a separate task branch in `cimsense-cloud-api` for API-01, API-02 or any separately approved API companion work. Base it on the API integration branch.

## Remove task worktrees after completion

Agents may create Cimsense Cloud UI task worktrees when useful. Before the final handoff for a completed goal, remove each worktree you created for that goal. First confirm the completed changes are integrated locally, save the goal's test evidence in the [tracker evidence folder](test-evidence/README.md), and use `git status --short` to check for outstanding changes or untracked files.

From the main UI checkout, run `git worktree remove <absolute-worktree-path>` without `--force`, then confirm that the path is gone from `git worktree list`. Keep the task branch and commits. Do not remove worktrees owned by the user or other agents. If the worktree is still needed for unfinished work or cannot be removed without losing files, keep it and report why in the handoff.

## Conventional Commits

Use Conventional Commits for new local task commits in the UI and API repos. Use a lowercase type and a short summary. The scope is optional. Use `haxo` for HAXO UI changes or a more specific scope when it helps.

```text
<type>[(scope)][!]: <short summary>
```

Use `feat` for new behavior, `fix` for bug fixes, and types such as `test`, `docs`, or `refactor` when they describe the change. Add `!` or a `BREAKING CHANGE:` footer if the change breaks an existing contract. Add a task reference in a footer when useful, for example `Refs: M1-01`.

```text
feat(haxo): read firmware and protocol versions over BLE
fix(haxo): reject trip downloads with missing pages
test(ltd): cover HAXO-16BT import
```

Before local integration, check the new commit subjects with `git log --format=%s feat/haxo-16bt-support..HEAD` from the task branch. Substitute your actual integration branch name. A fast-forward keeps those commit messages.

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

## Parallel changes and rollback

Record ownership of shared files before assigning independent work. Use separate worktrees for parallel writers. If changes overlap, sequence them and reconcile on the affected task branch. Keep the user's changes intact if conflicts occur. Review the updated diff and rerun affected acceptance and regression checks before approved local integration.

Record the branch and commit boundary so an authorized scoped revert can be reviewed. Check for saved trip, pending upload or logger-state consequences before rollback. A branch rollback cannot undo a device write or remote upload.

[Back to the task workflow](workflow.md)
