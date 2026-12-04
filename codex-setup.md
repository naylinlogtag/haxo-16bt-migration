# Codex setup for the tracker

Open a local Codex session at the tracking folder itself. Run Codex from the tracker root so it can discover the project instructions, skills and agent profiles. An example read-only selection prompt:

```sh
codex exec --sandbox read-only -C /Users/logtag/Documents/mine/haxo-16bt-migration \
  'Read AGENTS.md and select the next eligible task. Plan only.'
```

`AGENTS.md`, `.codex/agents/*.toml` and `.agents/skills/*/SKILL.md` follow the native Codex conventions. Role instructions describe expected behavior. The parent session controls actual sandboxing and access. Use a separate read-only session when technical enforcement matters. No global or app-repo configuration is needed for this tracker. [Codex AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) · [Custom agents](https://learn.chatgpt.com/docs/agent-configuration/subagents) · [Skills](https://learn.chatgpt.com/docs/build-skills)

The Markdown plan, task registry, state, evidence and decision files are tracker conventions. The tracker does not run or synchronize tasks automatically. Give workers launched from another work directory the absolute paths to this tracker, the assigned task and applicable guidance. If project-specific role or skill discovery is unavailable on the client, open the corresponding local file explicitly and use the same workflow. Avoid copying the tracker into any application repo.
