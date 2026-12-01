# Stage 5 — Build hand-off

## Purpose

The app is built by the makers. This stage frames that work on both sides: it hands them a build brief they can work through, waits, and then checks what came back, so that testing starts against a known build and every departure from the design is on record.

The stage has two halves with a wait in between.

## Needs

- Approved: `02-stories/stories.md`, `03-design/design.md`, `04-test-design/test-plan.md`
- Profile: who builds, environments

## Produces

- `05-build/build-brief.md` (template: `workflow/templates/build-brief.md`) — first half
- `05-build/build-confirmation.md` (template: `workflow/templates/build-confirmation.md`) — prepared empty for the makers, checked in the second half

## First half — the brief

**Order the work.** Break the design into work packages in the order they can be built: data first, then security, then the app, then automation and integrations, then configuration for moving between environments. Each package names the design elements it contains, the stories it serves, and when it is done, expressed as the acceptance criteria that should then hold.

**Repeat nothing, point to everything.** The brief is a route through the design, not a second copy of it. Reference design sections and IDs. If you need to explain something the design doesn't say, the design has a gap; raise it.

**State what testing needs from the build.** Taken from the design and the test plan: the screen and control names to be used exactly as designed, the test accounts to create with their roles, the seed data to load, and the environment the tests will run against. These are part of the build, not extras. Tests can't run without them.

**Prepare the confirmation.** Create `build-confirmation.md` from the template with the work packages already listed, so the makers only fill in what happened.

The brief is reviewed like any other artifact. It is not approved by a person at this point; the makers who receive it are its readers, and their questions go into `questions.md`. Then the workflow waits.

## The wait

The orchestrator sets the stage to `waiting for build`. Questions from the makers during the build are answered through the owning stage. If the answer changes an approved artifact, it goes through change control.

If the profile says `Built by: agent`, the wait is filled by an agent build instead: the build lead gives a go-ahead for the environment, and a build agent follows `05-build-agent.md` and fills in the makers' part of the confirmation. The second half below is then done by a different agent with a fresh context, never by the one that built.

## Second half — checking the confirmation

When the makers report the build as done and have filled in `build-confirmation.md`:

**Check that it is complete.** App URL, environment, solution version, each work package marked built or not, test accounts created, seed data loaded.

**Take every deviation seriously.** For each thing built differently from the design, decide with the facts given what follows from it:
- It changes nothing a user or a test would notice → note it, nothing more.
- It changes names, screens or steps → the design and the affected test specs need an update through change control before automation starts.
- It means an acceptance criterion can't be met → the product owner decides: change the story through change control, or the build is not finished.

List the deviations with the affected IDs. Don't update the design or the specs yourself.

**Check the testing prerequisites.** If the session can reach the test environment, confirm that the app opens and the test accounts can sign in. If it can't, say that this was not checked.

**After an agent build, check the environment and not only the confirmation.** Read what is in the app's solution, without changing anything, and compare it with the design: every table, column, role, view, form and the app itself. Compare it with `build-log.md` as well. Anything in the design that is missing from the environment, anything in the environment that is in neither the design nor the log, and any difference the confirmation doesn't list as a deviation is a finding.

**Hand back a readiness verdict:** ready for test, ready after the listed changes, or not ready, with reasons.

The gate is the build lead's: the build is complete as confirmed, and the listed deviations are accepted or sent to change control.

## Checklist

First half:
- Every design element is in exactly one work package; every Must story is served by some package
- Each package states its done-when criteria as `AC` IDs
- Testing needs are stated: names, accounts, seed data, environment
- The brief adds no requirement that the design doesn't contain
- Mechanical: every design element ID appears in the brief; every `AC` and `US` referenced exists

Second half:
- The confirmation has no empty required fields
- Every deviation lists affected IDs and a proposed consequence
- Work packages not built are listed with the stories they affect
- What was and wasn't checked in the environment is stated
- After an agent build: the solution's contents were read from the environment and compared with the design and the build log, and every difference is listed

## Hand back

As in the conventions, plus, for the first half: the number of work packages. For the second half: the readiness verdict, the deviations by consequence, and what needs change control before stage 6.
