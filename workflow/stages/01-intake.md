# Stage 1 — Intake

## Purpose

Turn the raw material from the business into one short document that says what the app is for, who uses it, what is in and out of scope, and what is still unknown. Everything later is built on this, and the business owner approves it, so it has to be something a business owner will actually read to the end.

## Needs

- Everything in `input/`
- Profile: app name, documentation language

## Produces

- `01-intake/intake.md` (template: `workflow/templates/intake.md`)
- New entries in `questions.md`

## How to work

**Read all of the input before writing anything.** Contradictions between sources are common — the email says three approval levels, the meeting notes say two. Don't pick one. Raise it as a question and quote both.

**Give every scope item a source.** Each `SCP` row cites the file and the passage it comes from. If you can't cite it, it isn't scope; it is an assumption (`ASM`) or a question (`Q`). This one habit is what keeps the rest of the workflow from building things nobody asked for.

**Keep what was said apart from what you inferred.** "They track requests in Excel today" is input. "They will need an import of the existing Excel rows" is an inference. It is often a good one, so write it down, as an assumption or a question.

**Describe the process, not the solution.** Write the steps people take today and the steps they should take with the app, in their words. Don't choose screens, tables or an app type here.

**Note what will shape the design, without designing.** Some facts decide the app type, the licensing or the feasibility later: external users, a need to work offline, large data volumes, systems to integrate with, approval chains, documents and attachments, personal data. List what the input says about these under *Risks and things design must look at*. If the input is silent on one that clearly matters for this app, that is a question.

**Make questions answerable.** A good question is specific, names who can answer it, says what it blocks, and proposes a default: "How many approval levels? (Owner: process owner. Blocks: approval stories. Default if unanswered: one level, the line manager.)" Defaults let the approver accept ten questions in a minute.

**Collect the vocabulary.** The glossary records the terms the business uses and what they mean by them. Later stages name tables, screens and fields from it, so that the app speaks the users' language.

**Keep it short.** Two to four pages for a typical app. Detail belongs in the stories.

## Checklist

- Every scope item cites a source in `input/`
- Every scope item names at least one persona, and every persona appears in at least one scope item
- Out of scope is stated, not left empty
- Nothing in the document is a design choice (no tables, screens, connectors, app type)
- Every assumption says why it is assumed and what happens if it is wrong
- Every question in `questions.md` has an owner, what it blocks and a default
- Contradictions in the input are raised, not resolved silently
- Success is described in a way that could be checked after go-live
- Mechanical: `PER`, `SCP` and `ASM` IDs are unique; every `Q` referenced exists in `questions.md`

## Hand back

As in the conventions, plus: the number of personas and scope items, and the questions that must be answered before stories can be written.
