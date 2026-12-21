---
name: bonyan-plugin-documentation
description: Use when writing or updating the technical reference (docs/reference.md) of a Bonyan-architecture plugin, or when a finished task changed the plugin's contract, behavior, config, or errors. Triggers on requests like "document this plugin", "write the reference", "update the plugin docs".
---

# Plugin Reference (Bonyan)

Writes `docs/reference.md`, the plugin's complete, self-contained technical reference, in **Persian**. Fill it out after the plugin is implemented and tested. It ships alongside the plugin's code and is read by other developers and models integrating the plugin, not by the Core. Keep every section factual and short.

This skill writes only `docs/reference.md`. The other documents have their own skills and are not duplicated here:
- `docs/requirements.md` (non-technical, pre-build): `plugin-requirements/SKILL.md`
- `README.md`: `readme/SKILL.md`
- `docs/introduction.md` (plain-language): `introduction/SKILL.md`

**Self-contained.** Someone must be able to understand and use the plugin from this file alone, without reading any other document first. "Use" here means **consume/integrate** the plugin's public contract — not maintain its internal code. Never document something a consumer doesn't need in order to integrate the plugin; that is a maintainer's concern, not this document's (see "Never" below for the concrete case this excludes).

**The manifest is always the authoritative contract.** If this file and the plugin's actual `manifest.json` ever disagree, the manifest wins: this document describes and explains the manifest, it never overrides it. If you find a mismatch, fix whichever one is actually wrong rather than documenting the disagreement.

## When to touch it

- **After the plugin is implemented and tested**: write the whole file.
- **After a finished task** that changed the plugin's contract (`provides`, `events`, `dependencies`), behavior, config, or errors: fix only the affected sections. Tasks that change none of these (refactors, tests) leave it alone.

## Sections

Use these exact Persian headings, in this order, in `docs/reference.md`:

| Heading (Persian) | Covers |
|---|---|
| `## هدف` | What this plugin is responsible for: one or two sentences. |
| `## وابستگی‌ها` | Every service declared in the manifest's `dependencies`: nothing more, nothing less. Split by kind — **الزامی** (`vendor.other-plugin.service`: why it's needed) and **اختیاری** (`vendor.other-plugin.service`: what capability is reduced without it). |
| `## API عمومی` | The manifest's `provides` is the formal contract; this section only explains how to use it, it does not restate or redefine it. For every method declared there, add a short usage example: not just a copy of `params`/`returns`, but how a caller actually calls it. Do not document a method here that isn't in the manifest. |
| `## رویدادها` | Every event in the manifest's `events`: nothing more, nothing less — name, when it's triggered, and what data it carries. Do not document a published event that isn't declared there. Separately, you may note events from *other* plugins this one listens to (listening never requires a manifest declaration), clearly labeled "listens to" and not mixed in with what this plugin publishes. |
| `## مرجع خطاها` | Every error code this plugin can return, in which situation, and whether it's `operational` or `critical`. |
| `## پیکربندی` | Every config key: type, whether required, default value. |
| `## قواعد کسب‌وکار` | Plain-language description of every business rule this plugin enforces: no code, just the rule (e.g. "a transaction cannot be created with a negative amount"). |
| `## محدودیت‌ها` | What must not be done with this plugin: explicit non-goals or misuse warnings. |

## Conditional sections — include only when actually applicable

A plugin that is simple and self-contained needs none of these. Add one only when the plugin genuinely has that need; do not pad with an empty section for shape's sake.

| Heading (Persian) | When to include |
|---|---|
| `## قرارداد توسعه‌پذیری` | This plugin defines a brand-new extensible plugin-type/adapter contract that other packages are meant to implement (e.g. a plugin that lets other packages register a new storage backend or transport by implementing a fixed set of methods). List the exact methods/capabilities any such implementer must provide — this is the one place in this document family where an actual technical contract for a *third party's future code* belongs, since it's part of what makes this plugin usable, not an internal implementation detail. |
| `## نکات استفاده` | The plugin has a genuinely non-obvious deployment/runtime requirement beyond a normal install — e.g. the exact import-map entries a bundler-free browser consumer needs (including transitive dependencies, not just the plugin's own direct ones), a required polyfill, or a platform-specific caveat. Don't use this section for anything that belongs in `## API عمومی`'s usage examples instead. |

## Never

- Document a method, event, config key, or error the manifest and code do not have.
- Leave a disagreement between this file and the manifest in place.
- Copy README or introduction content into this file beyond Purpose and Dependencies.
- **List the plugin's internal file/folder layout.** A consumer integrating this plugin never needs to know where `sanitize.js` lives to call `renderFragment()` — that information serves a maintainer, not an integrator, and this document's stated audience is the integrator. It is also uniquely prone to staleness among everything else in this document: unlike API examples or business rules (which require synthesis a directory listing can't give you), a file list is trivially and more reliably obtained by listing the actual folder — keeping a hand-written copy of it here adds drift risk for zero real benefit. (Contrast this with a **host app's** top-level layout, which genuinely is part of a contract a developer must follow — that belongs in `project-structure/references/host-app-layout.md`, not here.)
