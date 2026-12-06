# ADR Template & Style Guide

An ADR records **one** architecturally significant decision: the choice, the forces behind it, and what was traded away. One decision per file. ADRs are immutable once accepted — you don't edit a past decision, you supersede it with a new one.

This template is a standard MADR-style record. Mirror any existing ADR format you find in the repo (MADR, Nygard, a decisions log) over this template. If the repo keeps decisions in some looser form, such as a decisions file or planning notes, this template is the way to promote one of them into a proper record.

## File naming

`docs/adr/NNNN-<kebab-slug>.md` — zero-padded sequential number, e.g. `0007-twilio-over-callrail.md`. Create `docs/adr/` if it doesn't exist. Number = highest existing + 1.

## Template

```markdown
# ADR-NNNN: <Short decision title, e.g. "Self-host call tracking on Twilio">

- **Status:** Proposed | Accepted | Superseded by [ADR-MMMM](MMMM-...) | Deprecated
- **Date:** YYYY-MM-DD
- **Deciders:** <names / roles>
- **Scope:** <subsystem or layer this governs, e.g. "lead capture", "platform stack">
- **Related:** <PRD or other ADRs this implements / depends on>

## Context

<The forces at play. What problem or requirement forces a decision? What
constraints bound it (cost, the existing stack, team size, time, vendor
limits)? State facts, not the answer. A reader should feel the tension that
makes this a real decision and not an obvious one.>

## Decision

<The choice, stated plainly and in active voice: "We will <do X> using <Y>."
Then the reasoning that makes it the right call given the Context above.>

## Alternatives Considered

<Each realistic option that was weighed and rejected — including "do nothing."
Rejecting alternatives explicitly is what gives an ADR its value six months
later when someone asks "why didn't we just use Z?">

- **<Alternative A>** — <why rejected.>
- **<Alternative B>** — <why rejected.>

## Consequences

**Positive**
- <What gets better / easier / cheaper / safer.>

**Negative / Trade-offs**
- <What gets harder / more expensive / riskier. Be honest — every real
  decision has a cost. An ADR with no negatives is hiding something.>

**Neutral / Follow-ups**
- <New work this creates, things to revisit, conditions that would reopen it.>
```

## Style rules

- **One decision per ADR.** If you're tempted to record two, write two files.
- **Status is a lifecycle, not a label.** New decisions start `Proposed`; flip to `Accepted` when ratified. To change a past decision, write a new ADR and set the old one's status to `Superseded by [ADR-NNNN]` — never rewrite history.
- **Context states forces, not the answer.** If the Context already implies the Decision, you've under-described the tension.
- **Alternatives are mandatory.** "We chose X" without "instead of Y because…" is a note, not a decision record.
- **Consequences must include negatives.** The trade-off is the most valuable part of the record.
- **Keep it short.** One screen is ideal. Depth goes in the PRD or execution spec; the ADR captures only the decision and its rationale.
- **No secrets** — name credentials/services, never values.
