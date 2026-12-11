---
name: laminar-mcp
description: Work on a Laminar demand from a coding agent through the Laminar MCP — read it and start working on it, record the handoff in its anchored context, and close it after ship. Use when starting, resuming, handing off or closing a demand by its custom ID (e.g. TAL-123) in a coding session. Every other Laminar workflow comes from the MCP's load_skill.
---

# Laminar MCP — working on a demand

The Laminar MCP now serves its own skills: its server instructions and `load_skill` cover slicing, creating and placing demands, writing them, acceptance criteria, the story map, work item changes, research, adding Source Contexts and hours pressure. Load those from the server; this file only covers working on a demand from a coding session, until the MCP serves it too (TAL-181). Server `tools/list` and instructions win over this file.

## Scope and IDs

- `get_current_context` → `list_clients` / `list_products` → `set_context` (clientId, then productId) when a tool asks for a client or product. Boards need neither: `list_boards` → `list_board_work_items`.
- `query` / `workItemQuery` take a `customId` (`TAL-123`) or the internal `workItemId`. `get_valid_transitions`, `update_work_item`, `add_blocker` and `move_work_item_to_step` need the internal `workItemId`, read it with `get_work_item` first. Send the `descriptionVersion` you read; on `DESCRIPTION_VERSION_CONFLICT`, read again and retry. Never pass free text to `get_work_item`; find the `customId` with `search_work_items` or `list_work_items`.

## Confirmation

A specific request is its own confirmation: when the user names the demand and the action ("close TAL-123", "move TAL-123 to Review"), call the write tool with `confirmed: true` directly and show the result. Anything you propose yourself (assigning the user, moving to doing, a plan) is shown first: call with `confirmed: false`, show the summary, and call again with `confirmed: true` only after the user agrees.

## Start or resume a demand

1. `get_work_item` → `get_work_item_anchored_context` → `research_product_context` (mode `standard`, `focus: { workItemQuery: customId }`).
2. Summarise the problem, acceptance criteria, decisions and what the anchored context says is done and left.
3. Offer, as proposals: assigning the user (`list_team_members` → `assign_work_item`) and moving it to the doing status (`get_valid_transitions` → `transition_work_item` to the next `touch` status after the current one, not the group's first). A transition ends active attributions, so assign after transitioning.

## Record the handoff

`get_work_item_anchored_context` → merge your changes into its sections (`decisions`, `constraints`, `openQuestions`, `stateItems`, `scope`, `outOfScope`, `scenarios` with coverage `not_covered` | `partial` | `covered`) → `put_work_item_anchored_context` with the `expectedVersion` you read (`0` for a new one, which needs at least one `scope` item). The put replaces the whole document, so resend every section you keep. On `ANCHORED_CONTEXT_VERSION_CONFLICT`, read again, merge and retry. Fold in repository signals (branch, pull request, commits) when relevant.

## Close a demand after ship

1. **Anchored context**: if everything was done, mark every `stateItem` done and every scenario `covered`, clear `openQuestions`, keep `scope`, and put it as above.
2. **Description**: when the scope changed during the work, `get_work_item` (`descriptionFormat: "json"`) → update In scope, Decisions, Out of scope and Open questions (an answered question moves to Decisions), and merge new scenarios into Acceptance criteria when the demand has them → `update_work_item`. Send the `descriptionVersion` you read; on `DESCRIPTION_VERSION_CONFLICT`, read again and retry. The template is the MCP's `demand-writing` skill (`load_skill`), also in [references/demand-templates.md](references/demand-templates.md). QA reads the description; the next developer reads the anchored context.
3. **Status**: ask whether it goes to the next status in order or straight to the final Done (`get_valid_transitions` returns the whole group; the workflow is advisory). Never walk the intermediate statuses one by one: that records lead time nobody spent. When the user already named the target ("close TAL-123 straight to Done"), move it without asking.

## Release conventions

The current or active release ("release atual", "current release") is the first item of `list_story_map_releases`, ordered by position, whatever its name. Both release lists return only active releases; when empty, say there is no active release instead of using an archived one.

## Pitfalls

| Symptom | Fix |
|---------|-----|
| Asked "may I?" after the user named the demand and the action | That request is the confirmation; execute with `confirmed: true` |
| Assigned or moved a demand the user only asked to read | Those are proposals; ask first |
| Anchored context lost sections after a put | The put replaces the document; resend every section, `scope` included |
| `ANCHORED_CONTEXT_VERSION_CONFLICT` | Read again, merge, retry with the new `expectedVersion` |
| Walked a demand through every status to reach Done | Ask "next status or final Done?" and transition once |
| Scope or scenarios changed only in the anchored context | Also update the description with `update_work_item` |
| `get_valid_transitions` called with a customId | Read the `workItemId` with `get_work_item` first |
| Followed this file for slicing, creating demands, research, uploads or hours | Use the MCP's `load_skill` for those |
