---
name: case-copilot
description: Build a copilot for the officers who instruct a procedure (a permit, a licence, a benefit). Use when an administration wants help on case processing, after its data-protection framework is set.
---

# A copilot for case officers

**Prerequisite, not a step: the personal-data framework.** Which data, which legal basis, where it is
processed, who sees it, how long it is kept. Without it written and approved, stop
(`governance/data.md`). Case files are restricted data.

1. Map the procedure with the officers: steps, checks, documents, the decisions they take.
2. The copilot **prepares, the officer decides**: it checks completeness, flags inconsistencies,
   drafts the decision letter. It never takes the decision.
3. Every flag cites the rule it applies (the regulation, the procedure manual), in the officers'
   words: no database field as a label, no invented confidence score, no badge on what is normal
   (`service-assistant` ▸ *What a citizen reads* lists the same habits for citizens).
4. Evaluate on fictional cases first, then on a sample the officers review, before any use.
5. Log what the officers overrule: it is how the rules improve.
