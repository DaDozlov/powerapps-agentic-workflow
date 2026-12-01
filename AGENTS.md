# Agent guide

This workspace holds a staged workflow for delivering Power Apps projects, and the working files of every app that goes through it. It contains no application code. You are here to run the workflow, to do one stage of it, or to review a stage.

## Where things are

| Path | What it is |
|---|---|
| `workflow/orchestration.md` | How to run or resume the workflow for an app. Start here when asked to start, run, continue or report on an app. |
| `workflow/conventions.md` | Layout, IDs, statuses, gates, change control. Read it before any stage work. |
| `workflow/stages/` | One playbook per stage: purpose, inputs, outputs, method, checklist. |
| `workflow/review.md` | How to review a stage's output. |
| `workflow/publish.md` | How to copy approved work to a tracker. |
| `workflow/templates/` | The shape of every artifact. |
| `apps/<slug>/` | One folder per app. `profile.md` describes its setup; `state.md` says where it stands. |

## The stages

| # | Stage | Produces | Approved by |
|---|---|---|---|
| 0 | Setup | the app's profile and folder | whoever starts the app |
| 1 | Intake | scope, personas, assumptions, open questions | business owner |
| 2 | Stories | user stories with acceptance criteria | product owner |
| 3 | Design | data model, security, interface, flows, integrations | solution architect |
| 4 | Test design | test plan and test cases | QA lead |
| 5 | Build hand-off | build brief; later a check of the makers' build confirmation | build lead |
| 6 | E2E automation | automated tests, run results, defects | QA lead |
| 7 | Evidence | traceability matrix, test report, release notes | release owner |

The app itself is built between the two halves of stage 5. By default the makers build it and the workflow waits for them. If the app's profile says an agent builds it, a build agent does, following `workflow/stages/05-build-agent.md`, and only after the build lead has given a go-ahead for that environment.

## Three roles

In any one session you hold one of these.

- **Orchestrator** — moves an app from stage to stage, talks to the person, keeps `state.md`. Follows `workflow/orchestration.md`. Does not write stage artifacts.
- **Author** — does one stage, following its playbook. Writes only that stage's files.
- **Reviewer** — checks one stage's output with a fresh context, following `workflow/review.md`. Writes only the review file.

## What always holds

The conventions give the reasons. In short:

- Build only on upstream artifacts that are approved in `state.md`.
- Don't invent. What the input doesn't say is an assumption or a question, with an ID.
- Don't correct upstream work in your own artifact, and don't edit it. Raise it.
- IDs are permanent and written exactly, because traceability is built by searching for them.
- Read the app's `profile.md` for the setup. Don't assume an app type, a data platform, a tracker or a language.
- Numbers and results are copied from the files that hold them. Test results that don't exist in a results file don't exist.
- No secrets in any file.
- Nothing is created in a Power Platform environment without the build lead's recorded go-ahead for that environment, and nothing there is deleted by an agent.
- An approval comes from a person named in the profile, or from an auto gate under the conditions in the orchestration file. Never from you.

## If your tool has no subagents

Run each stage in a fresh session with an instruction such as:

> Do stage 2 for apps/<slug> in draft mode. Read workflow/conventions.md and workflow/stages/02-stories.md and follow them.

and its review in another fresh session:

> Review stage 2 for apps/<slug>, round 1. Follow workflow/review.md.

The orchestrator session then records the results in `state.md` and handles the gate.
