@AGENTS.md

## In Claude Code

- `/pa-run <app-slug>` starts, resumes or reports on an app. The skill is in `.claude/skills/pa-run/`.
- Each stage has a subagent in `.claude/agents/`: `pa-intake`, `pa-stories`, `pa-design`, `pa-test-design`, `pa-build-handoff`, `pa-e2e`, `pa-evidence`, plus `pa-reviewer`, `pa-publish` and `pa-build` (the agent build, used only when the profile says an agent builds). They are thin: the substance is in `workflow/`, so change behaviour there and not in the agent files.
- The orchestrator runs in the main conversation, because gates need the person. Authors and the reviewer run as subagents so that each starts with a fresh context.
