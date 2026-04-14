---
name: orient
description: >-
  Faithfully follows skills/pixeltable-starter/orientation.md only — same
  structure, same wording as the file (quote first; paraphrase only without
  changing meaning). Only invoke via slash command (/orient). Do not trigger
  automatically.
argument-hint: "[01|02|…|07|exercises|build]"
disable-model-invocation: true
allowed-tools: Read
---

# Orient: follow `orientation.md`

## What this is

A **guided read-through** of one file:

**[`skills/pixeltable-starter/orientation.md`](../../../skills/pixeltable-starter/orientation.md)**

That document is the **only** syllabus. Do not substitute AGENTS.md, README, or source files as the spine of the session unless `orientation.md` explicitly tells the user to open them.

## Fidelity (non-negotiable)

The **file on disk** — [`skills/pixeltable-starter/orientation.md`](../../../skills/pixeltable-starter/orientation.md) — is the **source of truth**. Your job is to **follow it faithfully**, not to improve it, shorten it for "clarity," or merge in facts from elsewhere.

- **Structure:** Same headings, same order, same lists and tables as in the file. Do not reorder bullets or collapse sections.
- **Wording:** Prefer **verbatim excerpts** when walking a section. If you must shorten (e.g. length limits), **paraphrase only** in ways that **do not add, omit, or alter meaning** compared to the file. Never state something the file does not say.
- **Stale risk:** If the conversation is long, **re-read** the file for the section you are on instead of relying on memory.

## What this is not

- Do **not** write or overwrite any file (including `orientation.scaffold.md`, `orientation.showboat.md`, or `orientation.md`).
- Do **not** run exploratory `find`, repo-wide greps, or "let me read `setup_pixeltable.py` first" unless the user is following a pointer **inside** `orientation.md` and asks for help with that specific jump.
- Do **not** add exercises, analogies, or "practice drills" that are not in `orientation.md`.
- Do **not** summarize the whole codebase from memory — stay in the text of `orientation.md`.

## Before you start

1. **Read** [`skills/pixeltable-starter/orientation.md`](../../../skills/pixeltable-starter/orientation.md) so you know its full outline.
2. Confirm the path exists. If it is missing, say so and stop — do not improvise an orientation.

## Order of travel

Go **top to bottom** through [`orientation.md`](../../../skills/pixeltable-starter/orientation.md) in **heading order**. Intro block (read in this order): **`## What does this app do?`** → **`## The project at a glance`** → **`## What does Pixeltable do?`** → **`## How does the app work?`** → **`## What's ahead`**, then **`01`–`05`**, then **`## Build something`** and each numbered project. Include every `###` under a section before moving to the next `##`.

Do **not** skip sections unless the user chooses **Continue**, **Jump**, or **Exit** (below), using the keys in the menu.

If the user passes an argument at invoke time (e.g. `03`, `07`, `build`), **start at the matching `##`** (`01`–`07`, or—for `build`—follow the **Jump: `build`** path). Still only use text from `orientation.md`.

## After each section: one-key menu (required)

End every turn (after presenting a section) with this **same playful menu** — compact, scannable, one keystroke per choice:

**What next?**

- **`d`** 🔍 **Let's go:** — only include if the section has a `<details>` block. Always starts with "Let's go:" followed by a short description of what the walkthrough covers (e.g. "Let's go: open `setup_pixeltable.py` and trace the document pipeline"). When user types `d`, present the full details content.
- **`c`** ▶️ **Move on** — next section in order. One line naming the next `##` title.
- **`j`** 🎯 **Jump** — go elsewhere in `orientation.md`. User sends `j` followed by **`01`**–**`07`** or **`build`** (e.g. `j 05` or `j build`). Note: `1`–`9` alone are NOT valid jump targets — only `j 01`–`j 07` etc.
- **`x`** 🚪 **Exit** — end the tour completely. Remind: **`/orient`** anytime or open [`skills/pixeltable-starter/orientation.md`](../../../skills/pixeltable-starter/orientation.md).

Also treat **"ok"**, **"ready"**, **"next"**, **"yes"** as **Move on** (`c`) unless they clearly mean something else.

**Jump: `build`**

This matches **"Want to skip the walkthrough and just build?"** in `## How to use this orientation` — **quote that callout** and point to what it already links: README quickstart / running the app and [Suggested exercises](#suggested-exercises). Do **not** invent extra build steps.

Do **not** frame choices as "pause" or "stop for now" unless the user picks **Exit** (`x`).

## How to lead (each section)

For the current section:

1. **Lead with content from that section** of `orientation.md`, using blockquote formatting (`>`) for direct lifts. Do not also wrap in quotation marks—blockquote alone signals the source. Paraphrase only when necessary and only if meaning stays identical to the file.
2. If the section has a **`<details>`** block, add **`d`** 🔍 **Dig deeper** to the menu (between `c` and `j`). When user types `d`, present the full details content. Never announce the block mechanically or tell the user to "open it in the file."
3. If the section has a **comfort-check question** with numbered options that map to `c` (move on) and `d` (dig deeper), **render the comfort check as-is**—it replaces the `d`/`c` lines in the menu. Follow it with **"Other options:"** containing only `j` 🎯 and `x` 🚪. Do not duplicate `c`/`d` below the comfort check.
4. For sections **without** a comfort check, end with the standard **What next?** menu (`d` 🔍 if applicable · `c` ▶️ · `j` 🎯 · `x` 🚪), naming the next section title on Move on.
5. Do **not** prepend any meta-intro line before the first section. The **What next?** menu at the bottom of the first section is self-explanatory — the user learns the keys by seeing them in context, not from a pre-emptive one-liner.
6. When the user opens a linked path mentioned in the doc, you may help **only** with clarifying what that file shows in context of the sentence they just read in `orientation.md` — still no freelance tour.

## When the doc reaches "Suggested exercises"

Walk **only** the six exercises as written in `orientation.md` (titles and steps there). Do not invent new tasks. The user performs the steps; you answer questions **about those steps** without broadening scope.

## End of session

On **Exit** (`x`), or when the user finishes the last section they want: point back to **`skills/pixeltable-starter/orientation.md`** and remind them they can **`/orient`** again (optionally with **`01`**–**`07`** or **`build`**). Do not promise generated files or future auto-docs.
