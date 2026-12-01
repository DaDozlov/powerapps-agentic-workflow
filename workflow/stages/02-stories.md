# Stage 2 — Stories

## Purpose

Turn the approved scope into user stories with acceptance criteria. The criteria are the contract of the whole cycle: the design must make each one possible, each one gets at least one test case, and the final traceability matrix has one row per criterion. A criterion that is vague here is vague in all three places.

## Needs

- Approved: `01-intake/intake.md`
- `questions.md` — the answers given so far

## Produces

- `02-stories/stories.md` (template: `workflow/templates/stories.md`)
- New entries in `questions.md`

## How to work

**Cover the scope, and only the scope.** Every in-scope item (`SCP`) gets at least one story, and every story names the scope item it serves. If you find yourself wanting a story that no scope item supports, don't add it. Raise it as a question: either the intake missed something or the story isn't needed.

**One persona, one outcome per story.** "As a requester, I want to submit a leave request, so that my manager can decide on it." A story should deliver something a user can see end to end, not a layer ("create the tables").

**Write criteria as Given / When / Then, about what can be observed.** "Given a submitted request, when the approver rejects it with a comment, then the requester sees the status Rejected and the comment on the request." Describe what the user sees or what the data shows, never how the app does it. "The request appears in My Requests with status Submitted" can be tested and leaves the design free. "A row is written to the Requests table" does neither well.

**One behaviour per criterion.** If a criterion has an "and" joining two outcomes that could fail separately, split it.

**Use real values.** "An amount above 10 000 EUR requires a second approval" can be tested. "Large amounts need extra approval" cannot. If the business hasn't given the value, that is a question, and the criterion carries `Blocked by: Q-..` until it is answered.

**Write the paths people forget.** For each story ask:
- What happens when the input is invalid or incomplete?
- Who must *not* be able to do this or see this? Permission criteria are among the most valuable ones in a Power Apps project and the most often missing.
- What does the screen show when there is nothing yet?
- What happens when a step in the background fails, such as a notification or an approval?
- Who is told, and how (email, Teams, in the app)?

**Look for the stories nobody mentions.** Scope items usually describe the main path. Check whether the scope implies any of these, and where it does, write the story or raise the question: maintaining the lists the app depends on (categories, cost centres, approvers), bringing in existing data, history and audit, reporting or export, languages, use on a phone, what happens to a record when its owner leaves.

**Mark how each criterion can be verified.** Tag each with `(e2e)` if it can be checked through the browser, `(manual)` if it needs a person — an email arriving in a real mailbox, an approval in Teams, a nightly job — or `(data)` if it is checked in the data source. Test design relies on this. Prefer wording a criterion so that it is `(e2e)` where that doesn't distort the requirement.

**Set priorities from the intake.** Must, Should or Could, following what the business said matters. If the intake doesn't say, propose and list it as a decision for the approver.

## Checklist

- Every `SCP` has at least one story; every story names its `SCP` and one `PER`
- Every story has at least two criteria, including at least one that is not the main path
- Every criterion is Given/When/Then, describes one observable behaviour, and uses concrete values
- No criterion prescribes implementation (tables, flows, controls, formulas)
- Every persona's restrictions are covered by at least one permission criterion
- Every criterion carries a verification tag
- Stories that depend on an unanswered question say `Blocked by: Q-..`
- The overview table matches the stories below it
- Mechanical: `US` and `AC` IDs are unique and follow the format; every `SCP` and `PER` referenced exists in the intake; the count of `SCP` without a story is zero

## Hand back

As in the conventions, plus: the number of stories and criteria, criteria by verification tag, and the stories blocked by open questions.
