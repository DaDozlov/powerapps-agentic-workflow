# Stage 4 — Test design

## Purpose

Decide how the app will be shown to work, and write the test cases, before it is built. Test cases written from the stories and the design check what was asked for. Test cases written from the finished app only check what was built.

## Needs

- Approved: `02-stories/stories.md`, `03-design/design.md`
- Profile: test tooling, the roles that will have test accounts, environments if known

## Produces

- `04-test-design/test-plan.md` (template: `workflow/templates/test-plan.md`)
- `04-test-design/specs/<area>.md`, one per area of the app (template: `workflow/templates/test-spec.md`)
- New entries in `questions.md`

## How to work

**Plan first, briefly.** The test plan says what is tested and how (automated end to end, manual, checked in the data), what is not tested and why, which environment and accounts are needed, what data must exist before a run and how it is reset, and what has to be true before testing starts and before the app can be released (entry and exit criteria). The exit criteria are what the test report will be judged against in stage 7, so make them checkable: "all Must criteria have a passing test; no open defect of severity high".

**At least one test case per criterion.** Go through the acceptance criteria in order. Each gets one or more test cases, and each test case names the criteria it covers. A criterion with several meaningful inputs (below the limit, at the limit, above it) needs several cases.

**Follow the verification tags.** Criteria tagged `(e2e)` get automated-type test cases. Criteria tagged `(manual)` or `(data)` get manual test cases with the reason. If you think a tag is wrong — something marked manual can be checked through the browser, or the reverse — say so in the hand-back; don't change the story.

**Write the steps as a user would do them.** Use the screen names, control names and labels from the design: "On the New Request screen, enter 12 000 in Amount and select Submit". No selectors, no code. The automation stage finds the real elements; your job is to say unambiguously what is done and what should be seen.

**Make the expected results checkable on screen.** "The request list shows the new request with status Submitted" can be asserted. "The request is saved correctly" cannot.

**Keep test cases independent.** Each one states the role it runs as and the data it needs, and none depends on another having run first. A case that needs an existing submitted request says so under *Data*, as seed data or as something the test creates for itself.

**Give concrete test data.** Names, amounts and dates that hit the rule being tested. Mark values that have to be unique per run.

**Cover permissions with the right account.** A criterion that says a requester cannot see other people's requests is tested signed in as a requester, with another user's request in the data.

**Use the spec format as given.** The spec template follows the Markdown plan format that Playwright's own planning and generating agents read, so the specs can be used directly in stage 6. Keep its headings.

**Group specs by area**, usually one file per feature or group of related stories, so that a failing area is easy to find later.

## Checklist

- Every `AC` is covered by at least one `TC`; the coverage table in the test plan lists them all
- Every `TC` names the criteria it covers, a role, its type and its data
- Every step uses names and labels from the design; none contains selectors or code
- Every expected result can be observed on screen or in the data
- No test case depends on another test case
- Permission criteria are tested with the restricted role's account
- Manual test cases say why they are manual
- Seed data and test accounts needed are listed in the test plan and match the design
- Exit criteria are stated and checkable
- What is not tested is stated with the reason
- Mechanical: `TC` IDs are unique; every `AC` and `ROLE` referenced exists; the count of `AC` without a `TC` is zero

## Hand back

As in the conventions, plus: the number of test cases by type, criteria with more than one test case, and any verification tags you disagree with.
