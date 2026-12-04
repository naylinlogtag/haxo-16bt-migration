---
name: regression-testing
description: Run and document focused HAXO migration regression checks or the QA-01 acceptance pass.
---

# regression-testing

- **Inputs** — Task ID, changed areas, working directory and available test resources.
- **Context** — Task, verification.md, installed toolchain and the repo's actual scripts or CI.
- **Procedure** — Map changed files to nearby callers and tests. Run applicable static, unit, integration and platform checks. Include failure, recovery and compatibility cases from the task.
- **Output** — Record commands, inputs, exit results, evidence links and manual checks outstanding. Update the task or report when assigned.
- **Checks and stopping conditions** — Keep credentials out of output and use approved test targets only. Report environment and baseline failures separately. Hardware success requires a recorded physical run.
