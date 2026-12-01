# Publishing to a tracker

The workspace is the source of truth. A tracker (Azure DevOps, Jira, GitHub, or another) holds a copy so that the team can plan and follow the work where they already do. Publishing copies approved work outward, in one direction.

Publishing creates and changes items that other people see. It runs only when the app's profile has `Publish: on`, only for stages that are `approved`, and the first publish for an app is shown to the person as a list of what would be created before anything is sent.

## What goes where

The profile's *Tracker* section names the system, the project and the item types. Where it doesn't say, use these defaults and note in the hand-back that you did.

| From the workspace | To the tracker | After stage |
|---|---|---|
| `US` with its criteria | a story item; the criteria go in the item's acceptance-criteria field or description, keeping their `AC` IDs | 2 |
| `TC` | a test case item, linked to its story | 4 |
| `DEF` | a bug item, linked to the story and test case | 6 |
| intake, design, test plan, test report, release notes | wiki or document pages, if the profile names a docs target | when approved |

Put the local ID at the start of every item title (`US-004 — Submit a leave request`). It is how items are matched on the next sync and how people find the source.

## How to publish

1. **Find the connection.** Use whatever access to the tracker this session has: an MCP server, a CLI, an API. If there is none, say so and stop. Don't write to a different system and don't produce a pretend result.
2. **Read the map.** `tracker-map.md` lists every local ID already published with its tracker ID and URL. For an ID that is in the map, update the existing item. For one that isn't, search the tracker by the ID in the title before creating, in case an earlier run created the item and failed before recording it.
3. **Compare before overwriting.** If the tracker item differs from what was last published, someone edited it there. Don't overwrite. List these items for the person; if the edit should stand, it comes into the workspace through change control and is published from there.
4. **Create or update** the items, with links between them (story ↔ test case ↔ bug).
5. **Write the map.** Record the local ID, tracker ID, URL and date for each item as soon as it is created, so a run that fails halfway can be resumed.
6. **Hand back** what was created, updated, skipped and why.

Withdrawn items are closed or marked removed in the tracker with a note pointing at the `DEC` entry. They are not deleted.
