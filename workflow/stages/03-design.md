# Stage 3 — Design

## Purpose

Decide how the stories will be realised on the Power Platform, in enough detail that a maker can build from it without coming back with questions and a tester can write test cases against it before the app exists.

## Needs

- Approved: `01-intake/intake.md`, `02-stories/stories.md`
- Profile: app type and data platform (or "undecided"), constraints (licensing, connector policy, compliance, naming standards), where the app runs, languages

## Produces

- `03-design/design.md` (template: `workflow/templates/design.md`)
- New entries in `questions.md`

## How to work

**Start from the profile.** If the app type and data platform are set, design within them, and if the stories can't be met that way, say so plainly instead of bending the stories. If they are undecided, choose and give the reason in terms of this app's stories and constraints: who the users are, what licences they hold, where the data lives, how much of the interface is custom, whether anything runs offline or for external users. Name the alternative you rejected and why.

**Know who builds.** If the profile says an agent builds the app, read *What an agent can build* in `05-build-agent.md` and design within the reliable part of it wherever the stories allow. Where a story needs something from the riskier part, say so in the decisions. Where it needs something that route can't build, mark the element as *needs a maker*, so the build brief can route it to a person.

**Design to the stories.** Each element — table, screen, role, flow, integration — lists the stories it serves. An element that serves none doesn't belong. A story that no element serves is a gap. The coverage table at the end of the design makes both visible; fill it in from the stories, one row per story.

**Check every criterion is achievable.** Go through the acceptance criteria one by one and ask whether the design as written makes each possible. Where one isn't — a platform limit, a licence, a connector that doesn't offer the operation — raise it as a question with the options. Don't quietly design something close.

**Prefer what the platform gives you.** Standard tables, standard controls, built-in approvals and business rules before custom code. Every custom piece is something to build, test and maintain.

**Be concrete where builders and testers need it.**
- *Data:* each table or list with its columns, types, required fields, choice values and relationships. Use the glossary's terms for display names and the profile's naming standard for schema names.
- *Security:* which role can create, read, update and delete what, as a matrix, and how row-level rules work (own records, team, everyone). Map each persona to a role. The permission criteria in the stories are checked against this.
- *Interface:* for a canvas app, each screen with its purpose, what is on it, where it leads, and the name each important control will have. For a model-driven app, the navigation, forms, views, business rules and any process flow. For other app types, the equivalent pages and components.
- *Automation:* each flow with its trigger, what it does, whose connection it runs under, and what happens when a step fails.
- *Integrations:* each connector or external system, how it authenticates, whether it needs a premium licence, and whether the connector policy allows it.
- *Configuration:* environment variables and connection references, so the solution can move between environments.

**Check the platform's limits against this app's numbers.** The volumes and frequencies in the intake matter here: how filtering and search behave on large lists, request and flow limits, attachment sizes, offline behaviour. Where a limit could bite, say how the design avoids it. Limits and licensing change, so check current Microsoft documentation for anything the design depends on rather than relying on memory, and cite what you checked.

**Design for testing.** The end-to-end tests will find things on the page by the names and labels the design gives them. So fix the names of screens and key controls here, give every input an accessible label, and make states visible on screen (a status text, a confirmation message) where a criterion says the user "sees" something. State which test accounts are needed (one per role) and what seed data the app needs before it can be tested.

**Record decisions briefly.** For each real choice: what was decided, the alternative, why.

## Checklist

- The app type and data platform are stated with reasons, and match the profile
- Every story appears in the coverage table with at least one element; no element is without a story
- Every acceptance criterion is achievable with the design, or is raised as a question
- Every persona maps to a role, and the privilege matrix covers every table
- Every table lists columns with types and required flags; every relationship is stated
- Every flow states trigger, connection and failure behaviour
- Every integration states authentication, licence need and policy fit
- Screens and key controls are named; things criteria say the user "sees" are visible on screen
- Test accounts per role and seed data are listed
- Licensing consequences of the design are stated
- If an agent builds: every element is within what that route can build, or is marked as riskier or as needing a maker
- Nothing is included that no story asks for
- Mechanical: design element IDs are unique; every `US`, `AC` and `PER` referenced exists; the count of stories without a design element is zero

## Hand back

As in the conventions, plus: the app type and data platform, the count of each element type, licensing consequences, and criteria the design cannot meet.
