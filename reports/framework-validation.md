# Framework validation

**Date** — 2026-12-04 (Pacific/Auckland)

## Results

| Check | Outcome |
| --- | --- |
| Original scope and traceability | Preserved the 15 task IDs, R01–R16, local references, UI page ownership and original unchecked acceptance criteria. Clarified signed-out acceptance as checking the sign-in gate. |
| Structure and references | Checked all Markdown links within the tracker and its local references. Verified pinned Link source files and line anchors against their Git objects. |
| Dependencies and progress | Compared each spec's task dependencies with the registry. Checked for cycles. Found 0 of 15 done and no eligible READY tasks. |
| Codex configuration | Parsed all five agent files as TOML with the documented required keys. Validated YAML frontmatter and required sections for seven skills. Confirmed the installed CLI exposes `--skip-git-repo-check` and `--sandbox`. |
| Permission boundaries | Reviewed commit, merge, push, deployment, security and destructive-work boundaries. Confirmed preparatory work cannot close a task. Integration and release actions remain subject to explicit approval. |
| Independent review | Fixed readiness promotion, API base/task branch order, read-only review setup, missing parity references and the distinction between early UI preparation and final API integration. |

The installed CLI reported an operating-system permission error during a local `codex debug prompt-input` probe. Live project discovery and named-role spawning in the tracker directory remain unverified. The bundled skill validator needed PyYAML, which was absent. Used Ruby YAML parsing and frontmatter assertions for the static check. Official configuration sources and the explicit file-loading fallback are in the [Codex setup guide](../codex-setup.md).

## Documentation-only exercise

1. **Select.** Read the plan, progress, task registry and M1-01. The real setup evidence leaves M1-01 `BLOCKED`. No task or repository state changed.
2. **Plan with fictional readiness.** When the base, native build, UAT team access and physical kit are marked available in the exercise, M1-01 becomes eligible. The plan traces Link NUS setup, version request and parser. It reuses Cimsense's auth, BLE manager and readiness helper. It scopes UI to the native Nearby Loggers entry and version display, then lists automated, web and two-phone checks.
3. **Resume a fictional interruption.** A checkpoint identifies task M1-01, a fictional branch and base, passing mocked parsing, pending physical results and a stale callback review finding. Resume by validating the branch and real base before acting. Plan a scoped listener teardown fix, rerun the affected tests, request re-review and record the next concrete action.
4. **Evaluate completion.** Required physical results, review resolution and local integration approval are missing from the fictional record. It remains open. The actual task registry and app repos were untouched by the exercise.

Two independent agents reviewed readiness, dependency and approval behavior. No migration implementation, application build, sign-in, simulator scenario or physical test was run. No application repo, firmware or production system was modified by this task.

## Remaining inputs

- Confirm the local HAXO UI integration branch, native sign-in and test team access using the [development commands](../decisions.md#development-sign-in) and availability of an Android phone, iPhone and HAXO-16BT. Then select M1-01 through the tracker.
- Confirm live custom agent and skill discovery in a fresh local Codex session at the tracker root. The explicit fallback can be used in the meantime.
- Confirm a real Link LTD, the API task base and an authorized import environment before the planned Week 2 API work.
