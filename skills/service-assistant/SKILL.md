---
name: service-assistant
description: Build and evaluate a citizen-facing orientation assistant on the services catalogue, for a portal or a messaging channel. Use when a service is ready to answer citizens.
---

# A citizen orientation assistant

1. **It answers from the catalogue only** (`service-catalogue`): which service, which documents,
   which fees, where to go. No answer without a catalogue record behind it.
2. **Define the channels** with the administration (its portal, a messaging number, a phone line)
   and who owns each. Prefer channels the administration controls; name the dependency when it
   uses a private platform.
3. **Write the evaluation before launch**: real questions citizens ask, with the expected answer and
   the catalogue record it must cite. Measure on every change of model or prompt.
4. **Separate test from production**: different identifiers, so production figures stay clean.
5. **Say what it does not do**: no personal case, no decision; it orients, then hands over to the
   right desk.

## What a citizen reads

The assistant and the portal speak for the State. A model writing for them brings habits that
cost a citizen's trust, so check every string and screen for these before launch. The kit's
general lists come first (`source/brand/voice.md` ▸ *In an interface*, `source/brand/design.md`
▸ *Interface tells*); what follows is what they look like in a public service.

- **Nothing about how it was built.** No "As an AI assistant", no "According to the documents I was
  given", no mention of the model, the prompt or the catalogue's file. The citizen asked about a
  procedure; the answer names the procedure and cites its official page.
- **The citizen's words, not the back office's.** A catalogue field (`fee_amount`, `channel: desk`)
  or a case status (`PENDING_REVIEW`) is never a label. Say what happens and when: "Your file is
  with the civil registry desk. Expect an answer within 15 working days."
- **No slogans.** No "Your digital companion for every step of your life" above the search box. A
  page is titled by what is on it: "Renew a passport", "Register a birth".
- **No reassurance it cannot back.** No "Online" dot that never changes, no "Verified" badge on a
  static page, no invented confidence score. A badge marks an exception the citizen must know: a
  desk closed until a date, a fee that changed, a service unavailable.
- **The administration's identity, not a template's.** Colours, type and icons come from the
  State's own design system when it has one, or from the administration's `source/brand/`. No
  indigo gradient, no glass, no emoji in an official answer or a button.

These points draw on ideas from birep's *LLM UI Smells* Gist
(<https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb>); no text is copied.
