# Stage 0 — Setup

## Purpose

Capture the setup this app runs on, so that every later stage reads it from `profile.md` instead of assuming one. This is what lets the same workflow serve a canvas app on SharePoint tracked in Jira and a model-driven app on Dataverse tracked in Azure DevOps.

Setup is a conversation with the person, so the orchestrator runs it itself.

## Produces

- `apps/<slug>/` with `profile.md`, `state.md`, `questions.md` and `decisions.md` created from the templates
- `apps/<slug>/input/` holding the raw material

## How to work

1. **Name the app.** Agree on a name and a slug for the folder (lowercase, hyphens, no spaces).
2. **Create the folder** and the four files from `workflow/templates/`.
3. **Fill the profile by asking.** Ask in small groups and start with what the first stages need. Everything else may stay `TBD (owner)` for now; the stage that needs a field will stop and ask if it is still open.

   | Needed before | Fields |
   |---|---|
   | stage 1 | app name, documentation language, approvers for stages 1 and 2, tracker system and whether to publish |
   | stage 3 | app type and data platform if already decided, constraints (licensing, connector policy, compliance, naming standards), approver for stage 3 |
   | stage 4 | approver for stage 4, the roles that will need test accounts |
   | stage 5 | who builds, the environments |
   | stage 6 | test environment, sign-in method, test accounts and where their credentials are held, seed data, test tooling |
   | stage 7 | release owner |

   If the session already shows part of the answer — a tracker connection, an existing repository, files in the folder — propose it and let the person confirm, instead of asking an open question.

   "Undecided" is a valid answer for app type and data platform. The design stage will then choose and justify.

4. **Collect the raw input.** Ask the person to put what they have into `input/`: notes, emails, meeting transcripts, screenshots, the spreadsheet the app is meant to replace. If they paste text into the conversation, save it unchanged as `input/<date>-<short-name>.md`. Don't tidy, summarise or translate it; intake needs to cite what was actually said.
5. **Set the state.** Stage 0 is approved by the person who answered. The next action is stage 1.

## Checklist

- The app folder exists with the four files and `input/`
- Every profile field has a value or `TBD (owner)`
- Approvers for stages 1 and 2 are named
- `input/` contains at least one file
- The profile contains no passwords, tokens or other secrets, only the names of where they are held
