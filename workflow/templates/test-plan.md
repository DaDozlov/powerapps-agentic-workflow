# Test plan — <App name>

Based on: `02-stories/stories.md`, `03-design/design.md`

## 1. What is tested, and how

| Level | What it covers | How |
|---|---|---|
| End to end, automated | criteria tagged e2e | <tooling from the profile>, in the browser, against the test environment |
| Manual | criteria tagged manual | a person follows the test case and records the result |
| Data check | criteria tagged data | <how the data is inspected, by whom> |

## 2. What is not tested

| Item | Why |
|---|---|
| | |

## 3. Environment and accounts

- Environment: <test>
- Browsers:

| Role | Persona | Test account | Used by test cases |
|---|---|---|---|
| ROLE-01 | PER-01 | | |

## 4. Test data

| Data | Needed for | Seed or created by the test | How it is reset |
|---|---|---|---|
| | | | |

## 5. Entry criteria

Testing starts when:

- <e.g. the build is confirmed, test accounts can sign in, seed data is loaded>

## 6. Exit criteria

The app can be put forward for release when:

- <checkable, e.g. every Must criterion has a passing test>
- <e.g. no open defect of severity high>

## 7. Risks

- <what could make the test results unreliable, and what is done about it>

## 8. Specs

| Spec file | Area | Stories | Test cases |
|---|---|---|---|
| `specs/<area>.md` | | US-001 | TC-001 – TC-00n |

## 9. Coverage

One row per acceptance criterion.

| Criterion | Tag | Test cases |
|---|---|---|
| AC-001-1 | e2e | TC-001 |
