---
name: data-audit
description: Audit an administrative file (civil servants, beneficiaries, a register) for reliability: duplicates, inconsistencies, missing documents. Use when an authority asks how reliable a file is.
---

# Auditing an administrative file

1. **Scripted, replayable**: perimeter and extractions are scripts that run again on a new extraction
   without hand edits.
2. **Personal data never leaves its place** (`governance/data.md`). Tools output counts, never a
   named row. Named lists stay where the administration processes them.
3. **Rules before results**: each anomaly type is a written rule with its legal or administrative
   basis, agreed with the file's owner before counting.
4. **Results the reader can check**: per rule, per entity, with the extraction date; the headline
   figure honest (`note-to-authority`).
5. **Handover-ready from day one**: someone else runs it without you, documentation includes what
   was discarded and why.
