# Lovable hand-off pack

This is everything Lovable needs to build Protégé. Lovable picks the implementation:
framework, file layout, server-function mechanism and libraries. This pack sets what must be
true ([ADR 0006](../architecture/adr/0006-lovable-decides-implementation.md)).

| File | What it's for | Who uses it |
|---|---|---|
| [knowledge.md](knowledge.md) | Paste into Lovable → Project settings → Knowledge. Lovable keeps it in context for every prompt | A, once |
| [build-prompts.md](build-prompts.md) | The prompts to send, in order, each with checks to tick before moving on | A sends, C checks |
| [llm-prompts.md](llm-prompts.md) | The AI prompt texts the app uses, plus evals P1–P4 | B owns and tunes |
| [demo-material.md](demo-material.md) | The demo script, plus a short brain-biology text for the paste path and the evals | B |
| [syllabi/](syllabi/) | The three built-in AQA A-level Biology topics (change 0001) | B writes, a teacher checks |
| [sample-lesson-notes-nerve-impulses.md](sample-lesson-notes-nerve-impulses.md) | Sample Year 12 lesson notes in a teacher's format, for the "use my own material" demo moment. Clearly labelled as sample | B |
| [change-0001-existing-build.md](change-0001-existing-build.md) | Messages to apply change 0001 to an app Lovable already built, when Lovable can't read this repo | A |
| [../../design/code.html](../../design/code.html) | The Stitch UI export: look and layout are the source of truth, sample text is not | A, from step 2 |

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
