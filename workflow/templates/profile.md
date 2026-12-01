# Profile — <App name>

The setup this app runs on. Stages read it instead of assuming. Write `TBD (owner)` for anything not yet known; a stage that needs a field that is still TBD stops and asks.

No passwords, tokens or connection strings in this file. Name the environment variable or secret that holds them.

## App

| Field | Value |
|---|---|
| Name | |
| Slug (folder name) | |
| App type | canvas / model-driven / code app / Power Pages / mixed / undecided |
| Data platform | Dataverse / SharePoint / SQL / other / undecided |
| Runs in | browser / Teams / mobile |
| Solution name and publisher prefix | |
| Documentation language | |
| App languages | |

## People and gates

Gate mode is `human` or `auto`. Start with `human` everywhere.

| # | Stage | Approver role | Name | Gate mode |
|---|---|---|---|---|
| 1 | Intake | Business owner | | human |
| 2 | Stories | Product owner | | human |
| 3 | Design | Solution architect | | human |
| 4 | Test design | QA lead | | human |
| 5 | Build | Build lead | | human |
| 6 | E2E automation | QA lead | | human |
| 7 | Evidence | Release owner | | human |

Built by: <makers (name the team) / agent>

An agent can build only app types that can be built unattended, today model-driven apps on Dataverse (`workflow/stages/05-build-agent.md`). The build lead still gives a go-ahead before anything is created in an environment.

## Constraints

| Topic | What applies |
|---|---|
| Licensing (which licences users hold; premium connectors allowed?) | |
| Connector / data loss prevention policy | |
| Compliance and data protection | |
| Accessibility target | |
| Naming standards | |
| Other | |

## Environments

| Environment | URL | Purpose |
|---|---|---|
| Development | | build |
| Test | | end-to-end tests run here |
| Production | | |

App URL in test: <from build-confirmation.md once built>

## Test setup

| Field | Value |
|---|---|
| Test tooling | Playwright |
| Test code location | `apps/<slug>/06-e2e/` |
| Sign-in method for test accounts | |
| Seed data: how it is loaded and reset | |
| Browsers | |

| Role | Test account | Credentials held in (names only) |
|---|---|---|
| | | |

## Tracker

| Field | Value |
|---|---|
| System | none / Azure DevOps / Jira / GitHub / other |
| Publish | off / on |
| Project or board | |
| Item type for stories | |
| Item type for test cases | |
| Item type for defects | |
| Docs target (wiki or page path) | none |
