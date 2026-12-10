# Demand templates

The default template for a work item's title and description, the same the MCP's `demand-writing` skill follows. Write in the conversation's language.

## Title

Pattern: **Who + Where/When + What (+ Why)**

- **Who** (required): the persona who does the What, taken from the conversation and the problem. Reuse existing persona names. Never "System" or a tool name. Write the title after the description.
- **Where/When** (required): the screen, moment or routine in the user's words.
- **What** (required): the expected behaviour, in the present tense.
- **Why** (optional): only when the title means little without it.

Features and bugs share the pattern. A chore, work the end user does not notice (a migration, a dependency update, a refactor), is a task in the infinitive: `Upgrade Next.js to v16`. Never prefix the type; it is its own field.

## Description

These sections, in this order, for features, bugs and chores. Headings follow the demand's language; in Portuguese they are Problema, Apoio, O que inclui, Decisões, O que não inclui and Perguntas em aberto. Leave out an optional section when it would be empty, and never repeat an item across sections.

1. **Problem** (always): one sentence, present tense, the problem only, with no solution or scope. For a bug, the broken behaviour and its root cause when known.
2. **References** (only with links the user shared): one clickable link per bullet, on descriptive text, never a bare URL.
3. **In scope** (always): high-level bullets, such as `User list`. No Gherkin, steps or field rules.
4. **Decisions** (only explicit ones from the conversations): never inferred, never a restatement of the scope.
5. **Out of scope** (always): what QA should not test here. Never a negation of the scope.
6. **Open questions** (only when something is unresolved): one per bullet; once answered, it moves to Decisions.

Acceptance criteria, when the user asks for them, go in their own Gherkin section after these, with keywords in the demand's language.
