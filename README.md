# Software Architecture Guide

A searchable knowledge base about software architecture, written for non-architects: https://arc.fuet.ch

- concept articles, organized by topic, each with its public sources,
- beginner guides: how to start the architecture of a project, what must exist first, what to do if it is missing,
- llms.txt v2 files and a Markdown version of every page, so LLMs can use the site,
- an arc42 review checklist: give an LLM one link and your arc42 document, get a review.

## Vision and principles

The site is an **entry point** to the most important software architecture topics, for readers who are not architects and for LLMs.
It is not a full reference. Pages are short, and the sources and links carry the detail.

1. **Entry point first.** A page says what a topic is, when it matters and where to read more.
2. **Every statement has a public source,** and the text is in our own words.
3. **All or none.** A closed set (for example the ISO 25010 characteristics, the EIP patterns, the arc42 chapters) is covered completely or by one overview page, never partly.
4. **Standards over inventions.** Quality models follow ISO/IEC 25010:2023 only. arc42 and its quality model are the preferred catalogs for tactics and approaches. They are linked, never copied (docs.arc42.org and the quality model are CC BY-SA 4.0).
5. **One entry point per topic,** in a reading order where one exists.

The detailed rules and the automated checks are in `CLAUDE.md`.

**How it was made:** LLM agents researched each topic on the public web and wrote the first version. Since then the
content was edited with an LLM assistant: overlapping pages were merged and statements without a source were removed.
An LLM claim check compares each article with the pages in its source list. The articles are machine-generated and not
reviewed by a person.

## Checks

- `uv run python -m pipeline.build` also runs the content checks. It fails on: pages under 150 words, pages without sources, unknown references, 2011-model wording, tactic page naming, missing title prefixes in notation groups, duplicate order numbers, empty sections, blank-line runs left by deleted text, pages that refer to themselves, and `[src:N]` source markers without a matching source. It warns on: pages over 650 words, single-source pages, orphan pages, and "tradeoff" spelling.
- `uv run python -m pipeline.claimcheck [SLUG ...]` checks articles against their sources with Claude (your subscription). Without slugs it checks the pages and guides changed since the last commit and fails on unsupported or contradicted claims. Guides are checked against the concept pages they link. It warns when a source could not be read in full.
- `uv run python -m pipeline.fixaudit` compares the pages with the last commit and reports edits that left broken text (a sentence that refers to a deleted one, or a stub). Run it after fixing claim-check findings.
- `uv run python -m pipeline.linkcheck` checks that every source URL still loads and is not a captcha page (about 10 minutes for the whole site, with a progress counter).

The rules for writing and fixing content (sources, own words, all or none, titles and slugs, how to fix findings) are in `CLAUDE.md`.
- `uv run pytest` runs the unit tests.

## Build

1. `docker compose up -d` starts a local [Kroki](https://github.com/yuzutech/kroki) for the diagrams.
2. `uv run python -m pipeline.build` builds the site into `site/dist/` and runs the checks. It also writes the data for the hover cards on links (`site/public/previews.json`) and the graph of linked pages in the right sidebar (`site/public/graph.json`).
3. `cd site && npm run dev` for a local preview.

Self-hosting: set `SITE_URL` in `compose.yml`, then `docker compose --profile site up -d --build`; nginx serves the
site on port 8080. Re-run after changing `content/`.

## Design

The look is the Mediterranean Monograph system of [TORRES.](https://github.com/gabrieltorresgamez/TORRES.), vendored in `site/src/styles/torres/`. Its Source Serif 4, Source Sans 3 and Source Code Pro fonts are not CC0: they are under the SIL Open Font License 1.1 (`site/public/licenses/`).
