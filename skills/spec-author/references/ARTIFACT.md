# The review page

When the session can publish pages, a spec set ships with a **published HTML page** that makes
the case for the decision to people who will not read a 200-line ADR. The repo docs stay
canonical; the page is their *presentation*.

Its job is to get a decision made. A reviewer should be able to skim it in three minutes and
know what is being proposed, what it costs, and where to push back.

This file applies only when the session has a tool that publishes an HTML page and returns a
shareable URL (in the Claude desktop app and on claude.ai, the artifact publishing tool). Without
one, skip the page entirely; `SKILL.md` Step 5 says how to hand off.

---

## Before writing the file

1. **Load the session's page-design guidance** if it has any: an `artifact-design` skill, or the
   publishing tool's own guide. It calibrates treatment and carries the theming contract.
2. **Load diagramming guidance** (for example an `artifact-diagramming` skill) when the argument
   turns on a mechanism — a topology, a flow, a before/after. Most spec sets qualify; a pure
   policy decision may not.
3. Write the file to a scratch directory (not the repo), then publish it with the session's
   page-publishing tool.

Treatment is **utilitarian, not editorial**: this is a technical proposal, so real typographic
hierarchy and a considered palette, but no oversized hero and no flourish for its own sake.

## Structure that works

Mirror the doc set; do not transcribe it. Roughly:

| Section | Carries |
|---|---|
| **Masthead** | Status chip, ADR/PRD number, a one-sentence thesis, meta row linking the MR/PR |
| **The problem** | Stated as a mechanism, with a diagram of how it fails today |
| **The proposal** | The before/after diagram — this is usually the centerpiece |
| **Why it's cheap** (or what it costs) | What already exists vs what must be built |
| **Push back here** | The 1–3 things reviewers should test hardest. High value; do not skip |
| **The working agreement** | How people actually do the job day to day — see below |
| **Execution** | The waves/specs, one line each |
| **Open questions** | The non-blocking ones, numbered |

### The working-agreement section is the one people ask for

A spec explains the design; it rarely explains *what changes for me on Tuesday*. Include:

- **What changes vs what doesn't** — two columns. Lead with the reassurance.
- **The everyday loop**, numbered, with the new habit called out.
- **Real commands in copyable blocks**, including a mocked-up example of any interactive
  output so people know what they will see.
- **A worked example** — a realistic week or scenario as a small table. This is often the
  single most persuasive element on the page, because it shows the design paying off.

## Diagrams

Draw the **difference**, not an inventory. Two figures — "today" and "proposed" — beat one
diagram of the whole system. Label the arrows (`writes`, `no rebuild`, `merge back`). One
figure, one claim, each in a `<figure>` with a `<figcaption>` and an `aria-label`.

---

## Gotchas — all of these have actually shipped broken

**Pure ASCII, always.** Some publishing tools own `<head>`, so you cannot set a charset meta.
Non-ASCII characters can then be read as latin-1 and render as mojibake (`â€"` for an em dash).
Pure ASCII is safe whichever tool you have.
Write `&mdash;` `&ndash;` `&middot;` `&rarr;` `&ldquo;` `&rdquo;` instead. Verify with:

```bash
python3 -c "import sys;s=open(sys.argv[1],encoding='utf-8').read();print(sum(1 for c in s if ord(c)>127))" page.html
```

**No `--` inside HTML comments.** HTML5 forbids it. Browsers tolerate it; a sanitizer may not.
Use `=` for decorative separator runs.

**Kill ligatures in code.** Set `font-variant-ligatures: none` on `code` **and** `pre`. Coding
fonts ligate `--` into an em dash, so `--ff-only` displays as `—ff-only` — wrong for a command
someone retypes off the screen.

**Never `display: grid` on an `<li>` containing inline content.** Every child *node* becomes a
grid item, so text and inline `<code>` stack one per line. Use `position: relative` on the `li`
with an absolutely-positioned `::before` counter.

**Theme the diagram colors.** CSS beats SVG presentation attributes, so keep the hex values in
the markup as fallbacks and add classes (`.f-accent`, `.s-accent`) that resolve to the theme
tokens. A light-theme hex on a dark ground often fails contrast at 10–12px label sizes.

## Verify before publishing

Check **both themes**. To preview:

- `file://` URLs render as static snapshots that cannot be screenshotted — serve over
  localhost instead (`python3 -m http.server`), from a gitignored directory, and stop the
  server and delete the copy afterwards.
- Screenshots taken after scrolling often come back blank. Rather than fighting it, use JS to
  hoist the element you want to inspect to the top of the page, or delete preceding siblings.
- Query geometry (`getBoundingClientRect`, `scrollWidth` vs `clientWidth`) to confirm no
  horizontal overflow — a blank screenshot is usually a capture artifact, not a layout bug.

## Accuracy: the page compresses, and compression invites overstatement

The most likely error is not a broken style — it is a sentence that is *stronger than the ADR*.
Summarising sharpens claims, and a sharpened claim is often false.

Before publishing, re-read every assertion on the page against the docs and check it holds **at
the same scope**. If the ADR says "a *hotfix* carries only itself," the page must not say "your
merge can no longer drag other people's work to production" — that is a different claim, and an
untrue one. When the page and the docs disagree, the docs are right and both get fixed.

## One page per ADR: create once, update forever

The page belongs to the **ADR**, not to the conversation that wrote it. A later revision updates
that page. It never creates a second one — a spec set with two pages at two URLs is worse than
having none, because reviewers cannot tell which is current.

The mechanic that makes this fail: publishing from a conversation that did not originally
publish the page, as a **new** page rather than an update to the existing one, silently creates a
duplicate. So:

**On first publish**, record the URL in the ADR header, next to `**Related:**`:

```markdown
**Review page:** <the URL the publishing tool returned>
```

That is the durable binding. It travels with the doc, survives the session, and is the first
thing any future reader — human or agent — will find.

**On any later change to that ADR**, recover the URL in this order:

1. The `**Review page:**` line in the ADR.
2. The publishing tool's list of your pages, matching on the title.
3. Ask the user for the link.

Then publish it as an update to that page (pass the tool its URL or id), so it updates in place.
Within the *same* session, republishing the same file is usually enough.

**Update the page whenever the docs change**, not only on large revisions. A page that disagrees
with its ADR is actively misleading — it looks authoritative and is stale.

## Publishing

- `<title>` is a short, specific noun phrase — a name, not a caption or a summary. Keep it and
  the tab icon **stable across updates**; people find the tab by its icon, and a changed title
  reads as a different document.
- If the tool takes a one-sentence description, pass one; it usually becomes the gallery card's
  subtitle.
- If the tool can label a revision, name each update (e.g. `adds-working-agreement`).
- Published pages are often **private by default**. Say who can open the link when handing it
  over, especially if it is referenced from an MR/PR where reviewers would otherwise hit a 404.
- Add the page URL to the MR/PR description when one exists, flagged as private if it is.
