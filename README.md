# Spec Author

A Claude Code skill that writes the planning documents engineering work runs on, grounded in your
actual repo:

| Document | What it answers |
|---|---|
| **PRD** (product requirement doc) | *What* are we building and *why*, with success criteria you can test |
| **ADR** (architecture decision record) | *Which* technical choice we made, what else we considered, and what we gave up |
| **Execution spec** (implementation plan) | *How* and *in what order* to build it, file by file |
| **Review page** (optional) | The case for the decision, as a published HTML page for people who won't read the ADR |

What makes it different from asking for "a PRD":

- **It reads before it writes.** It finds your project's name, your existing docs and the files a
  change will touch, and mirrors any house style your repo already has. The bundled templates are
  only the fallback.
- **It asks before it guesses.** Missing inputs that would force it to invent something are asked
  for once, in one batch. Unknowns that don't block the doc go in an `OPEN QUESTIONS` section
  instead of being made up.
- **Every file path is checked.** An execution spec that names a file that doesn't exist is
  treated as a bug.
- **No secrets.** Credentials appear by environment variable name, with obvious placeholders.

## Install

```text
/plugin marketplace add b00y0h/spec-author
/plugin install spec-author@spec-author
```

Start a new session afterwards so the skill loads.

## Use

Just ask. The skill starts on its own when you say things like:

```text
write a PRD for lead photo uploads
record the decision to move call tracking to Twilio
spec this out
turn the photo uploads PRD into an implementation plan
```

You can also name it directly: `/spec-author write an ADR for ...`.

By default the docs go to `docs/<FEATURE>-PRD.md`, `docs/adr/NNNN-<slug>.md` and
`docs/<FEATURE>-SPECS.md`, or wherever your repo already keeps them. It writes the files and
stops: it does not commit, push or start building.

## The review page

When the session can publish an HTML page (the Claude desktop app and claude.ai can), the skill
also publishes a short page that makes the case for the decision: the problem, the proposal as a
before/after diagram, what it costs, and where reviewers should push back. It records the page's
link in the ADR, so a later revision updates the same page instead of creating a second one.

In Claude Code in a plain terminal there is no publishing tool, so the skill writes the documents
and says it skipped the page.

## License

MIT
