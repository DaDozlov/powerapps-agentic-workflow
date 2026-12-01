# Stage 5 — Agent build

## Purpose

Some apps can be built by an agent instead of by makers. When the app's profile says `Built by: agent`, this playbook fills the wait in the middle of stage 5: an agent builds the app from the approved design, in the environment the profile names, and fills in the build confirmation the way a maker would. The build brief before it and the check and gate after it stay as they are in `05-build-handoff.md`.

Building changes a live environment that usually holds other people's work as well. So this playbook is stricter than the others about what may be touched, and it never starts without a person's go-ahead.

## When it applies

- The profile says `Built by: agent`.
- The app type can be built unattended with the access this session has. Today that is reliably true for model-driven apps on Dataverse (see *What an agent can build* below). A canvas app needs its editor open in a browser with a person present, so it stays with the makers.
- If the design contains something this route can't build, build the rest, leave that part out, and hand it back for a maker. Don't substitute something similar.

## Needs

- Approved: `03-design/design.md`. Reviewed: `05-build/build-brief.md`
- Profile: environment URL, solution name and publisher, app languages, constraints
- A build go-ahead in the gate log of `state.md`, given by the build lead for this environment. Without it, create nothing.
- A session that is already signed in to the environment. Don't ask for credentials and don't store any.

## Produces

- The app, in the environment, inside the app's own solution
- `05-build/build-log.md` — every component created or changed, in order: work package, type, name, ID, time
- `05-build/scripts/` — what was run, so that the build can be read and repeated
- `05-build/solution/` — the solution exported from the environment after the build
- `05-build/build-confirmation.md` — the makers' part, filled in

## How to work

### 1. Preflight, read-only

- **Confirm where you are.** Ask the environment who you are signed in as and which organisation this is, and compare the URL with the profile. If they differ in any way, stop. Never build in an environment the profile doesn't name.
- **Look before you create.** Check the environment's base language, whether the publisher and the solution already exist, and whether any name in the design is already taken by something outside the app's solution. A collision is a blocker to hand back; it is not solved by picking another name on your own.
- **Choose the tooling.** Prefer Microsoft's own agent tooling for the app type when it is installed in the session; for model-driven apps that is the app-builder skill of the `model-apps` plugin from `microsoft/power-platform-skills`. It carries current knowledge of the platform. Give it the design as the requirement, hold it to the design's names and scope, and compare its plan with the design before it creates anything. If it isn't installed, use the Power Platform CLI and the Dataverse Web API directly, and check current Microsoft documentation for the shape of each kind of request instead of relying on memory.

### 2. Write down what will be created

Before the first change, list in `build-log.md` what you are about to create, in the order of the brief's work packages. During the build this list becomes the log.

### 3. Build, one work package at a time

- **Everything goes into the app's own solution.** Create the publisher and the solution first if they don't exist, and create every component so that it lands in that solution.
- **Use the design's names exactly.** If the platform forces a different one, that is a deviation to record, with the reason.
- **Label in the environment's base language**, and in every other app language the profile lists.
- **Check before creating.** If a component already exists from an earlier run, reuse or update it. The build has to be safe to run again after a failure.
- **Log each component as soon as it exists**, with its ID.
- **Verify each work package before starting the next.** Read back what was created and compare it with the design. Publish the customisations.
- **Never delete.** And never change a component the build didn't create, unless the design explicitly extends it (a lookup to the standard user table, for example). If something you created is wrong, correct it by updating it. If only a deletion would fix it, stop and list it for the build lead.
- **Stop when the ground isn't solid.** A permission error, an unexpected state in the environment, a design element that can't be built as written: stop, record what happened and what state the environment is in, and hand back. A half-built app that is honestly described is easy to continue. One that was patched around is not.

### 4. Roles, accounts and seed data

- Create the security roles as designed. Assign them only to the test accounts the profile names. Creating user accounts and assigning licences are not part of the build; if accounts are missing, record that under *Ready for testing*.
- Load the seed data listed in the test plan. Use only fictional data, and make seed rows recognisable as such, so they can be found and reset later.

### 5. Verify and record

- Validate the app in the environment, and open it if the session has a browser.
- Export the solution to `05-build/solution/`.
- Fill in the makers' part of `build-confirmation.md` from what is actually in the environment, not from what you intended to build. Every deviation goes in, including the small ones, such as a renamed column or a form laid out differently. Under *Built by* write that an agent built it, with the tooling used.

## What an agent can build

For a model-driven app on Dataverse. The design stage reads this when the profile says an agent builds.

| | Components |
|---|---|
| Reliable | publisher and solution; tables; columns including choices and lookups; relationships; keys; views; main and quick-create forms; the app and its navigation; security roles, their privileges and their link to the app; seed rows |
| Possible, with more risk — use sparingly and flag in the design | business rules; scripts on forms; cloud flows (their connections must be authorised by a person); charts and dashboards |
| Not on this route — needs a maker | compiled server-side logic, unless the toolchain for it is in the session; canvas apps and custom pages; anything that needs a person's consent; user accounts and licences |

## Checklist

- The environment written to is the one in the profile, and the go-ahead is in the gate log
- Every component created is in the app's solution and in `build-log.md` with its ID
- Nothing outside the solution was changed, except where the design says so; nothing was deleted
- Every design element is either built, or listed as not built with the reason
- Names and labels match the design; every difference is recorded as a deviation
- Each work package's done-when criteria were checked, and the result is stated
- The customisations are published and the app validates
- Roles are assigned only to accounts named in the profile
- Seed data is fictional and recognisable as seed
- The exported solution is in `05-build/solution/`
- No token, password or connection string is in any file
- Mechanical: every design element ID appears in `build-log.md`; every row of the log has a component ID or a not-built reason

## Hand back

As in the conventions, plus: the app URL, the components created by type, the design elements not built and why, the deviations, what a person still has to do (accounts, consents), and whether the build stopped early and in what state.
