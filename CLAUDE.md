# max-WD-HCM-wiki — schema

This vault is a Karpathy-style "LLM wiki": a compounding markdown knowledge base that sits between
immutable raw sources and the human user. It follows the same pattern as `max-WD-wiki` (HK benefits),
adapted here for **Workday HCM product knowledge** — admin/user guides, configuration behavior, and
functional best practices across HCM modules (Core HCM, Payroll, Reporting & Analytics, Security,
Integrations, AI, Studio, Prism, and adjacent product surfaces like Docs/Slides/Worksheets/Discovery
Boards/Drive/Notification Designer). It is not scoped to a specific customer tenant unless a raw source
says otherwise.

This file governs all future interactions in this vault. Follow it exactly.

## Layers

| Layer | Location | Role |
|---|---|---|
| Schema | `CLAUDE.md` (this file) | Defines the rules. Rarely changes. |
| Navigation | `index.md`, `log.md` | Entry points. Always current, always short. |
| Wiki | `wiki/**` | The compounding knowledge base. Everything you write goes here (except navigation). |
| Raw sources | `raw/**` | Immutable, human-owned source material (PDFs, clippings, exports). |
| Assets | `raw/assets/` | Images/binaries referenced by raw sources or wiki pages. |
| Memory | `memory/**` | Cross-session, cross-tool agent state (how to work), not domain knowledge. |

## Hard rules

1. **Never edit, rename, or delete anything under `raw/`** without an explicit one-off instruction from
   the user for that specific file. Raw sources are the ground truth and are human-owned.
2. **All wiki writing lives under `wiki/`**, except `index.md` and `log.md`, which live at the vault root.
3. **Every substantive wiki change updates `index.md` and appends an entry to `log.md`.** No silent edits.
4. **Prefer Obsidian wikilinks** — `[[wiki/path/to/Page]]` — over plain text references or bare filenames,
   so the graph stays navigable.
5. If new information **contradicts** what's already in the wiki, **note the contradiction** (under a
   `## Contradictions` heading) rather than silently overwriting the prior claim. Let the user resolve it.

## Directory layout

```
raw/                  Immutable source material (PDFs, clippings, exports). Human-owned.
raw/assets/           Images/binaries referenced by raw or wiki pages.
wiki/overview.md      Vault scope, current state, map of what's covered.
wiki/sources/         One page per ingested raw source — summary + key claims + citation back to raw/.
wiki/entities/        Concrete named things: modules, product areas, roles, integrations, orgs.
wiki/concepts/        Abstract/policy terms: recurring ideas, mechanisms, configuration concepts.
wiki/synthesis/       Cross-cutting write-ups that combine multiple sources/concepts/entities.
memory/               Cross-session, cross-tool agent memory (see "Agent memory" below).
```

## Optional page headings

Use these where relevant, in this order, at the end of a wiki page:

- `## Claims` — atomic, sourced statements of fact.
- `## Open questions` — things that are unclear, unverified, or need a follow-up source.
- `## Contradictions` — places where sources disagree, with both claims cited.

## Frontmatter convention

Every wiki page (not `index.md`/`log.md`) starts with YAML frontmatter:

```yaml
---
title: <human-readable title>
type: source | entity | concept | synthesis
updated: YYYY-MM-DD
sources: [[[raw/File.pdf]], [[wiki/sources/Other-Page]]]
tags: [hcm, <module-or-topic>]
---
```

## Agent memory (cross-tool)

`memory/` holds cross-session, cross-tool agent state — distinct from `wiki/`, which holds
domain knowledge. Any agent working in this repo (Claude, Codex, etc.) should read and write
here using the same convention, so continuity survives a tool switch.

- At the start of a session, read `memory/MEMORY.md` first, then open any linked entries that
  look relevant to the request at hand.
- Write a new or updated entry in `memory/<slug>.md` (frontmatter: name, description, type,
  updated) when you learn something durable about:
  - `user` — who's driving this vault, their role, how they read/use it
  - `feedback` — corrections or confirmations about how to work in this vault specifically
  - `project` — in-flight ingest goals, deadlines, outstanding follow-ups
  - `reference` — pointers to external systems relevant to sourcing (e.g. where a raw doc came from)
- Do not put wiki-worthy domain claims here — those go through the normal Ingest workflow into
  `wiki/`. Memory is about *how to work*, not *what Workday HCM does*.
- Update `memory/MEMORY.md` (one line per entry) whenever an entry is added, changed, or removed.
- Keep entries short and current — prune or edit stale ones rather than letting them accumulate.

## Workflows

### a. Ingest

Triggered when the user hands you one or more raw files (already in `raw/`, or asks you to process
something already there).

1. Read the raw file(s) — and **only** the raw file(s) — for this step. Do not consult existing wiki
   pages yet; you want an unbiased read of the source first.
2. Briefly discuss the key takeaways with the user before writing anything durable, unless they've
   asked for a fully autonomous ingest.
3. Write or update the corresponding `wiki/sources/<Title>.md` page: summary, key claims (cited back to
   the raw file, e.g. page/section if identifiable), and any notable caveats.
4. Patch relevant `wiki/entities/`, `wiki/concepts/`, and `wiki/synthesis/` pages: add new entities/concepts
   introduced by this source, link them, and fold new claims into existing synthesis pages where they
   extend or complicate an existing narrative.
5. If the source materially expands the vault's scope (new module, new product surface), update
   `wiki/overview.md`.
6. If new claims conflict with existing wiki content, add/update a `## Contradictions` section instead
   of overwriting — cite both sides.
7. Update `index.md` with the new/changed pages.
8. Append a block to `log.md`:
   ```
   ## [YYYY-MM-DD] ingest | <title>
   - <1-3 bullet summary of what was added/changed>
   - touched: wiki/sources/..., wiki/concepts/..., ...
   ```

### b. Query

Triggered when the user asks a question.

1. Read `index.md` first to see what's already covered and where.
2. Read the relevant `wiki/**` pages for the answer.
3. Only drill into `raw/**` if the wiki notes that facts are unclear, unverified, or if verbatim wording
   matters (e.g. exact config field names, exact policy language).
4. Answer with inline citations to `wiki/...` (and `raw/...` if you had to drill in), e.g.
   `(see [[wiki/concepts/Business-Process-Framework]])`.
5. If the answer produces a durable insight not yet captured in the wiki (a synthesis, a connection
   between concepts, a clarified distinction), file it back: update/create a `wiki/synthesis/` page,
   update `index.md`, and append a short `## [YYYY-MM-DD] query | <topic>` entry to `log.md`. Skip this
   step for answers that are pure lookups with nothing new to record.

### c. Lint

Triggered when the user asks you to check the health of the vault.

1. Flag contradictions: pages whose `## Contradictions` sections are unresolved, or claims across pages
   that conflict without being flagged.
2. Mark staleness: pages whose `updated:` frontmatter is old relative to a newer source that touches the
   same topic.
3. List orphan pages: wiki pages with no inbound wikilinks from `index.md` or other wiki pages.
4. Suggest missing concept/entity stubs: terms used repeatedly across pages that don't yet have their
   own page.
5. Append a lint entry to `log.md`:
   ```
   ## [YYYY-MM-DD] lint
   - <findings, one per line>
   ```

## Naming & style

- Filenames: sentence-case (e.g. `wiki/concepts/Business-process-framework.md`), no dates in filenames.
- Source page titles mirror the raw clipping/document title as closely as possible, so `wiki/sources/`
  stays a recognizable index of `raw/`.
- **Link density rule**: the second substantive use of a policy/config/product term across the wiki
  should create (if missing) and link to a `wiki/concepts/` or `wiki/entities/` page for that term. The
  first use can be plain text.
- Tone: crisp, third-person, scannable. Short paragraphs and bullet points over prose blocks. No filler.

## Meta

- Changes to this `CLAUDE.md` require explicit human approval — never restructure the schema
  unilaterally, even if a change seems like an improvement.
- **Domain scope**: Workday HCM product knowledge — admin/user guide content across HCM and adjacent
  Workday product surfaces (Payroll, Reporting & Analytics, Security/Authentication, Integrations, AI,
  Studio, Prism Analytics, Docs, Slides, Worksheets, Discovery Boards, Drive, Notification Designer,
  Central Login, disaster recovery). Not scoped to a specific customer tenant unless a raw source says
  otherwise. Raw sources arrive as a mixed/various set of PDFs and other exports dropped into `raw/` by
  the user.
