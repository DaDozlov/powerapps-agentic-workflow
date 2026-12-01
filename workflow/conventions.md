# Conventions

These rules hold in every stage. They exist so that work produced by one agent can be picked up by another agent, or by a person, without a conversation in between.

## Workspace layout

Each app has one folder under `apps/`, and everything about that app lives inside it.

```
apps/<app-slug>/
├── profile.md                  the setup this app runs on (written in stage 0)
├── state.md                    stage statuses, next action, gate log
├── questions.md                every open question, with owner and answer
├── decisions.md                changes made after an approval, in order
├── tracker-map.md              local ID → tracker item (only if publishing is on)
├── input/                      raw material from the business, kept as received
├── 01-intake/intake.md
├── 02-stories/stories.md
├── 03-design/design.md
├── 04-test-design/test-plan.md
├── 04-test-design/specs/<area>.md
├── 05-build/build-brief.md
├── 05-build/build-confirmation.md
├── 05-build/build-log.md, scripts/, solution/      only when an agent builds the app
├── 06-e2e/                     test code, README.md, automation-log.md, manual-results.md, results/
├── 07-evidence/                test-report.md, traceability.md, release-notes.md
├── defects/DEF-001.md
└── reviews/<nn>-<stage>-review-<round>.md      e.g. reviews/02-stories-review-1.md
```

Templates for these files are in `workflow/templates/`. Start from the template and keep its headings, because reviewers and later stages look for them. A large artifact may be split into several files in the same folder (`stories-<epic>.md`, `design-data.md`); say so at the top of the main file.

Review files are named after the stage's artifact folder.

## IDs

| Item | Format | Defined in |
|---|---|---|
| Persona | `PER-01` | intake |
| Scope item | `SCP-01` | intake |
| Assumption | `ASM-01` | intake; later stages may add |
| Open question | `Q-01` | `questions.md`, from any stage |
| User story | `US-001` | stories |
| Acceptance criterion | `AC-001-1` (story number, then criterion number) | stories |
| Table or list | `TBL-01` | design |
| Screen, form, view or page | `SCR-01` | design |
| Security role or permission group | `ROLE-01` | design |
| Flow or other automation | `FLOW-01` | design |
| Integration or connector | `INT-01` | design |
| Work package | `WP-1` | build brief |
| Test case | `TC-001` | test specs |
| Defect | `DEF-001` | `defects/` |
| Decision | `DEC-001` | `decisions.md` |

IDs are permanent. Never renumber and never reuse one; an item that is dropped stays in place marked *withdrawn*. An ID is defined exactly once, at a heading or at the start of a list item or table row, and every other occurrence is a reference to it. Write IDs exactly as shown, with the zero padding, so that a plain text search finds every occurrence. Traceability in this workflow is built by searching for IDs, which only works if they are written the same way everywhere.

## Stage statuses

`not started` → `in progress` → `in review` → `awaiting approval` → `approved`

Plus three special ones: `waiting for build` (stage 5, while the makers build), `stale` (approved, but something upstream changed since), and `blocked` (cannot continue; `state.md` says what is missing and who can provide it).

Only the orchestrator edits `state.md`. Authors and reviewers hand back a summary and the orchestrator records it. One writer keeps the file trustworthy.

## The gate after every stage

1. The author writes the artifact and checks it against the stage's checklist.
2. A reviewer with a fresh context reviews it (`workflow/review.md`).
3. The author fixes blocking findings. At most two revision rounds; what is still open after that goes to the approver as an open point.
4. The approver named in the profile approves, asks for changes, or rejects.
5. The orchestrator records the decision in the gate log and, if the workspace is under version control, commits.

A gate set to `auto` in the profile skips step 4 only when the review verdict is *pass* and the stage raised no unanswered blocking question.

## Working rules

**Build only on approved input.** A stage reads the upstream artifacts whose stage is `approved` in `state.md`. If one is not approved, stop and say so.

**Don't invent.** If the input doesn't say something, it is either an assumption (give it an `ASM` ID and say why you assume it) or an open question (add it to `questions.md` with an owner, what it blocks, and the default you would take if nobody answers). A plausible detail made up in stage 1 or 2 turns into designed tables, written tests and built features before anyone notices it was never asked for.

**Don't fix upstream silently.** If an approved upstream artifact looks wrong or incomplete, don't correct it in your own artifact and don't edit it. Raise it as a question and, if you can continue around it, say which of your items depend on the answer.

**Write only your own files.** A stage writes the files listed under *Produces* in its playbook, and may append to `questions.md`. Reviewers write only their review file.

**Use the profile's language.** Artifacts are written in the documentation language set in the profile. IDs, file names and folder names stay as they are.

**No secrets in files.** Passwords, tokens and connection strings never appear in any artifact, test file or log. Refer to them by the name of the environment variable or secret that holds them.

**Evidence comes from files, not from memory.** Any count, result or coverage statement is taken from the file that holds it (a results file, a search over the specs) and names that file. If the file doesn't exist, the statement can't be made.

## Working modes

An author is asked to work in one of three modes.

- **Draft** — produce the artifact from the approved upstream input.
- **Revise** — a review asked for changes. Read the review file, fix each blocking finding or write in its *Author response* column why it doesn't apply, take the non-blocking ones where they improve the artifact, and leave everything else as it was.
- **Update** — something approved has changed (see change control). You are given the `DEC` entry. Change only what references the affected IDs and list what you changed.

## Hand-back

Every author ends with a short hand-back to the orchestrator:

- stage and mode
- files written or changed
- the counts that matter for this stage (stories, criteria, test cases, …)
- new question IDs, and which of them block the next stage
- up to five decisions you made that the approver should confirm
- anything you could not do, and why

Keep it factual. The orchestrator builds the approver's gate message from it.

## Change control

Approved artifacts change — the approver asks for something, a later stage finds a gap, a defect turns out to be a requirement problem. The change always goes through the stage that owns the artifact:

1. The orchestrator records a `DEC` entry in `decisions.md`: what changes, why, who asked, and which IDs are affected.
2. The owning stage's author updates the artifact in *update* mode. Items whose meaning changes keep their ID; new items get new IDs; dropped items are marked *withdrawn*.
3. The reviewer reviews the delta, and the stage's approver approves it.
4. Every later stage that was `approved` becomes `stale`. Each is then updated in order, in *update* mode, for the affected IDs only, with a delta review and approval.

A new full test run after the evidence was written makes stage 7 stale in the same way.

## Version control

If the workspace is a Git repository, the orchestrator commits at each gate with the stage and decision in the message (`stories: approved by <name>`). The repository is the source of truth; anything in a tracker or wiki is a copy made from it (`workflow/publish.md`).
