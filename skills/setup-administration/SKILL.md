---
name: setup-administration
description: Set up an administration's agentic organization: its registry, its organigram and rights matrix, its first directorate, its rules. Use when someone says "set up our administration", or when the registry is still the empty template.
---

# Set up an administration

Run this with the people who will use it, not for them. One question at a time.

1. **Who owns it.** The administration's official name, its short name, its language, the GitHub
   organization it owns, and who may record a decision (the pack's `settings`). Write them to
   `source/content/administration.md`. If the GitHub organization is not the administration's own,
   stop: the repositories must belong to it.
2. **The registry.** Copy `templates/registry/` into the registry repository. Index the first
   documents the secretariat brings (`formats/registry.md`), one line each, before anything else.
3. **The organigram.** Fill the rights matrix (`formats/organigram.md`) with the chief of staff:
   the registry and one directorate first. Create the repositories and teams on GitHub after the
   file, never before.
4. **The rules.** Ask the chief of staff for three things the agents must always do and three they
   must never do. Write them in `source/brand/voice.md` and `governance/rules.md`.
5. **The first real task.** Pick one note or one meeting pack that someone needs this week, and do
   it together. The first useful output, not a demo.

Done when: the registry has its first indexed documents, the matrix has a named owner for each
repository, and one real document was produced from the registry.
