# Design — <App name>

Based on: `01-intake/intake.md`, `02-stories/stories.md`

## 1. Solution overview

- App type: <type> — <why, in terms of this app's stories and constraints>
- Data platform: <platform> — <why>
- Alternative considered: <what, and why not>
- Runs in: <browser / Teams / mobile>
- Solution: <name, publisher prefix>
- Licensing consequences: <what users need>

Components at a glance: <n> tables, <n> screens, <n> roles, <n> flows, <n> integrations

## 2. Data model

### TBL-01 — <display name> (`<schema name>`)

Purpose: <one line> · Serves: US-001

| Column | Type | Required | Notes |
|---|---|---|---|
| | | | |

Relationships: <to which table, which kind>
Expected volume: <rows, growth>

## 3. Security

| Persona | Role |
|---|---|
| PER-01 | ROLE-01 |

### ROLE-01 — <name>

| Table | Create | Read | Update | Delete | Scope (own / team / all) |
|---|---|---|---|---|---|
| TBL-01 | | | | | |

Other rules: <column-level restrictions, sharing, who assigns roles>

## 4. Interface

### SCR-01 — <name>

- Kind: screen / form / view / page
- Purpose: <one line> · Serves: US-001
- Shown to: ROLE-01
- Contains: <the fields, lists and actions on it>
- Key controls and their names: <e.g. `btnSubmit` "Submit", `txtAmount` "Amount">
- Leads to: SCR-02 on <action>
- States the user can see: <empty, loading, saved, error — and the text shown>

Navigation: <how the screens connect, or the model-driven navigation>

## 5. Automation

### FLOW-01 — <name>

- Serves: US-001
- Trigger:
- What it does:
- Runs under: <whose connection>
- If a step fails:

Business rules and validations: <rule, where it is enforced>

## 6. Integrations

### INT-01 — <system or connector>

- Serves: US-001
- Direction and data:
- Authentication:
- Licence: standard / premium
- Allowed by connector policy: yes / no / to be confirmed

## 7. Configuration

| Environment variable or connection reference | Purpose | Differs per environment |
|---|---|---|
| | | |

## 8. Limits checked

| Limit | This app's numbers | How the design stays within it | Source checked |
|---|---|---|---|
| | | | |

## 9. Testing needs

- Test accounts: <one per role>
- Seed data: <records that must exist before tests run>
- Anything hard to test and how the design helps:

## 10. Decisions

| Decision | Alternative | Why |
|---|---|---|
| | | |

## 11. Coverage

One row per story.

| Story | Tables | Screens | Roles | Flows | Integrations | Criteria the design cannot meet |
|---|---|---|---|---|---|---|
| US-001 | TBL-01 | SCR-01 | ROLE-01 | – | – | – |
