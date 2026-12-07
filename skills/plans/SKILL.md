---
name: plans
description: Keep the administration's plans (programmes, projects, working groups) and compute views from them: late actions, who waits on whom, what is due this week. Use for any question about where a project stands or who must do what.
---

# Plans and project steering

Read `formats/plans.md` first. An action lives in exactly one plan, with its owner, its due date and
what it depends on. Views are computed, never kept by hand.

- **Add or change an action** in its plan, citing the source of the change.
- **Answer "where are we?"** by computing: done, in progress, late, blocked, and on whom each blocked
  action waits. Name the person, not the team.
- **Dependencies across plans** are declared on the action that waits (`after: <plan>#<id>`), so a
  slip in one plan shows up in every plan that depends on it.
- **Never keep a second list.** A dashboard, a slide, a table in a note: all are generated from the
  plans. A separate list becomes a copy that drifts, and nobody knows which one is true.
