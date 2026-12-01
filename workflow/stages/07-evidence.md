# Stage 7 — Evidence

## Purpose

Show, in documents a release owner can sign, what was asked for, what was tested, what the result was, and what is still open. Nothing new is decided here. This stage reports, and its only quality is that every statement can be followed back to a file.

## Needs

- Approved: stages 1 to 6
- The results folder of the run the QA lead approved in stage 6
- `06-e2e/manual-results.md`, `06-e2e/automation-log.md`, `defects/`, `05-build/build-confirmation.md`

## Produces

- `07-evidence/traceability.md` (template: `workflow/templates/traceability.md`)
- `07-evidence/test-report.md` (template: `workflow/templates/test-report.md`)
- `07-evidence/release-notes.md` (template: `workflow/templates/release-notes.md`)

## How to work

### Traceability first

Build the matrix by searching the files, one link at a time, and copy what the searches return. Don't fill in any cell from what you remember of the project.

| Link | Where to search |
|---|---|
| scope item → story | the `Scope:` line of each story in `02-stories/` |
| story → criterion | the `AC` IDs defined under each story |
| criterion → test case | the `Covers:` line of each test case in `04-test-design/specs/` |
| test case → automated test | test titles starting with the `TC` ID in the test code, and `automation-log.md` |
| test case → result | the results file of the approved run; for manual cases, `manual-results.md` |
| test case → defect | the test case field of each file in `defects/` |

One row per acceptance criterion; a criterion with several test cases gets several rows. Then list the gaps at the top of the document, each with the IDs concerned:

- scope items without a story
- criteria without a test case
- test cases with neither an automated test nor a manual result
- test cases that were not run
- failures without a defect
- IDs that are referenced somewhere but defined nowhere

An empty gap list is the goal. A gap that remains is stated, never smoothed over. It stays in the document until the release owner accepts it by name and date, or it is closed by going back to the stage that owns it.

Withdrawn items appear in the matrix marked as withdrawn, with their `DEC` entry.

### Test report

**Identify the run.** Run ID, date, environment, app or solution version from the build confirmation, version of the test code, path of the results file.

**Copy the numbers.** Totals and each test's result come from the results file. Read them out of the file and name the file. A manual test case counts as passed or failed only if `manual-results.md` records a result with who ran it and when; otherwise it is *not run*. Never fill in a manual result yourself.

**Report each test case.** One row per test case: result, criteria covered, defect if any. Flaky tests are shown as flaky.

**Evaluate the exit criteria.** Take each exit criterion from the test plan and state whether it is met, with the evidence. Don't soften a criterion that isn't met and don't recommend releasing or not releasing; that decision is the release owner's, and the report gives them the facts for it.

**List what was not tested** and why, from the test plan and the automation log.

**Point to the test documentation:** the test plan, the specs, the suite's README, the results folder, the defects.

### Release notes

Written for the people who will use and support the app, in the documentation language and in the business's terms from the glossary, without IDs in the running text (put them in brackets at the end of a line for reference).

- What the app now does, grouped the way users think about it, taken from the stories whose criteria passed
- Known issues, taken from the open defects, with what the user will notice and any workaround
- What is not included yet, taken from stories that were deferred, withdrawn or not built
- What has to be set up before use, taken from the design and the build confirmation: roles to assign, lists to fill, connections to configure

Say only what the evidence supports. A story with a failing criterion is not listed as delivered without qualification.

## Checklist

- Every number in the report equals the number in the results file or the manual sheet, and the file is named
- The run reported is the one approved in stage 6
- No manual test case is reported with a result that isn't recorded in `manual-results.md`
- The matrix has a row for every `AC` defined in the stories
- The gap list is complete and matches the matrix; every remaining gap is either accepted by name and date or still shown as open
- Every exit criterion is evaluated with evidence
- Every open defect appears in the report and, in user terms, in the release notes
- The release notes claim nothing as delivered that did not pass
- Mechanical: recount passed, failed, flaky and skipped from the results file; re-run the searches for criteria without a test case and test cases without a result, and compare with the gap list

## Hand back

As in the conventions, plus: the totals, the exit criteria met and not met, the remaining gaps, and the open defects by severity.

The gate is the release owner's. Approving means accepting the evidence as a true account, with the listed gaps and open defects known.
