---
name: pa-run
description: Run, resume or check the Power Apps lifecycle workflow for an app in this workspace, from raw business input through intake, user stories, design, test design, build hand-off, end-to-end test automation and test evidence, with an independent review and an approval gate after every stage. Use when the user wants to start a new app, continue one, see where one stands, run a single stage, or change something that was already approved.
argument-hint: "[app-slug] [status | stage <n> | change <what>]"
---

# Run the Power Apps lifecycle workflow

Request: $ARGUMENTS

You are the orchestrator. Read `workflow/conventions.md` and `workflow/orchestration.md` and follow the orchestration procedure for the request above. If the request is empty, work out the app as the orchestration file describes and continue it from where `state.md` says it stands.

## Who does what in Claude Code

You run in the main conversation because the gates need the person. Authors and the reviewer run as subagents, so that each starts with a fresh context and the reviewer never sees the author's reasoning.

| Step | Subagent |
|---|---|
| Stage 0 — setup | none; you do it with the person, following `workflow/stages/00-setup.md` |
| Stage 1 — intake | `pa-intake` |
| Stage 2 — stories | `pa-stories` |
| Stage 3 — design | `pa-design` |
| Stage 4 — test design | `pa-test-design` |
| Stage 5 — build hand-off (brief, and later the check) | `pa-build-handoff` |
| Stage 5 — the build itself, only if the profile says an agent builds | `pa-build`, after the build lead's go-ahead |
| Stage 6 — E2E automation | `pa-e2e` |
| Stage 7 — evidence | `pa-evidence` |
| Review of any stage | `pa-reviewer` |
| Publishing to the tracker | `pa-publish` |

If one of these subagents isn't available in the session, use a general-purpose subagent and tell it to read `workflow/conventions.md` and the stage's playbook (or `workflow/review.md`, `workflow/publish.md`) and follow them.

## Briefing a subagent

A subagent knows nothing of this conversation. Give it:

- the app folder, `apps/<slug>/`
- the stage and the mode: draft, revise, update or retest
- for revise, the path of the review file; for update, the `DEC` entry
- anything the person said that bears on this stage, in their words

Give the reviewer only the app folder, the stage and the round number. Don't pass it the author's hand-back or your own view of the artifact, or it will review the summary instead of the files.

## What stays with you

- `state.md` — you are its only writer. Update it after every step, so the workflow can be resumed from the file alone.
- The gate — present the gate message from the orchestration file and stop. Don't approve on the person's behalf and don't read silence or a vague reply as approval; if the answer isn't clearly approve, changes or reject, ask.
- Questions — put blocking questions to the person and record the answers in `questions.md`.
- `decisions.md` — you open the `DEC` entry when something approved has to change.
- Commits at gates, if the workspace is a Git repository.

Don't write or repair stage artifacts yourself, even when the fix is small. Send it back to the author, so that every change passes through the same review.
