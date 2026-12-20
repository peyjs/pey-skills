# UI Map — Decisions

Covers: *why* a product or UX decision about the UI was made — not what the UI currently does technically (every other UI Map file covers that). This is the file that answers "why does it work this way?" months or years later, when the person who'd remember isn't in the conversation anymore. Since this project is built incrementally by AI models across many sessions, without this file the reasoning behind a choice exists only in a past chat transcript, which is effectively lost.

## When to Add an Entry

**Default to not adding one.** This file is for the rare decision, not the routine one — most finished UI work, including most individual choices made while implementing it, should close without an entry here.

Add an entry only when **all three** of these hold at once:
1. It wasn't the "obvious" default.
2. It could reasonably have gone another way, and a future session might otherwise "fix" it back to the more obvious option without knowing it was already considered and rejected.
3. It affects more than one component, or shapes a pattern other components are expected to follow.

**Examples that qualify:** showing a confirmation dialog before a destructive action (sets a pattern every future destructive action must follow); hiding an entire feature behind a flag (future sessions could easily "clean it up" by removing the flag); choosing to split a long form across three pages instead of one (shapes how every future multi-step form in this project is expected to work).

**Examples that do NOT qualify, even though a choice was made:** the exact wording of one component's empty-state message (local to one component, no reuse risk); which spacing token or icon to use (covered by existing design tokens, not a product decision); a one-off validation message for a single field; a component-local default value. When in doubt, the question to ask is: *if a future session changed this without reading this file, would anything beyond this one component actually break or regress?* If the honest answer is no, don't log it.

Don't log routine technical choices already covered by `bonyan-ui`'s fixed conventions (e.g. "we used Shadow DOM" — that's just following the architecture, not a project decision) or by `shared-infrastructure.md` (a token or key's existence, which is a fact, not a decision needing justification).

## Entry Template

Copy this for each new entry, append to the bottom of this file (chronological order, oldest first, so the log itself reads as project history). **Every entry gets a unique, stable ID** — `UI-001`, `UI-002`, and so on, incrementing, never reused even if a decision is later reversed (a reversal is a new entry that references the old ID, not a renumbering). Other files (`user-flows.md`, a component's own doc) reference a decision by this ID, not by its title, since titles can be edited without breaking a reference but an ID reference must stay stable.

```
### UI-<NNN>: <short title>
**Date:** <YYYY-MM-DD>
**Decision:** <one or two sentences — what was decided>
**Context:** <why this came up — what problem or question prompted it>
**Alternatives considered:** <what else was on the table, briefly, and why it wasn't chosen>
**Consequences:** <what this means going forward — e.g. "every destructive action in this project must follow this same confirmation pattern">
**Related:** <link to the component doc(s) or user flow this touches, if any>
```

## Log

_(entries go below, oldest first)_
