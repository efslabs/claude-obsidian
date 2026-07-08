# Wiki Structure Presets

Six worked examples of vault structures. They are presets, not a menu: borrow the types that fit, combine parts of several, or build from scratch (procedure at the end of this file). The scaffold interview in the wiki skill decides which types a new vault starts with; whatever is chosen is recorded in `wiki/schema.yml` and grows later via the schema evolution procedure. Start minimal and let content demand structure.

Every preset shares the same spine: `wiki/index.md` (master catalog), `wiki/log.md` (append-only operation log, newest entries first), and `wiki/hot.md` (recent-context cache, ~500 words). The ingest, query, lint, save, fold, and autoresearch skills all read these exact paths, so do not relocate them. Presets differ only in their content folders and frontmatter schemas.

---

## Preset A: Website / Sitemap

Use when: "build a sitemap wiki for my website", "map content gaps", "SEO audit wiki"

```
vault/
├── .raw/              # crawl exports, analytics, scraped pages, GSC data
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── pages/         # one note per URL: status, meta, content summary
│   ├── structure/     # site architecture, nav hierarchy, internal link map
│   ├── audits/        # content gaps, redirect needs, thin content flags
│   ├── keywords/      # keyword clusters, target page assignments
│   └── entities/      # brand, authors, topic hubs
└── CLAUDE.md
```

Frontmatter for `wiki/pages/` notes:
```yaml
---
type: page
url: "https://example.com/page-slug"
status: live          # live | redirect | 404 | stub | no-index
title: ""
h1: ""
meta_description: ""
word_count: 0
has_schema: false
indexed: true
canonical: ""
internal_links_in: 0
internal_links_out: 0
last_crawled: YYYY-MM-DD
tags: [page]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Key wiki pages to create: `[[Site Overview]]`, `[[Navigation Structure]]`, `[[Content Gaps]]`, `[[Redirect Map]]`, `[[Keyword Clusters]]`

---

## Preset B: GitHub / Repository

Use when: "map my codebase", "architecture wiki for my repo", "understand this project"

```
vault/
├── .raw/              # README, git log exports, code dumps, issue exports
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── modules/       # one note per major module / package / service
│   ├── components/    # reusable UI or functional components
│   ├── decisions/     # Architecture Decision Records (ADRs)
│   ├── dependencies/  # external deps, versions, risk assessment
│   └── flows/         # data flows, request paths, auth flows
└── CLAUDE.md
```

Frontmatter for `wiki/modules/` notes:
```yaml
---
type: module           # module | component | decision | dependency | flow
path: "src/auth/"
status: active         # active | deprecated | experimental | planned
language: typescript
purpose: ""
maintainer: ""
last_updated: YYYY-MM-DD
linked_issues: []
depends_on: []
used_by: []
tags: [module]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Key wiki pages to create: `[[Architecture Overview]]`, `[[Data Flow]]`, `[[Tech Stack]]`, `[[Dependency Graph]]`, `[[Key Decisions]]`

---

## Preset C: Business / Project

Use when: "project wiki", "competitive intelligence", "team knowledge base", "meeting notes"

```
vault/
├── .raw/              # meeting transcripts, Slack exports, docs, emails
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── stakeholders/  # people, companies, decision-makers
│   ├── decisions/     # key decisions with rationale and date
│   ├── deliverables/  # milestones, outputs, status tracking
│   ├── intel/         # competitor analysis, market research
│   └── comms/         # synthesized meeting notes, key threads
└── CLAUDE.md
```

Frontmatter for `wiki/decisions/` notes:
```yaml
---
type: decision         # stakeholder | decision | deliverable | intel | meeting | competitor
status: active         # active | pending | done | blocked | superseded
priority: 3            # 1 (highest) to 5 (lowest)
date: YYYY-MM-DD
owner: ""
due_date: ""
context: ""
tags: [decision]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Key wiki pages to create: `[[Project Overview]]`, `[[Stakeholder Map]]`, `[[Decision Log]]`, `[[Competitor Landscape]]`

---

## Preset D: Personal / Second Brain

Use when: "personal second brain", "track my goals", "journal synthesis", "life wiki"

```
vault/
├── .raw/              # journal entries, articles, podcast notes, voice transcripts
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── goals/         # personal and professional goals with progress tracking
│   ├── learning/      # concepts being mastered, skill development
│   ├── people/        # relationships, shared context, follow-ups
│   ├── areas/         # life areas: health, finances, career, creative
│   └── resources/     # books, courses, tools worth referencing
└── CLAUDE.md
```

Frontmatter for `wiki/goals/` notes:
```yaml
---
type: goal             # goal | concept | person | area | resource | reflection
status: active         # active | paused | completed | abandoned
area: career           # health | career | finance | creative | relationships | growth
priority: 1
target_date: YYYY-MM-DD
progress: 0            # 0-100 percent
tags: [goal]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Hot cache note: `wiki/hot.md` is a ~500-word file Claude updates at the end of each session. It captures current focus areas, recent wins, and open threads. This prevents Claude from having to crawl the whole wiki to answer "where were we?". (All vaults have this file; it earns its keep most in this preset.)

Key wiki pages to create: `[[North Star]]`, `[[Weekly Review Template]]`, `[[Annual Goals]]`

---

## Preset E: Research

Use when: "research wiki on [topic]", "track papers I'm reading", "build a thesis"

```
vault/
├── .raw/              # PDFs, web clips, data files, raw notes
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── papers/        # paper summaries with key claims and methodology
│   ├── concepts/      # extracted concepts, models, frameworks
│   ├── entities/      # people, organizations, methods, datasets
│   ├── thesis/        # evolving synthesis: the "state of the field" pages
│   └── gaps/          # open questions, contradictions, research needed
└── CLAUDE.md
```

Frontmatter for `wiki/papers/` notes:
```yaml
---
type: paper            # paper | concept | entity | thesis | gap
status: summarized     # raw | summarized | synthesized | superseded
year: 2024
authors: []
venue: ""
key_claim: ""
methodology: ""
contradicts: []
supports: []
tags: [paper]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Key wiki pages to create: `[[Research Overview]]`, `[[Key Claims Map]]`, `[[Open Questions]]`, `[[Methodology Comparison]]`

---

## Preset F: Book / Course

Use when: "companion wiki for a book", "course notes wiki", "as I read [title]"

```
vault/
├── .raw/              # chapter notes, highlights, exercises
├── wiki/
│   ├── index.md       # master catalog of all pages
│   ├── log.md         # append-only operation log, newest first
│   ├── hot.md         # recent-context cache (~500 words)
│   ├── characters/    # characters, personas, agents, experts (adapt to content)
│   ├── themes/        # major themes with supporting evidence
│   ├── concepts/      # domain-specific terms and frameworks
│   ├── timeline/      # plot structure, curriculum sequence, chapter map
│   └── synthesis/     # your own takeaways, questions, applications
└── CLAUDE.md
```

Frontmatter for `wiki/concepts/` notes:
```yaml
---
type: concept          # concept | character | theme | chapter | synthesis
status: developing     # stub | developing | mature
source_chapters: []
first_appearance: ""
tags: [concept]
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

Key wiki pages to create: `[[Book Overview]]`, `[[Theme Map]]`, `[[Character / Expert Index]]`, `[[My Takeaways]]`

---

## Combining Presets

You can combine presets. Examples:

- "GitHub repo + research on the AI approach used" -> Preset B folders + Preset E papers/ folder
- "My SaaS business + second brain" -> Preset C intel/ + Preset D goals/
- "YouTube channel" -> Preset F (content as "book") + Preset E (research on topics covered)

When combining, keep folder names distinct. Don't merge `decisions/` from Preset B and Preset C into one folder.

---

## Building From Scratch

No preset fits some domains. That is expected — deriving types from the content beats forcing a preset. Procedure:

1. Ask what the vault will be asked for. Retrieval targets become types: a personal practice library retrieves frameworks, practices, and applications, so those are its types — not generic "concepts".
2. Name folders after the types: `wiki/frameworks/`, `wiki/practices/`, `wiki/applications/`.
3. Start minimal: 3-6 content types. The schema evolution procedure (see `schema.md`) adds a type once 3+ pages don't fit the existing ones.
4. Give each type the baseline frontmatter (`type`, `status`, `created`, `updated`, `tags`) plus only the fields the user will actually filter or query on. Fifteen speculative fields on day zero help nobody.
5. Record it all in `wiki/schema.yml` and derive `_templates/` from it.

Keep a `source` type ("where did this come from") in almost every vault — ingest and autoresearch file source summaries, and provenance is what makes claims checkable later.
