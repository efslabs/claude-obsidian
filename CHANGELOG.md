# Changelog

All notable changes to claude-obsidian. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/). Versioning: [SemVer](https://semver.org/).

## [1.9.0] - 2026-07-08

Simplification pass following a re-read of Karpathy's gist and a survey of community LLM-wiki implementations: prescription stays on the operational contract (spine, schema conformance), volume comes down everywhere else.

### Changed

- **DragonScale procedures extracted to on-demand references**: the inline Address Assignment section of `wiki-ingest` and the Address Validation + Semantic Tiling sections of `wiki-lint` moved to `skills/wiki-ingest/references/dragonscale-addresses.md`, `skills/wiki-lint/references/dragonscale-address-validation.md`, and `skills/wiki-lint/references/dragonscale-tiling.md`. The SKILL files keep only the cheap feature-detection guards plus pointers, loaded further only when a guard passes. Cuts the always-loaded prompt surface by ~250 lines (wiki-lint 400 → 226, wiki-ingest 361 → 284) with no behavior change.
- **Schema contract stated once**: the per-skill "read schema.yml first" paragraphs in `wiki-ingest`, `save`, and `autoresearch` compressed to one-liners pointing at `skills/wiki/references/schema.md`, now marked as the canonical format definition; the `bin/setup-vault.sh` starter schema and the seed vault's `wiki/schema.yml` carry keep-in-sync comments naming it.
- **Scaffold is minimal by default**: no hub pages, per-folder `_index.md` sub-indexes, or dashboards at scaffold time — day-zero stubs are lint debt. Structure grows with content: a type's `_index.md` is created (and its `index:` line added to `wiki/schema.yml`) once its folder reaches ~10 pages; index sections split past ~50 entries. Preset "Key wiki pages to create" lists are demoted to "Pages that typically emerge", and starter schemas omit `index:` declarations so lint's declared-path check passes on fresh vaults.
- **Preset frontmatter trimmed to queryable fields**: each preset now shows the baseline five fields (`type`, `status`, `created`, `updated`, `tags`) plus only fields worth filtering on — Preset A drops nine speculative SEO fields, Preset B six, others similar — matching the from-scratch rule; further fields arrive via schema evolution when a real query needs them.

## [1.8.0] - 2026-07-08

### Added

- **Vault schema (`wiki/schema.yml`)**: every vault now carries a machine-readable map of page types → folders → sub-indexes → templates → frontmatter contracts, generated at scaffold time. New reference doc `skills/wiki/references/schema.md` defines the format, the consumption contract (skills read the schema before filing pages; absent schema falls back to the standard layout, so existing vaults keep working), the evolution procedure (new page types are proposed when content demands them, then recorded in the schema), and an ADOPT procedure that generates a schema for existing or hand-built vaults without moving any pages. `/wiki` SCAFFOLD writes the schema (new step 6) and the vault CLAUDE.md template points to it; `bin/setup-vault.sh` provisions a starter schema; the plugin's own seed vault now carries `wiki/schema.yml`. Skill-by-skill wiring (ingest, save, autoresearch, query, canvas, lint conformance) is covered by the entries below.

- **Schema conformance lint check**: `wiki-lint` (skill and agent) now validates the vault against `wiki/schema.yml` when it exists — type/folder mismatches, undeclared types, missing declared folders/indexes/templates, folders the schema does not account for, and per-type required frontmatter. Skipped entirely (not even informational) when no schema exists, matching the DragonScale opt-in posture. Lint observes only; it never moves pages or edits the schema.

- **Granularity / Atomization ingest guidance restored**: the "one page per independently retrievable unit" section of `skills/wiki-ingest/SKILL.md` (single-idea sources stay whole; compiled lists split into one page per item plus a hub; bundled sources split by topic; splits proposed for user approval) was collateral damage of the Mode G revert despite being mode-agnostic. Restored, with a note tying page granularity to the schema's types-as-retrieval-targets framing.

### Changed

- **Modes A-F are now structure presets**: `skills/wiki/references/modes.md` is reframed from "pick one of six" to six worked examples feeding a scaffold interview — borrow types, combine presets, or build from scratch via a new documented procedure (derive types from what the vault will be asked for; start minimal with 3-6 types; let schema evolution add more). `/wiki` SCAFFOLD now interviews first (purpose → draft structure → confirm types) instead of leading with mode selection, and the generated vault CLAUDE.md records "Structure: [presets or custom]" instead of a mode letter.
- **`save`, `autoresearch`, `wiki-query`, and `canvas` are schema-aware**: all remaining page-writing skills now read `wiki/schema.yml` and file into the folders it declares (save's type table, autoresearch's filing folders, and wiki-query's answer filing are now standard-layout fallbacks used only when no schema exists; canvas honors `meta_folders.canvases`). `wiki-fold` needs no change — it only touches the invariant spine files.
- **`wiki-ingest` is schema-aware**: `skills/wiki-ingest/SKILL.md` and the parallel batch agent `agents/wiki-ingest.md` now read `wiki/schema.yml` first and file every page per the schema's type → folder map, updating the sub-indexes the schema declares. Content fitting no declared type triggers schema evolution (interactive skill) or is reported as a type gap (batch agent) rather than being shoehorned into the nearest folder. Schema-less vaults fall back to the standard layout unchanged. The batch agent previously hardcoded `wiki/sources/`, `wiki/entities/`, and `wiki/concepts/` with no awareness of the vault's chosen structure.

### Fixed

- **Mode A-F meta-file paths**: `skills/wiki/references/modes.md` prescribed `_meta/index.md` and `_meta/log.md` (and `_meta/hot-cache.md` in Mode D), while every operational skill and agent (`wiki-ingest`, `wiki-query`, `wiki-lint`, `save`, `wiki-fold`, `autoresearch`, `canvas`) plus `bin/setup-vault.sh` reads `wiki/index.md`, `wiki/log.md`, and `wiki/hot.md`. Vaults scaffolded per the mode docs were silently invisible to the rest of the toolchain. All six modes now use the shared `wiki/` spine, documented as an invariant at the top of modes.md.

- **Scaffold/mode coherence in `skills/wiki/SKILL.md`**: the SCAFFOLD dry-run template hardcoded the standard content folders (`sources/`, `entities/`, `concepts/`, …) regardless of the mode selected in step 1, contradicting the instruction to scaffold per the chosen mode. The template now derives content folders, sub-indexes, and templates from the chosen mode, and the Architecture section documents the four spine files as the mode-invariant part of the layout.

### Removed

- **PostToolUse auto-commit hook**: `hooks/hooks.json` no longer auto-commits `wiki/`, `.raw/`, or `.vault-meta/` changes after Write/Edit tool calls. Staging and committing are now entirely the user's responsibility. `skills/wiki-fold/SKILL.md`, `skills/wiki-ingest/SKILL.md`, `docs/dragonscale-guide.md`, and the editor-integration rule files updated to drop references to the hook.
- **Community Footer instruction** in `skills/wiki/SKILL.md`: the plugin no longer instructs Claude to append a promotional footer (Skool community links) after major operations.
- **Codex CLI, OpenCode, Cursor, and Windsurf support**: removed `.cursor/` and `.windsurf/` rule directories. `bin/setup-multi-agent.sh` now wires up Gemini CLI only (Claude Code auto-discovers via `.claude-plugin/`). `AGENTS.md`, `README.md`, and `skills/wiki-ingest/SKILL.md` updated to drop references to these agents.

## [1.7.0] - [1.7.3] - 2026-05-24 to 2026-05-26

Retroactive summary; no entries were recorded at the time. Fork rebrand AgriciDaniel → efslabs (1.7.0). Mode G "Guidebook / Personal Practice Library" scaffold mode added (1.7.0), trimmed (1.7.1), and fully reverted (1.7.3, PR #2). Net effect beyond the rebrand: none.

## [1.6.0] - 2026-04-24

### Added (DragonScale Mechanism 4, opt-in)

- **Boundary-first autoresearch**: `scripts/boundary-score.py` computes `(out_degree - in_degree) * recency_weight` across the wikilink graph and emits top-K frontier pages. `/autoresearch` invoked without a topic now offers the top-5 frontier pages as research candidates when the vault has adopted DragonScale.
- `tests/test_boundary_score.py` — 35 unit tests covering frontmatter parsing, recency weight, wikilink extraction (with code-block guard), graph construction, scoring, CLI interface.
- `make test-boundary` target + integration into `make test`.

### Changed

- `skills/autoresearch/SKILL.md` — new Topic Selection section with three paths: explicit (A), boundary-first (B, opt-in), user-ask (C, default without DragonScale).
- `commands/autoresearch.md` — no-topic usage documented for both modes.
- `wiki/concepts/DragonScale Memory.md` — Mechanism 4 flipped from NOT IMPLEMENTED to shipped; exact scoring formula and "what is NOT included" callout added. Version bumped to v0.4.
- Version synced to 1.6.0 across plugin.json and marketplace.json.

## [1.5.1] - 2026-04-24 (Phase 3.6 hardening)

### Fixed

- `scripts/tiling-check.py`: `--report PATH` now resolved against VAULT_ROOT and rejected if it escapes (security: prevents hostile or accidental writes outside the vault).
- `.vault-meta/legacy-pages.txt`: rollout baseline corrected from 2026-04-24 to 2026-04-23 (matches earliest addressed page in the seed vault).
- `AGENTS.md`: wiki-fold listed in the skills table; stale claim that "all skills use only name/description" narrowed to newer skills (older skills still carry allowed-tools for Claude Code compatibility).
- `skills/wiki-ingest/SKILL.md`: resolves the internal contradiction between "immutable .raw/" and "maintain .raw/.manifest.json" — user-dropped source documents remain immutable; only the manifest is wiki-ingest-maintained.
- `docs/install-guide.md`: version 1.2.0 -> 1.5.0 with a DragonScale optional-install callout.

## [1.5.0] - 2026-04-24

### Added (DragonScale Memory extension, opt-in)

- **Mechanism 1 — Fold operator** (`skills/wiki-fold/`): extractive, structurally-idempotent rollups of `wiki/log.md` entries into per-batch meta-pages under `wiki/folds/`. Dry-run via stdout by default (does not trigger PostToolUse auto-commit hook); commit mode explicit.
- **Mechanism 2 — Deterministic page addresses** (opt-in): `scripts/allocate-address.sh` flock-guarded atomic allocator; new `address: c-NNNNNN` frontmatter convention; re-ingest idempotency via `.raw/.manifest.json address_map`. `wiki-ingest` and `wiki-lint` skills feature-detect DragonScale setup.
- **Mechanism 3 — Semantic tiling lint** (opt-in): `scripts/tiling-check.py` uses local `nomic-embed-text` via ollama to flag candidate duplicate pages by cosine similarity. Banded thresholds (error/review/pass) documented as conservative seeds with manual calibration procedure.
- `wiki/concepts/DragonScale Memory.md` — full design spec (v0.3) with four mechanisms, scope boundary, and primary-source citations.
- `bin/setup-dragonscale.sh` — idempotent installer that provisions `.vault-meta/` counter, thresholds, and legacy-pages manifest.
- `tests/` — shell + python test suite for the allocator and tiling-check. Run via `make test`.
- `Makefile` — developer targets (`test`, `setup-dragonscale`, `clean-test-state`).

### Changed

- `hooks/hooks.json` PostToolUse now stages `.vault-meta/` in addition to `wiki/` and `.raw/` so DragonScale runtime state is captured by the auto-commit hook.
- `skills/wiki-ingest/SKILL.md` and `skills/wiki-lint/SKILL.md` gained opt-in DragonScale sections behind feature-detection guards; original behavior unchanged for vaults that have not run `setup-dragonscale.sh`.
- `agents/wiki-ingest.md` explicitly forbids parallel sub-agents from calling the allocator (single-writer rule for address assignment).
- `agents/wiki-lint.md` extended to describe Address Validation and Semantic Tiling checks.
- Stale `allowed-tools` frontmatter removed from `wiki-ingest` and `wiki-lint` SKILL.md (kepano convention: only `name` and `description`).
- Version strings synced across `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`, and documentation.

### Security

- `scripts/tiling-check.py` locks `OLLAMA_URL` to localhost by default. Remote endpoints require `--allow-remote-ollama`. Symlinks and vault-root escapes are rejected before any read.

### Not in this release

- **Mechanism 4 — Boundary-first autoresearch**: documented in the spec as a future proposal; no code shipped. `skills/autoresearch/SKILL.md` unchanged.

## [1.4.3] - prior

Previous state. See git log for details.
