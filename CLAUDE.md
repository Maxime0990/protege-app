# Protégé

A web app where you teach an AI student, and its exam score is your grade. It's pitched to
teachers and TAs as "explanation rehearsal with proof" and works for any learner. It's built
in **Lovable** (Lovable Cloud + Lovable AI gateway) by a team of 3 for a 4-hour hackathon,
then grown.

## Read these first

- `docs/architecture/README.md`: brief, terms, diagrams, modules, build order, risks.
- `docs/architecture/DECISIONS.md`: dated log of every decision. Append to it.
- `docs/architecture/adr/`: decisions that are costly to reverse. Supersede them, never rewrite them.
- `docs/architecture/modules/<name>.md`: the rules per responsibility (core, prompts, llm, pipeline, store, ui). A module is a responsibility, not a folder. Lovable picks the layout (ADR 0006).
- `docs/lovable/`: the hand-off pack (knowledge file, build prompts, AI prompt texts, demo material).
- `docs/testing.md`: the manual checklist.
- `design/`: the Stitch prompt and exported UI. Tokens and layout are the source of truth; sample content is not.
- `docs/build-spec.md`: the original spec. The architecture docs override it where they differ.

## Code layout

Lovable generates and owns the code layout (TanStack Start for new projects). Fill this in
once the Lovable repo exists, at least these:
- where the student-mind rules file and its tests are
- where the `llm` module is
- where the server functions are
- where the migrations are

## Terms

See the glossary in `docs/architecture/README.md`. The ones most often confused:
- **Teacher** = the human user. **Student** = the AI.
- **Teaching session** is `teaching_sessions` in code, never bare `session` (that's the auth session).
- **Student reply** (`student-reply`) is the AI call. **student** is the record.
- **Quality** is stored. **Display quality** is shown: an uncaught misconception displays as accurate.

## Commands

To confirm once the Lovable repo exists:

```bash
# install deps
# run unit tests for the student-mind rules
# start dev server (most work happens in Lovable itself)
```

## How we work

1. Lovable writes the app. Prompt it one build step at a time (`docs/lovable/build-prompts.md`) and tick that step's checks before the next.
2. The non-negotiables in `docs/lovable/knowledge.md` are the contract. Check generated code against them, above all that the student-reply and exam-phrasing calls never receive keyFacts, source text or answers.
3. Put logic where it can be unit-tested (the student-mind rules file), and add tests with it.
4. After a change: run the tests, run it for real, then the user checks it. Commit only when the user says so.
5. Update the docs with the change:
   - the module doc
   - `knowledge.md` if a rule changed
   - a DECISIONS.md line
   - an ADR if it's costly to reverse
   - the testing checklist
6. Prompt changes: rerun evals P1–P4 (`docs/lovable/llm-prompts.md`) and log the results.
7. Bigger features: run `/architect-change` before building, and `/architect-explore` first if the idea is fuzzy or touches a new capability or platform limit. Use `/architect-competition` for competitor questions.
8. **Stuck detector:** if the same behaviour has been adjusted about three times and still isn't right, stop tweaking. Say which case it is:
   - **tuning:** make it a setting
   - **mismatch:** write the scenario as you understand it, and let the user correct it
   - **wrong approach:** name the gap, and run `/architect-explore`

## Safety

- Never use the Lovable Cloud service-role key in app code. Server functions act as the signed-in user.
- Never move an AI call or key into the browser.
- Don't weaken a row-level-security policy without the user's explicit OK.
- Ask before spending credits on bulk runs (eval loops, seeding many students).

## Gotchas

- Lovable AI calls cost credits from the same balance as building. When it runs out, the deployed app's AI stops (HTTP 402). Rate limits return 429.
- Concept ids and turn ids must stay stable, because beliefs and trace-back refer to them.
- New Lovable projects use TanStack Start, not React + Vite. Older guides may not apply.
