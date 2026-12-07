---
name: intake
description: Bring what arrived (mail, messages, shared files, minutes) into the registry and the plans. Use when files arrive, after a meeting, or when someone says "update the registry".
---

# Intake: from what arrived to the registry

In an administration, documents arrive through many channels: official mail, email, messaging,
shared folders, paper. Intake is how all of it reaches one place.

1. **Collect.** Everything since the last intake, from every channel the administration named in
   `source/content/administration.md`. A channel nobody watches is a channel where decisions get lost.
2. **Index first.** One line per document in `sources.md` (`formats/registry.md`): key, date, author,
   title, the version that counts, location, read or not. Nothing is drawn from a document before its
   line exists. A forwarded message is a document too: its key, its sender, its date.
3. **Read whole.** If you cannot (a scan you cannot read, a format you cannot open), say so in its
   line and draw nothing from it.
4. **Route each fact to the file that owns it.** An event to `journal.md`, a decision or proposal to
   `decisions.md`, an action to the plan it belongs to (`formats/plans.md`), never to a separate list.
5. **Keep contradictions.** A fact that contradicts the registry overwrites nothing: both stay, and
   the question goes to the secretariat.
6. **Report in five lines:** what came in, what changed, what needs a decision, who now waits on whom,
   what you could not read.
