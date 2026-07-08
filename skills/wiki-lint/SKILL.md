---
name: wiki-lint
description: >
  Health check the Obsidian wiki vault. Finds orphan pages, dead wikilinks, stale claims,
  missing cross-references, frontmatter gaps, and empty sections. Creates or updates
  Dataview dashboards. Generates canvas maps. Triggers on: "lint", "health check",
  "clean up wiki", "check the wiki", "wiki maintenance", "find orphans", "wiki audit".
---

# wiki-lint: Wiki Health Check

Run lint after every 10-15 ingests, or weekly. Ask before auto-fixing anything. Output a lint report to `wiki/meta/lint-report-YYYY-MM-DD.md`.

---

## Lint Checks

Work through these in order:

1. **Orphan pages**. Wiki pages with no inbound wikilinks. They exist but nothing points to them.
2. **Dead links**. Wikilinks that reference a page that does not exist.
3. **Stale claims**. Assertions on older pages that newer sources have contradicted or updated.
4. **Missing pages**. Concepts or entities mentioned in multiple pages but lacking their own page.
5. **Missing cross-references**. Entities mentioned in a page but not linked.
6. **Frontmatter gaps**. Pages missing required fields (type, status, created, updated, tags).
7. **Empty sections**. Headings with no content underneath.
8. **Stale index entries**. Items in `wiki/index.md` pointing to renamed or deleted pages.
9. **Schema conformance**. If `wiki/schema.yml` exists, validate pages and structure against it. See the **Schema Conformance** section below.
10. **Address validity** (DragonScale Mechanism 2). For every page that has an `address:` frontmatter field, validate the format. See the **Address Validation** section below.
11. **Semantic tiling** (DragonScale Mechanism 3, opt-in). Flag candidate duplicate pages (across all scanned types, not just concepts) via embedding cosine similarity. See the **Semantic Tiling** section below.

---

## Lint Report Format

Create at `wiki/meta/lint-report-YYYY-MM-DD.md`:

```markdown
---
type: meta
title: "Lint Report YYYY-MM-DD"
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: [meta, lint]
status: developing
---

# Lint Report: YYYY-MM-DD

## Summary
- Pages scanned: N
- Issues found: N
- Auto-fixed: N
- Needs review: N

## Orphan Pages
- [[Page Name]]: no inbound links. Suggest: link from [[Related Page]] or delete.

## Dead Links
- [[Missing Page]]: referenced in [[Source Page]] but does not exist. Suggest: create stub or remove link.

## Missing Pages
- "concept name": mentioned in [[Page A]], [[Page B]], [[Page C]]. Suggest: create a concept page.

## Frontmatter Gaps
- [[Page Name]]: missing fields: status, tags

## Stale Claims
- [[Page Name]]: claim "X" may conflict with newer source [[Newer Source]].

## Cross-Reference Gaps
- [[Entity Name]] mentioned in [[Page A]] without a wikilink.
```

---

## Naming Conventions

Enforce these during lint:

| Element | Convention | Example |
|---------|-----------|---------|
| Filenames | Title Case with spaces | `Machine Learning.md` |
| Folders | lowercase with dashes | `wiki/data-models/` |
| Tags | lowercase, hierarchical | `#domain/architecture` |
| Wikilinks | match filename exactly | `[[Machine Learning]]` |

Filenames must be unique across the vault. Wikilinks work without paths only if filenames are unique.

---

## Writing Style Check

During lint, flag pages that violate the style guide:

- Not declarative present tense ("X basically does Y" instead of "X does Y")
- Missing source citations where claims are made
- Uncertainty not flagged with `> [!gap]`
- Contradictions not flagged with `> [!contradiction]`

---

## Schema Conformance

Runs only if `wiki/schema.yml` exists. When it is absent, skip this section entirely — no flags, not even informational. Pre-schema vaults are not penalized; the wiki skill's ADOPT operation generates a schema on request.

When present, read the schema (format: `skills/wiki/references/schema.md`) and check:

1. **Type/folder mismatch**: every page whose frontmatter `type` is declared in the schema must live in that type's `folder`. A `concept` page sitting in `wiki/entities/` is an **error**.
2. **Undeclared types**: pages whose frontmatter `type` appears in no schema entry (and is not `meta` or `fold`). **Warning** — either the type belongs in the schema (run the evolution procedure) or the page is mistyped.
3. **Missing structure**: every declared type's `folder` must exist, and any declared `index` or `template` path must exist. **Errors.**
4. **Unaccounted folders**: folders under `wiki/` that are neither a declared type's folder nor a `meta_folders` entry. **Warning** — schema drift; the folder was created without updating the schema.
5. **Frontmatter contract**: pages missing fields from their type's `frontmatter.required` list. This sharpens check 6 (Frontmatter Gaps) with per-type requirements instead of the global five.

Lint observes only. Do not move pages, create folders, or edit `wiki/schema.yml` during lint. Fixes are user-approved follow-ups; new types go through the schema evolution procedure.

### Output section in the lint report

```markdown
## Schema Conformance
- Schema: wiki/schema.yml (version N, M types declared)
- Pages checked: N (X conforming, Y errors, Z warnings)

### Errors
- [[Page Name]]: type `concept` but filed in `wiki/entities/` (schema says `wiki/concepts/`).
- Type `question` declares template `_templates/question.md`, which does not exist.

### Warnings
- [[Page Name]]: type `practice` is not declared in the schema. Add it via evolution, or retype the page.
- Folder `wiki/experiments/` is not accounted for by the schema.
```

---

## Dataview Dashboard

Create or update `wiki/meta/dashboard.md` with these queries:

````markdown
---
type: meta
title: "Dashboard"
updated: YYYY-MM-DD
---
# Wiki Dashboard

## Recent Activity
```dataview
TABLE type, status, updated FROM "wiki" SORT updated DESC LIMIT 15
```

## Seed Pages (Need Development)
```dataview
LIST FROM "wiki" WHERE status = "seed" SORT updated ASC
```

## Entities Missing Sources
```dataview
LIST FROM "wiki/entities" WHERE !sources OR length(sources) = 0
```

## Open Questions
```dataview
LIST FROM "wiki/questions" WHERE answer_quality = "draft" SORT created DESC
```
````

---

## Canvas Map

Create or update `wiki/meta/overview.canvas` for a visual domain map:

```json
{
  "nodes": [
    {
      "id": "1",
      "type": "file",
      "file": "wiki/overview.md",
      "x": 0, "y": 0,
      "width": 300, "height": 140,
      "color": "1"
    }
  ],
  "edges": []
}
```

Add one node per domain page. Connect domains that have significant cross-references. Colors map to the CSS scheme: 1=blue, 2=purple, 3=yellow, 4=orange, 5=green, 6=red.

---

## Address Validation (DragonScale Mechanism 2, opt-in)

```bash
[ -x ./scripts/allocate-address.sh ] && [ -f ./.vault-meta/address-counter.txt ] && DRAGONSCALE_ADDR=1 || DRAGONSCALE_ADDR=0
```

When `DRAGONSCALE_ADDR=0`: skip this check entirely — missing addresses are not flagged, and stray `address:` fields pass through as user-managed metadata. When `1`: read `references/dragonscale-address-validation.md` (in this skill's directory) and run its checks; it defines the rollout baseline, per-page classification, error/informational posture, and the lint-report section format.

---

## Semantic Tiling (DragonScale Mechanism 3, opt-in)

```bash
[ -x ./scripts/tiling-check.py ] && command -v python3 >/dev/null 2>&1 && DRAGONSCALE_TILE=1 || DRAGONSCALE_TILE=0
```

When `DRAGONSCALE_TILE=0`: skip; report one line: "tiling skipped: scripts/tiling-check.py or python3 not available". When `1`: read `references/dragonscale-tiling.md` (in this skill's directory) and follow it — it defines the `--peek`/`--report` delegation, exit-code handling, scan scope, threshold bands, calibration, and the lint-report embed.

---

## Before Auto-Fixing

Always show the lint report first. Ask: "Should I fix these automatically, or do you want to review each one?"

Safe to auto-fix:
- Adding missing frontmatter fields with placeholder values
- Creating stub pages for missing entities
- Adding wikilinks for unlinked mentions

Needs review before fixing:
- Deleting orphan pages (they might be intentionally isolated)
- Resolving contradictions (requires human judgment)
- Merging duplicate pages
