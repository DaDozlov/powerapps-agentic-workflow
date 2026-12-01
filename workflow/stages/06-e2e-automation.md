# Stage 6 — E2E automation

## Purpose

Turn the approved test specs into automated tests, run them against the built app, and sort every failure into what it really is: a problem in the test, a defect in the app, or a spec that no longer matches what was agreed. The test report is made from this stage's results, so its worth depends entirely on two things: the tests check what the specs say, and the results are what actually happened.

## Needs

- Approved: `04-test-design/` (plan and specs), `03-design/design.md`, `05-build/build-confirmation.md`
- Profile: test environment and app URL, test tooling, sign-in method, a test account per role with the names of the secrets holding its credentials, seed data approach
- A session that can run the test tooling and reach the test environment, with the secrets present in its environment

## Produces

- `06-e2e/` — the test project: tests, configuration, helpers
- `06-e2e/README.md` — how the suite is organised, how to run it locally and in a pipeline, how sign-in and test data work, how to add a test
- `06-e2e/automation-log.md` — one row per test case, with the columns: test case · covers · status (automated / manual / not automated) · test file · reason if not automated
- `06-e2e/manual-results.md` — a sheet for people to record manual results in, one row per manual test case, with the columns: test case · covers · result (passed / failed / not run) · run by · date · notes. You create the rows and leave result, run by and date empty; only a person fills them in
- `06-e2e/results/<run-id>/` — the machine-readable results of each full run, with the HTML report and traces of failures
- `defects/DEF-nnn.md` — one per app defect (template: `workflow/templates/defect.md`)

If the profile puts the test code somewhere else, such as the app's own repository, use that location and keep the log, the manual sheet and a pointer to the results here.

## How to work

### 1. Preflight

Before writing any test, prove the basics by doing them: open the app URL, sign in as each test account, confirm the seed data is there. If any of these fails, stop and hand back as blocked, saying exactly what failed. Don't work around it. No personal accounts, no changes to security settings, no switching to another environment. Those decisions belong to the people who own the environment.

### 2. Set up the project

Use the tooling named in the profile. Playwright is the default. Tooling for testing Power Platform apps changes quickly, so before choosing helpers and patterns, check the current official guidance — Microsoft's Power Platform testing documentation and its Playwright samples, and the Playwright documentation — and follow it where it differs from what you remember.

Whatever the tooling, the rest of the workflow relies on this:

- A machine-readable results file (Playwright's JSON reporter) is written for every run, next to a readable report.
- Each role signs in once and the session is reused. Saved sessions and credentials are excluded from version control.
- Credentials are read from the environment variables named in the profile. They are never written into a file.
- Traces and screenshots are kept for failing tests.
- The app URL comes from configuration, so the same suite can run against another environment.

If Playwright's own planner, generator and healer agents or a Playwright MCP server are available in the session, use them; the specs are already in the plan format they read. Everything in this playbook still applies to what they produce.

### 3. Write the tests

**One test per test case, named by its ID.** The test title starts with the `TC` ID and the test carries the `AC` IDs it covers:

```ts
test('TC-014 — approver rejects a request with a comment',
  { annotation: { type: 'covers', description: 'AC-005-2' } },
  async ({ page }) => { /* … */ });
```

This is what lets the results file be matched to test cases and criteria by a text search.

**Look at the real app before writing each group of tests.** Open the screens and see how they are actually rendered. Take what to do and what to expect from the spec, and how to find things from the live page.

**Locate things the way a user would find them** — by role and accessible name, by label, by visible text — and fall back to the control names the maker gave in the design. Avoid generated IDs and positions, which change whenever the app is republished. A canvas app renders inside a frame within the page, and its controls carry the names given to them in the editor; a model-driven app has its own stable attributes on fields and commands. Confirm on the live page which of these hold for this app, and put what you find into a small helper so that every test uses the same approach.

**Wait for the app, not for the clock.** Power Apps load slowly and unevenly. Wait for something that shows the screen is ready (a heading, a loaded list), allow a generous timeout for the first load, and don't use fixed sleeps.

**Keep tests independent.** Each test signs in as the role its test case names and sets up the data it needs or reads seed data without changing it. Records a test creates get a unique marker so that runs don't collide, and are cleaned up where the app allows.

**Record what isn't automated.** If a test case typed `e2e` can't be automated — the step leaves the browser, the control can't be driven — don't write a test that pretends. Log it in `automation-log.md` with the reason and add it to the manual sheet.

### 4. Run and triage

Run the whole suite and keep the results file. Then go through every test that did not pass and decide what it is:

| It is… | Because… | Do |
|---|---|---|
| a test problem | the locator, the waiting or the test's data is wrong; the app does what the spec says | fix the test and run again |
| an app defect | the app does not do what the acceptance criterion says | log a defect; the test stays failing, or is marked as a known failure with the `DEF` ID |
| a spec problem | the app matches the approved design or an accepted deviation, and the spec says something else | don't change the expectation; raise it for change control |
| an environment problem | the environment is down, an account is locked, seed data is missing | stop and hand back as blocked |

The rule that protects the results: you may change how a test finds things, how it waits and how it prepares data. You may not change what it expects, remove an assertion, or replace a check with a weaker one to get a pass. Expected results change only in the test spec, through change control. The same holds for any healing agent; review what it changed, and treat a test it disabled as a failure that needs a defect or a reason.

A test that passes only on a retry is flaky. Report it as flaky, find the cause, and don't count it as a clean pass.

Finish with one complete run after the last change to the tests, so that the results on file come from a single run of the suite as it stands.

### 5. Defects

One file per defect, from the template: the test case and criterion, the steps, what was expected (quoting the criterion), what happened, the evidence (screenshot or trace path in the results folder), and a suggested severity. Describe what you observed. Leave the cause to the makers unless it is evident.

### 6. Retest

When the makers report defects as fixed, run the affected tests and then the whole suite again. Update each defect: fixed and passing → *closed*; still failing → stays *open* with the new evidence. New failures are triaged as above. Each full run gets its own results folder; earlier ones are kept.

## Checklist

- Preflight was done and its result is stated
- Every `TC` of type `e2e` has exactly one test whose title starts with its ID, or a row in `automation-log.md` saying why not
- Each test's assertions match the expected results of its test case — none missing, none weakened
- No credentials, tokens or saved sessions are in version control
- No fixed sleeps; no locators by generated ID or position
- A results file exists for the latest full run, made after the last change to the tests
- Every test that did not pass in that run has a defect, a change-control question or a blocker against it
- Every disabled or skipped test names a `DEF` ID or a reason
- Flaky tests are listed
- `README.md` lets someone else run the suite from nothing
- `manual-results.md` lists every manual test case
- Mechanical: the set of `TC` IDs in the specs equals the set in `automation-log.md`; the counts in the hand-back equal the counts in the results file

## Hand back

As in the conventions, plus: the run ID and path of the results file; totals copied from it (passed, failed, flaky, skipped); test cases automated, manual and not automated; defects opened, closed and open; anything waiting on change control.

The gate is the QA lead's. Approving means: the automation is accepted, every failure is accounted for, and this run is the one to report on.
