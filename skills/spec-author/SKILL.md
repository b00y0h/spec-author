---
name: spec-author
description: Generates and maintains planning documents — PRDs (product requirement docs), ADRs (architecture decision records), and execution specs (implementation plans). Use when the user asks to write, draft, scaffold, or update a PRD, ADR, decision record, implementation spec, execution plan, or "spec doc"; or says things like "spec this out", "write a PRD for X", "record this decision", "turn this into an implementation plan". Asks clarifying questions before writing when key inputs are missing, and publishes a shareable HTML review page alongside the docs when the session can publish pages. Portable across repositories.
---

# Spec Author

Author three families of planning document in a consistent house style, plus an optional review page:

| Doc type | What it answers | Template |
|---|---|---|
| **PRD** — Product Requirement Doc | *What* are we building and *why*, with testable success criteria | `references/PRD.md` |
| **ADR** — Architecture Decision Record | *Which* technical choice did we make, and what did we trade away | `references/ADR.md` |
| **Execution Spec** — Implementation Plan | *How* and *in what order* do we build it, file by file | `references/EXECUTION-SPEC.md` |
| **Review page** — published HTML (when available) | The *case for the decision*, for people who won't read the ADR | `references/ARTIFACT.md` |

These are complementary, not interchangeable. A PRD says "we need lead photos"; an ADR says "we chose Vercel Blob over S3"; an execution spec says "Spec 1: add the Media collection field, touch these 4 files, in this order." A large initiative often produces one of each.

## Core principle: never invent the spec

These documents drive real engineering work. A plausible-but-wrong requirement or a fabricated file path costs more than a question. So:

1. **Read before you write.** Always ground the document in the actual repo and any companion docs (see *Step 1*).
2. **Ask when an input is missing or ambiguous.** Use the question banks in `references/clarifying-questions.md`. Batch questions — ask once, not drip-by-drip. Use the `AskUserQuestion` tool when the choices are discrete; ask in prose when they're open-ended.
3. **Mark, don't guess.** Where a fact is genuinely unknown and non-blocking, record it in an `OPEN QUESTIONS` section rather than inventing an answer. Where it *is* blocking, ask before writing.

## Workflow

### Step 1 — Orient (always do this first)

Before writing anything, gather context. Run these in parallel:

- **Identify the project name & domain.** Check `package.json` `name`, the top-level README, or the nearest `CLAUDE.md`. PRD/spec titles use the convention `# <ProjectName> — <Feature>`.
- **Find existing docs to match.** Look for a `docs/` folder, `*-PRD.md`, `*ADR*`, `decisions.md`, `IMPLEMENTATION-SPECS.md`, `.planning/`. If house-style docs exist, **read one of each relevant type and mirror its structure, depth, and tone** over the bundled templates — the templates are the fallback, the repo is the source of truth.
- **Find related code.** For an execution spec especially, locate the actual files that will be touched. A spec that names a file that doesn't exist (or misroutes a real one) is a bug. Verify paths with `Glob`/`Grep`/`Read`.
- **Detect doc destination.** Default output locations: PRDs → `docs/<FEATURE>-PRD.md`; ADRs → `docs/adr/NNNN-<slug>.md` (or wherever existing ADRs live; create `docs/adr/` if none); execution specs → `docs/<FEATURE>-SPECS.md`. Confirm the path with the user if it's non-obvious.

### Step 2 — Determine doc type & scope

If the user named the type ("write a PRD"), use it. If they described an outcome ("we need to figure out call tracking"), infer the type from intent:

- Framing a problem / feature with success criteria → **PRD**
- Locking in a single technical choice among alternatives → **ADR**
- Breaking approved work into ordered, file-level steps → **Execution Spec**

When unsure, ask. When the request clearly needs more than one (e.g. "spec out the Twilio migration"), offer to produce the set (PRD → ADR(s) → execution spec) and confirm.

### Step 3 — Clarify

Read `references/clarifying-questions.md` for the bank matching the doc type. Identify which answers you can't derive from the repo or the conversation, and ask those — batched. Do not ask questions the codebase already answers; do not skip questions whose absence would force you to fabricate. If the user says "just draft it, fill gaps with your best guess," proceed and mark every guess in `OPEN QUESTIONS` / `Locked Decisions` so they're reviewable.

### Step 4 — Write

Read the matching template in `references/` and follow it. Match the depth of the repo's existing docs — good planning docs are detailed and concrete (real field names, real file paths, real env var names), not vague. Key style rules (see templates for the full set):

- **Success criteria are testable.** "Every lead has a bound primaryKeyword visible in the admin" — not "good SEO support."
- **Include a *What This Is NOT* / scope-out list** in PRDs. Explicit non-goals prevent scope creep and are a signature of this house style.
- **Include *Locked Decisions* / *Open Questions*.** Decisions that are settled go in one list; unsettled-but-non-blocking go in the other.
- **Execution specs are ordered and file-level.** Each spec states problem → files to touch (table) → acceptance criteria → implementation steps, and ends with a *Suggested execution order* explaining dependencies between specs.
- **Cross-link companion docs** in a `SOURCES & RELATED DOCS` / `Related` section.

### Step 5 — Publish the review page (when the session can)

A spec set is easier to get decided when it comes with a published HTML page making the case for
the decision. The repo docs stay canonical; the page is their presentation.

**First, check whether this session can publish a page at all.** Look for a tool that publishes an
HTML page and returns a shareable URL (in the Claude desktop app and on claude.ai this is the
artifact publishing tool). If there is none (for example, Claude Code in a plain terminal),
**skip this step**: do not build the page, and say in one line at hand-off that no review page was
published because this session cannot publish one. Never fake it by writing an HTML file and
calling it published.

When the session can publish, **read `references/ARTIFACT.md` and follow it.** In short: load the
session's page-design guidance first if it has any (for example an `artifact-design` skill or the
publishing tool's own guide), plus diagramming guidance when the argument turns on a mechanism
worth drawing; build the page in a scratch directory; verify it in **both** themes; publish.

Two things that reference file exists to prevent, worth naming here because they are the ones
that bite:

- **Write pure ASCII with HTML entities.** Some publishing tools own `<head>`, so a charset meta
  cannot be added and non-ASCII can render as mojibake.
- **Check every claim against the docs before publishing.** A summary sharpens claims, and a
  sharpened claim is often false. The page must assert nothing broader than the ADR does.

**One page per ADR — created with it, updated forever after.** The page belongs to the ADR, not
to the session that happened to write it. So a later revision **updates the existing page**; it
never spawns a second one. Publishing as a new page instead of an update silently creates a
duplicate, which is the failure mode to design against:

1. **On first publish**, record the returned URL in the ADR header as a `**Review page:**` line,
   next to `**Related:**`. That makes the binding durable and discoverable by anyone — human or
   agent — who opens the doc later.
2. **On any later change**, recover that URL (from the doc first; else from the publishing tool's
   list of your pages; else ask the user) and publish it as an update to that page, in place.
3. Keep `<title>` and the tab icon stable across updates — people find the tab by its icon.

### Step 6 — Hand off

After writing, summarize in one or two lines what was produced and where. If a review page was published, give the user its URL, noting whether it is private until shared. Surface any `OPEN QUESTIONS` that need their input, and offer the natural next *document* (e.g. "want the execution spec for this PRD?"). Do not commit or push unless asked.

## Notes

- This skill writes documents; it does not implement code. If the user wants the work *done*, point out that the spec is the input to execution (and to whatever planning or build harness the repo uses).
- Keep secrets out of every document — reference env vars by name (`process.env.TWILIO_AUTH_TOKEN`), never embed values or realistic-looking keys; use obvious placeholders such as `YOUR_API_KEY_HERE`.
- **The repo docs are canonical; the review page is a view of them.** When they drift, fix both, and prefer putting durable runbooks in the repo (`CLAUDE.md`, the execution spec) rather than only on the page.
- If the repo runs a planning harness (e.g. a `.planning/` directory), these portable docs are upstream inputs to it — write them to `docs/`, not into the harness's managed tree, unless the user explicitly asks otherwise.
