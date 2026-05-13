# Harness Engineering Wiki — agent schema

This repo follows the **LLM Wiki** pattern (see `llm-wiki.md`): a compounding markdown wiki maintained by the agent, backed by immutable raw sources.

## Layers

| Layer | Path | Who edits | Purpose |
|-------|------|-----------|---------|
| Raw sources | `raw/` | Human only | Immutable inputs: articles, papers, notes, assets. Agent reads, never modifies. |
| Wiki | `wiki/` | Agent (you) | Summaries, entities, concepts, comparisons, synthesis. Human reads; agent writes. |
| Schema | `AGENTS.md` (this file) | Human + agent | Structure, conventions, workflows. Co-evolve as the wiki grows. |

## Directory map

- `raw/articles/` — clipped or saved articles (markdown/text).
- `raw/papers/` — papers and long-form PDFs or extracted text.
- `raw/notes/` — meeting notes, transcripts, misc source text.
- `raw/assets/` — images and downloads referenced from raw or wiki (keep paths stable).
- `wiki/entities/` — people, orgs, products, systems as first-class pages.
- `wiki/concepts/` — ideas, patterns, definitions.
- `wiki/sources/` — one page per ingested source (summary + pointers into entities/concepts).
- `wiki/comparisons/` — explicit A-vs-B or multi-way comparison pages.
- `wiki/index.md` — catalog: links, one-line blurbs, optional metadata; **update on every ingest**.
- `wiki/log.md` — append-only timeline; **append on every ingest, notable query, or lint pass**.
- `wiki/overview.md` — map of the domain and how major topics connect.
- `wiki/synthesis.md` — evolving thesis / “what we believe now”; reconcile contradictions here or in linked pages.

## Workflows

### Ingest

1. New material lands under `raw/` in the appropriate subtree (human curates placement).
2. Read the source; discuss takeaways with the user if needed.
3. Create or update `wiki/sources/<slug>.md` for that source.
4. Update `wiki/entities/`, `wiki/concepts/`, `wiki/comparisons/` as needed; add cross-links `[[like-this]]` where helpful.
5. Refresh `wiki/overview.md` / `wiki/synthesis.md` if the big picture shifted.
6. Update `wiki/index.md` to reflect new or changed pages.
7. Append to `wiki/log.md` with prefix: `## [YYYY-MM-DD] ingest | <short title>`.

### Query

1. Read `wiki/index.md` first to locate relevant pages, then open those files.
2. Answer with citations to wiki paths (and raw paths when quoting originals).
3. When the answer is durable (analysis, comparison, new connection), add a wiki page and link it from `index.md`; append `## [YYYY-MM-DD] query | <topic>` to `log.md`.

### Lint (on request)

Check contradictions, stale claims vs newer sources, orphans (no inbound links), missing entity/concept pages for repeated terms, weak cross-references. Log as `## [YYYY-MM-DD] lint | <scope>`.

## Conventions

- Prefer Obsidian-style `[[wiki/Page]]` links where the team uses Obsidian; otherwise standard markdown links to relative paths work in git.
- Optional YAML frontmatter on wiki pages (`tags`, `date`, `sources`) is encouraged if Dataview or filtering is desired later.
- Filenames: lowercase, hyphen-separated slugs (e.g. `my-topic.md`).
- Raw files are **never** edited by the agent; if extraction is needed, write derived notes under `wiki/sources/` or `wiki/concepts/`, citing the raw path.

## Harness domain

Default focus for this wiki: **Harness** engineering knowledge (CI/CD, pipelines, platform usage, internal practices). Adjust `overview.md` and categories in `index.md` as the corpus grows.
