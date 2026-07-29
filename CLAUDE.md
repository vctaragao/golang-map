# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is an **Obsidian vault**, not a software project. There is no code, build,
test, or lint step — it is a personal learning knowledge base for mastering Go
("Golang Expert Map"). Content is authored in Markdown with Obsidian extensions
(`[[wikilinks]]`, `#tags`, Mermaid diagrams) plus one Obsidian Canvas file.

Because there is no toolchain, "working in this repo" means editing Markdown:
adding/expanding topic notes, keeping links and the study order consistent, and
writing long-form teaching "Article" sections.

## Structure

- `Golang Expert Map.md` — the hub note. Holds the Mermaid topic graph, the full
  list of Knowledge Areas, the **Study Order**, Suggested Progression, and
  Milestones. This is the entry point; treat it as the source of truth for which
  topics exist and in what order they should be learned.
- `Golang Expert Map.canvas` — Obsidian Canvas (JSON) mirroring the same topic
  graph visually. If you add/rename/reorder a topic, update the canvas too so it
  stays in sync with the hub note.
- One Markdown file per topic (e.g. `Concurrency.md`, `Types and Interfaces.md`).
  Filenames contain spaces and match the `[[wikilink]]` and Mermaid node labels
  exactly — renaming a file means updating every referencing link and the canvas.

## Topic note conventions

Each topic note follows a consistent template. Preserve these section headings
and order when creating or editing notes:

1. `# <Topic>` title
2. `Related: [[...]], [[...]]` — wikilinks to the hub and adjacent topics
3. `## Mastery Areas` — bullet list of subtopics to learn
4. `## You Should Be Able To` — capability outcomes
5. `## To do` — Markdown checkboxes (`- [ ]` / `- [x]`); completed learning items
   are sometimes struck through with `~~...~~` in Mastery Areas
6. `## Real Life Project` — a concrete project that exercises the topic
7. `## References` — official Go docs/blog links and books
8. `## Article` (optional) — long-form original teaching prose the user writes to
   explain the topic in their own words, with Go code examples in fenced ```go
   blocks (see `Syntax and Core Semantics.md` for the fullest example)

## Priority tags

The hub note and Knowledge Areas list use these tags to signal learning priority.
Reuse them, don't invent new ones:

- `#must-add` — high-value for expert backend/systems Go work
- `#nice-to-add` — useful for specialized integration/platform work
- `#niche` — only if goals need low-level or specialized environments

## Editing guidance

- Keep `[[wikilink]]` targets, Mermaid node labels, filenames, and the canvas
  consistent with each other — an inconsistency breaks Obsidian navigation.
- When adding a new topic, wire it into `Golang Expert Map.md` in all the places
  a topic appears: the Mermaid graph, Knowledge Areas, Study Order, and (as
  relevant) Suggested Progression/Milestones — and add it to the canvas.
- The "Article" sections are the user's own explanations. When asked to extend
  them, match the existing conversational, example-first teaching voice rather
  than producing terse reference text; verify Go code snippets are correct.

## Study & review workflow

This vault is used for **active learning**. The user writes the notes to learn;
the goal is for them to fix their own understanding, not to have it fixed for
them. So:

- **Do not make content changes directly.** When the user asks you to review a
  section, respond with the errors, problems, missing parts, and feedback you
  find so they can correct it themselves and learn from it. Explain *why*
  something is wrong or incomplete, not just *what* to change.
- **The only edits you may apply directly are typos** (spelling, obvious
  slips). Anything touching meaning, code, or explanation should be surfaced as
  review feedback, not edited in.
- Only make larger content changes when the user *explicitly* asks you to edit
  or write, overriding the default review-only behavior.
- When reviewing Go code snippets, verify they actually compile and behave as
  the prose claims, and call out mismatches between the two.
