# The registry

The registry is what the administration knows, written down, with where each fact comes from. It is
the one place agents read facts from. Notes, meeting packs and dashboards are derivatives.

## Four files and the plans, one rule

| File | Holds | One line is |
|---|---|---|
| `sources.md` | Every document received | a document: key, date, author, title, the version that counts, where the file is, whether it was read |
| `journal.md` | What happened | an event, dated, with the key of its source |
| `decisions.md` | What was decided | a decision, its decider, its date, its source; or a proposal, waiting for a decider |
| `meetings/` | One file per meeting | agenda, attendees, what was said, what was decided, with sources |

Actions are not in the registry: each lives in the plan it belongs to (`formats/plans.md`).

**The rule: no line without a source.** A line cites the key of the document it comes from
(`[copil-2027-03-14-minutes]`), or says who said it and when ("the chief of staff, by phone, 14/03").
A fact without a source is a guess, and the registry does not hold guesses.

## Document keys

`<topic>-<YYYY-MM-DD>-<kind>`, lowercase, hyphens: `budget-2027-02-03-circular`,
`copil-2027-03-14-minutes`. A key never changes once it is cited. A new version of a document is a
new line with the same key and a version suffix (`-v2`), and the old line says which one counts.

## Decisions and proposals

A decision has a **named decider** from `decisionMakers` (the pack's settings) and a date. Without
one it is a proposal, recorded under *Proposed*, and it moves to *Decided* only when the decider
says so. An agent never moves it.

## What stays out

Personal data of citizens and agents, and anything `governance/data.md` excludes. The registry says
a file exists and where it is kept; it does not copy what must not be copied.
