# Vault Schema (`wiki/schema.yml`)

Every vault carries one machine-readable file, `wiki/schema.yml`, that maps each page type to its folder, sub-index, template, and frontmatter contract. It is the schema of record: skills read it before filing pages instead of assuming folder names, and it is updated whenever the vault grows a new page type.

Why it exists: the scaffold-time structure choice used to live only in prose (the vault CLAUDE.md and the mode docs), and nothing operational ever read it back. Any vault whose layout diverged from the default silently broke ingest, query, lint, and save. The schema file closes that loop.

Location: `wiki/schema.yml`. It lives with the content it describes and travels with the vault. Obsidian hides non-`.md` files by default, so it does not clutter the explorer. Do NOT place it in `.vault-meta/` — that directory's existence is part of DragonScale feature detection, and the schema is core, not opt-in.

This file is the canonical definition of the format. The starter schema in `bin/setup-vault.sh` and the plugin seed vault's `wiki/schema.yml` are derived copies — update them when this file changes.

---

## Format

```yaml
version: 1
purpose: "One-sentence description of what this vault is for"

# Invariant spine. Same paths in every vault; every skill reads these.
# Listed for completeness — do not relocate them.
spine:
  index: wiki/index.md
  log: wiki/log.md
  hot: wiki/hot.md
  overview: wiki/overview.md

# Content page types. One entry per type; `folder` is required,
# `index` and `template` are optional (omit if the folder has none).
# Declare `index:` only once the _index.md actually exists — typically
# when a folder reaches ~10 pages. Lint treats every declared path as
# required, so a fresh scaffold should omit index lines.
types:
  concept:
    folder: wiki/concepts/
    index: wiki/concepts/_index.md
    template: _templates/concept.md
    description: "ideas, patterns, frameworks"
    frontmatter:
      required: [type, status, created, updated, tags]
      optional: [aliases, sources]
  entity:
    folder: wiki/entities/
    index: wiki/entities/_index.md
    template: _templates/entity.md
    description: "people, orgs, products, repos"
    frontmatter:
      required: [type, status, created, updated, tags]
  source:
    folder: wiki/sources/
    index: wiki/sources/_index.md
    template: _templates/source.md
    description: "one summary page per raw source"
    frontmatter:
      required: [type, status, created, updated, tags]
  question:
    folder: wiki/questions/
    template: _templates/question.md
    description: "filed answers to user queries"
    frontmatter:
      required: [type, status, created, updated, tags]
  comparison:
    folder: wiki/comparisons/
    template: _templates/comparison.md
    description: "side-by-side analyses"
    frontmatter:
      required: [type, status, created, updated, tags]
  domain:
    folder: wiki/domains/
    index: wiki/domains/_index.md
    description: "top-level topic areas"
    frontmatter:
      required: [type, status, created, updated, tags]

# Non-content folders skills may write to. Optional section.
meta_folders:
  meta: wiki/meta/          # dashboards, lint reports, conventions
  canvases: wiki/canvases/  # canvas files
  folds: wiki/folds/        # DragonScale fold pages (opt-in)

# How the schema grows. This is the co-evolution loop: structure is
# added when content demands it, not speculated up front.
evolution:
  trigger: "3+ pages that fit no existing type"
  procedure: >
    Propose the new type to the user with a name, folder, and frontmatter
    sketch. On approval: add it to this file, create the folder and
    _index.md, derive a template into _templates/, and record the schema
    change in wiki/log.md.
```

The example above is the **standard layout** — the `/wiki` scaffold's default. Preset or custom scaffolds (see `modes.md`) produce the same spine with their own `types:` section.

---

## Consumption contract

Every skill and agent that files, reads, or validates wiki pages follows this order:

1. **Read `wiki/schema.yml` first.** File each page into its type's `folder`, update that type's `index` if one is declared, and honor the `frontmatter.required` list.
2. **If the file is absent**, fall back to the standard layout above. This keeps every pre-schema vault working unchanged. Offer to generate the schema via ADOPT (below) once, without blocking the current operation.
3. **Never guess paths.** If content fits no declared type, do not shoehorn it into the closest folder — trigger the `evolution` procedure instead.

Renames and moves: whoever moves a folder or renames a type updates `schema.yml` in the same operation and logs it.

---

## ADOPT: generating a schema for an existing vault

For vaults that predate the schema, or were built by hand with a custom structure (e.g. `frameworks/` + `practices/` + `applications/`):

1. Inventory the structure: list folders under `wiki/`, and collect the distinct frontmatter `type:` values in use (Grep, sample a few pages per folder).
2. Draft a `schema.yml` mapping each observed type to its observed folder. Flag anomalies — folders with mixed types, types spread across folders, pages with no type — rather than resolving them silently.
3. Show the draft to the user and incorporate corrections.
4. Write `wiki/schema.yml`, add a pointer line to the vault CLAUDE.md, and log the adoption in `wiki/log.md`.

ADOPT records what exists. It never moves, renames, or retypes pages — structural cleanup is a separate, user-approved operation (and `wiki-lint` will flag mismatches once schema conformance checking exists).
