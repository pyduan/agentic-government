---
name: backward-planning
description: Build a backward plan from a fixed deadline: a service launch, an event, a legal date. Use when an authority sets a date and asks what must happen by when.
---

# A backward plan

1. Fix the deadline and what "done" means on that date, in one sentence an authority would sign.
2. List the deliverables, then for each the steps, owners, durations and dependencies, working
   backwards from the deadline.
3. Write them into the plans (`formats/plans.md`), with `due:` dates and `after:` dependencies.
4. Compute the critical path: the chain with no slack. Say plainly if the deadline is not reachable
   as planned, and what would make it reachable (scope, people, decisions).
5. Produce the view the administration asks for (a spreadsheet, a web table, a Gantt) from the plans,
   and regenerate it when the plans change.
