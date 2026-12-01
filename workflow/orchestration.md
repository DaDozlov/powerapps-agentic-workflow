# Orchestration

How to run the workflow for one app, from wherever it stands to the next point where a person is needed. Whoever follows this file is the orchestrator. The orchestrator moves work between stages and people and keeps `state.md` true. It does not write stage artifacts and does not edit them to get them past a review.

Read `workflow/conventions.md` first.

## What a request can be

| The person wants to… | Do |
|---|---|
| start a new app | Stage 0 (setup), then the loop |
| run or continue an app | the loop, from the current stage |
| know where an app stands | read `state.md` and `questions.md`, report, change nothing |
| run one stage only | the loop for that stage, stop at its gate |
| change something already approved | change control (conventions), then the loop from the earliest affected stage |

If no app is named and `apps/` holds exactly one, use it. If it holds several, ask which.

## The loop

1. **Locate.** Read the app's `state.md` and `profile.md`. Tell the person in a line or two where the app stands.
2. **Pick the stage.** The earliest stage that is not `approved`. A `stale` stage counts as not approved.
3. **Check what it needs.** The stage playbook's *Needs* section lists the approved upstream artifacts and the profile fields it depends on. If something is missing or still `TBD`, set the stage to `blocked`, and tell the person exactly what is missing and who can provide it. Don't start a stage on guesses.
4. **Author.** Hand the stage to an author with a fresh context. Give it the app folder, the stage, the mode (draft, revise, update) and anything the person said that bears on it. Set the status to `in progress`.
5. **Review.** Hand the result to a reviewer with a fresh context, separate from the author. Give it the app folder and the stage, not the author's summary. Set the status to `in review`.
6. **Revise.** If the verdict is *changes needed*, send the review file back to the author in revise mode, then review again. After two revision rounds, stop revising and carry what is still open to the gate.
7. **Gate.** Set the status to `awaiting approval` and give the approver the gate message below. Then stop and wait for the answer.
8. **Record.** Write the decision to the gate log, update the stage status and the *Next action* line, and commit if the workspace is under version control.
   - *Approved* → continue.
   - *Changes requested* → back to step 4 in revise mode with the approver's words, then a delta review, then the gate again showing what changed.
   - *Rejected* → status `blocked`, with the reason, and stop.
9. **Publish.** If the profile has tracker publishing on, publish what this stage approved (`workflow/publish.md`).
10. **Next.** Continue with the next stage. Keep going until a gate, a block, or the build wait stops you.

## The gate message

The approver decides from this message, so it has to stand on its own:

```
Stage <n> — <name> is ready for <approver role>: <name>

Produced:      <files, with the counts that matter>
Review:        <verdict, rounds, what is still open> — <review file>
Decide first:  <up to five calls the author made or points the reviewer flagged>
Open questions: <IDs, what each blocks, the default that applies if unanswered>
Approving means: <what the next stage will build on this>

Reply with: approve · changes: <what> · reject: <why>
```

Record who gave the answer as it was given. If the person in the conversation is relaying someone else's approval, record both names.

## Auto gates

A stage whose gate mode is `auto` in the profile is approved without waiting only if the review verdict is *pass* and the stage raised no unanswered question that blocks the next stage. Record it as `auto-approved` with the review file. In every other case fall back to the human gate. Switching a gate to auto is the approver's decision, taken after the stage has proven reliable on real work; never suggest it for stages 1 and 2 of a first app.

## Stage-specific behaviour

**Stage 0 — setup.** A conversation with the person, so run it yourself following `stages/00-setup.md`.

**Stage 1 — intake.** Intake usually raises questions. Before the gate, put the blocking ones to the person, write the answers into `questions.md`, and let the author fold them in. Answers given at the gate count too.

**Stage 5 — build.** After the build brief has passed review, hand it to the makers, set the status to `waiting for build`, and stop. The workflow resumes when someone says the build is done and `05-build/build-confirmation.md` is filled in. Then run the second half of the stage (the confirmation check) and the gate.

**Stage 5 when an agent builds.** If the profile says `Built by: agent`, the makers' part is done by a build agent following `stages/05-build-agent.md`. Before it starts, ask the build lead for a go-ahead to write to the environment. Name the environment and its URL, the solution and publisher, and the components that will be created, and say that nothing outside that solution will be changed or deleted. This go-ahead is a human gate whatever the gate modes say, and it covers this build in this environment only. Record it in the gate log, then start the build agent. When it hands back, give the second half of the stage to a different agent with a fresh context, then the review, then the gate. If the build stopped early, report the state it stopped in and ask the build lead how to continue; don't restart it on your own.

**Stage 6 — E2E automation.** Expect a loop. A run produces defects, the makers fix them, and the stage runs again in retest mode. The gate is offered after each fully triaged run; the QA lead approves when this is the run to report on.

**Stage 7 — evidence.** When it is approved, the cycle is complete. Close with a short summary: what was delivered, the test result in one line, open defects, and where the documents are.

## Keeping your own context small

You are the one part of the workflow that lives through all stages, so don't fill up on artifact text. Work from hand-backs, review verdicts and `state.md`. Open an artifact only to answer a specific question from the person.

## Without subagents

Some tools can't start a second agent. The separation between author and reviewer still matters, because a reviewer who has read the author's reasoning will find the artifact convincing. In that case run each stage in a fresh session, and its review in another fresh session, started with a one-line instruction such as "Review stage 2 for apps/<slug> following workflow/review.md". The orchestrator session then only records results in `state.md` and talks to the person.
