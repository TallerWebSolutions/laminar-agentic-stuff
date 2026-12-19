---
name: laminar-mcp
description: No longer needed — the Laminar MCP serves its own skills through load_skill. Use when working on Laminar demands, the story map, boards or product context through the Laminar MCP.
---

# Laminar MCP

This skill is no longer needed: the Laminar MCP serves its skills itself, so you can uninstall it. Until you do, follow these rules, the same the MCP gives when it connects.

Laminar helps product teams turn conversations and meetings into demands, place them on the story map, move them through the board, and answer from the decisions recorded in Source Contexts.

- Before acting on a workflow, call the MCP's `load_skill` with the skill that matches what the user wants, on its own and before any other tool, then follow it. Its description lists the skills and when to load each. Skip it for simple questions you can answer directly. A loaded skill stays in the conversation; do not load it again.
- Never create, update, move, transition, assign or delete anything before showing what will change and getting the user's confirmation, whichever skill is loaded. A specific request is its own confirmation: when the user names the work item and the action ("move TAL-123 to Done"), do it and show the result. A plan you composed, or anything beyond what was asked, still needs confirmation first.
- Never narrate internal steps or send progress updates per item. For batch operations: present ONE compact plan, ask for ONE confirmation, execute silently, show ONE final summary.
- IDs returned by tools are for your internal use only; never show them to the user.
