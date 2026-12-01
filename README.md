# Power Apps lifecycle workflow

An agent workflow that takes a Power Apps project from raw business input to test evidence: intake, user stories with acceptance criteria, solution design, test design, build hand-off, end-to-end test automation, and a test report with a traceability matrix. Each stage is written by one agent, checked by a second, and approved by a person before the next stage builds on it.

There is no application code here. The workflow is Markdown — playbooks, templates and thin agent definitions — so it can be read, changed and versioned like any other document, and used with different coding agents.

## The stages

| # | Stage | What the agent produces | Who approves |
|---|---|---|---|
| 0 | Setup | The app's profile: app type, data platform, people, tracker, environments | whoever starts the app |
| 1 | Intake | Scope, personas, assumptions and open questions from your raw input | Business owner |
| 2 | Stories | User stories with Given/When/Then acceptance criteria, each with an ID | Product owner |
| 3 | Design | Data model, security roles, screens or forms, flows, integrations | Solution architect |
| 4 | Test design | Test plan and test cases, at least one per acceptance criterion | QA lead |
| 5 | Build hand-off | A build brief. Your makers build and the workflow waits, or, for a model-driven app, a build agent builds after your go-ahead. Either way the result is checked against the design | Build lead |
| 6 | E2E automation | Automated tests (Playwright by default) run against the built app; failures logged as defects | QA lead |
| 7 | Evidence | Traceability matrix, test report from the real run, release notes | Release owner |

## Starting an app

1. Open this folder in your coding agent. Any agent that can read the files and run commands will do: Claude Code, Codex, Copilot, Gemini or another.
2. Tell it to start:

   > Follow AGENTS.md: start a new app called <app-name>

   For a new app the agent asks a few setup questions and creates `apps/<app-name>/`.
3. Put what you have from the business into `apps/<app-name>/input/` — notes, emails, transcripts, screenshots, the spreadsheet the app replaces — or paste it into the conversation.
4. The agent works through the stages. After each one you get a short gate message: what was produced, what the reviewer found, what you should decide. Reply *approve*, *changes: …* or *reject: …*.

To pick up later, say "Follow AGENTS.md: continue <app-name>"; the agent continues from `apps/<app-name>/state.md`. "Follow AGENTS.md: where does <app-name> stand?" only reports.

## What you need before the later stages

Stages 1 to 4 need nothing but your input and your answers. Before stage 6 can run, these must exist, and the agent cannot create them for you:

- a test environment with the built app in it
- a dedicated test account for each role, able to sign in without a person present
- the test accounts' credentials available to the agent's session as environment variables, never in a file
- seed data in the test environment

For publishing to a tracker, the agent's session needs a connection to it, for example an MCP server for Azure DevOps, Jira or GitHub.

## Adapting it to a setup

**Per app:** `apps/<app>/profile.md` holds everything that differs between setups — app type, data platform, languages, who approves what, licensing and connector constraints, environments, test accounts, tracker. Every stage reads it, and a stage that needs a value that is still open stops and asks.

**Per organisation:** change the files in `workflow/`. The templates define what each document looks like, the checklists in the stage playbooks define what "good" means for you, and the conventions define IDs and gates. The agent files in `.claude/agents/` only point at these.

**Gates:** every gate starts as a human approval. Once a stage has proven reliable on real work, its approver can set it to `auto` in the profile; it is then approved without waiting when the review passes and no blocking question is open.

## What differs between coding agents

The playbooks in `workflow/` are the same for every agent, and `AGENTS.md` is their entry point. What differs is how the author and the reviewer of a stage get a fresh context:

- An agent that can start other agents does it itself. Claude Code is already wired up: its subagents are in `.claude/agents/`, and `/pa-run <app-name>` stands for the prompts above (`/pa-run <app-name> status` only reports).
- With an agent that cannot, you run each stage and each review in a new session. `AGENTS.md` has the one-line instruction for each.

## What's where

```
AGENTS.md            guide for agents
CLAUDE.md            Claude Code additions
workflow/
  conventions.md     layout, IDs, statuses, gates, change control
  orchestration.md   how an app is moved through the stages
  review.md          how a stage is reviewed
  publish.md         how approved work is copied to a tracker
  stages/            one playbook per stage
  templates/         the shape of every document
.claude/
  agents/            one subagent per stage, plus reviewer and publisher
  skills/pa-run/     the /pa-run command
apps/<app>/          one folder per app, created by setup
```

## Good to know

- Keep this folder under version control. The agent commits at each gate if it is a Git repository, which gives you a history of what was approved when.
- The repository is the source of truth. Tracker items and wiki pages are copies made from it; changes come in through the workflow and are published from there.
- Start with one small real app and run stages 1 and 2 until the product owner accepts the stories with light edits. Mistakes in the stories multiply in every later stage, so that is where tuning the playbooks pays off most.
