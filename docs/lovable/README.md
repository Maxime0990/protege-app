# Lovable hand-off pack

This is everything Lovable needs to build Protégé. Lovable picks the implementation:
framework, file layout, server-function mechanism and libraries. This pack sets what must be
true ([ADR 0006](../architecture/adr/0006-lovable-decides-implementation.md)).

| File | What it's for | Who uses it |
|---|---|---|
| [knowledge.md](knowledge.md) | Paste into Lovable → Project settings → Knowledge. Lovable keeps it in context for every prompt | A, once |
| [build-prompts.md](build-prompts.md) | The prompts to send, in order, each with checks to tick before moving on | A sends, C checks |
| [llm-prompts.md](llm-prompts.md) | The AI prompt texts the app uses, plus evals P1–P4 | B owns and tunes |
| [demo-material.md](demo-material.md) | The brain-biology text for the demo and the evals | B |
| [../../design/stitch-prompt.md](../../design/stitch-prompt.md) | Prompts to generate the UI in Google Stitch. Exports go in `design/` | A, before step 2 |

## How to start

1. Create the Lovable project, then **connect GitHub sync** and push this repo's `docs/` and `design/` to it, so Lovable can read them.
2. Paste the knowledge file into Project Knowledge. If Lovable says it's too long, keep "Non-negotiable rules", "Words" and "Data model", and point it at `docs/lovable/knowledge.md` for the rest.
3. Send step 0a from `build-prompts.md`.

## Who does what

- **A** drives Lovable.
- **B** owns the prompt texts and the evals.
- **C** reviews the access rules and runs each step's checks.

## Rules for using it

- Send one step at a time, and check it before sending the next.
- If you change a rule, change it in `knowledge.md` **and** in the architecture docs, and add a DECISIONS.md line.
- If Lovable breaks a non-negotiable twice, write that piece by hand in the synced repo instead.
