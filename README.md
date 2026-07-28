# Golang Expert Map

A personal, structured knowledge base for becoming deeply effective with the Go
language — its semantics, standard library, tooling, and the production ecosystem
around it. It is an [Obsidian](https://obsidian.md) vault: Markdown notes linked
with `[[wikilinks]]`, plus a visual Canvas of the topic graph.

There is no code to build or run here — the "artifact" is the notes themselves.

## How to use it

- Open the folder as an Obsidian vault to get working `[[wikilinks]]`, the graph
  view, and the Canvas. Any Markdown reader also works, just without navigation.
- **Start at [`Golang Expert Map.md`](Golang%20Expert%20Map.md)** — the hub note.
  It holds the topic graph, the full list of knowledge areas, and — most
  importantly — the **Study Order** to follow the notes in.
- **[`Golang Expert Map.canvas`](Golang%20Expert%20Map.canvas)** is the same topic
  graph as a visual Obsidian Canvas.

## How it's organized

- One Markdown file per topic (e.g. `Concurrency.md`, `Types and Interfaces.md`).
- Each topic note follows a consistent template:
  - **Related** — links to the hub and adjacent topics
  - **Mastery Areas** — the subtopics to learn
  - **You Should Be Able To** — capability outcomes
  - **To do** — a checklist of concrete learning tasks
  - **Real Life Project** — a project that exercises the topic
  - **References** — official Go docs/blog links and books
  - **Article** *(optional)* — long-form, original explanations written in my own
    words, with runnable Go examples

## Priority tags

Topics are tagged in the hub note to signal learning priority:

- `#must-add` — high-value for expert backend / systems Go work
- `#nice-to-add` — useful for specialized integration or platform work
- `#niche` — worth it only if your goals need low-level or specialized environments

## Progress

Learning progress is tracked inline: `- [ ]` / `- [x]` checkboxes in each note's
**To do** section, and finished items are struck through (`~~...~~`) in Mastery
Areas.
