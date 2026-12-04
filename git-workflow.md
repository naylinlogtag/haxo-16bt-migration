# Local Git guide

## Branches

The suggested name for the local UI integration branch is `haxo-16bt-support`. Use your actual branch name in the commands and prompts if you choose a different one.

| Branch | Purpose |
| --- | --- |
| `origin/main` | Latest upstream starting point |
| `haxo-16bt-support` | Your local integration branch, created from an updated `origin/main` |
| `haxo/m1-01-native-ble-firmware` | Example local task branch, created from the integration branch |
| Next `haxo/…` branch | Created from the integration branch after accepted work is integrated |

The user creates the integration branch. Run these setup commands in `/Users/logtag/Documents/cimsense-cloud-ui`. Creating the branch with `git branch` leaves the current checkout in place, including its existing `package-lock.json` edit.

```sh
git fetch origin && git branch haxo-16bt-support origin/main
```

Use a separate worktree for parallel changes, a dirty checkout or isolation when it helps. A clean, dedicated checkout can serve a serial task. This example assumes the integration branch exists and the example path is free.

```sh
mkdir -p /Users/logtag/Documents/mine/haxo-ui-worktrees
git worktree add -b haxo/m1-01-native-ble-firmware \
  /Users/logtag/Documents/mine/haxo-ui-worktrees/haxo-m1-01 \
  haxo-16bt-support
```

Record the base commit when creating the task branch. For review, run `git status --short` and `git diff <base-commit>` in the task worktree. Check any untracked files listed by Git separately. After approval, integrate the task locally from a clean checkout of `haxo-16bt-support`. Use `git merge --ff-only <task-branch>` when the task can fast-forward. If the base moved, review the divergence and resolve it before integration. Start the next task from the updated integration branch.

Keep all migration branches, commits, diffs, and evidence local. Fetching upstream is for refreshing the base. A task alone does not authorize commits, merges, pushes, PRs, publishing, issue updates or deployments. Obtain explicit user authorization for each applicable Git or deployment action. API-01 uses a separate local branch in `cimsense-cloud-api` because it changes a different repo.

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

Before local integration, check the new commit subjects with `git log --format=%s haxo-16bt-support..HEAD` from the task branch. Substitute your actual integration branch name. A fast-forward keeps those commit messages.

[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/)

## Parallel changes and rollback

Record ownership of shared files before assigning independent work. Use separate worktrees for parallel writers. If changes overlap, sequence them and reconcile on the affected task branch. Keep the user's changes intact if conflicts occur. Review the updated diff and rerun affected acceptance and regression checks before approved local integration.

Record the branch and commit boundary so an authorized scoped revert can be reviewed. Check for saved trip, pending upload or logger-state consequences before rollback. A branch rollback cannot undo a device write or remote upload.

[Back to the task workflow](workflow.md)
