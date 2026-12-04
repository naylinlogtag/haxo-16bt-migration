---
name: analyse-legacy
description: Trace existing LogTag Link HAXO behavior for a migration task and produce an evidence-backed baseline.
---

# analyse-legacy

- **Inputs** — Task ID or feature and pinned source revisions.
- **Context** — Task scope and code references. Load the firmware or LTD map only for affected formats or wire behavior.
- **Procedure** — Trace the real entry point through calls, state, storage and failure paths. Use tests and fixtures for extra evidence. Separate observed behavior, known limitations and unknowns.
- **Output** — Return the path and symbol or line, inputs, outputs, contracts, side effects and edge cases. Record relevant findings in the task if assigned.
- **Checks and stopping conditions** — Keep source and firmware read-only. If the source or fixture is unavailable, identify the gap and stop that part. Verify source pointers and label any inference.
