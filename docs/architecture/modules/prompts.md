# Module: prompts

**Responsibility:** every prompt template and the output schema it must return, plus the
evaluation cases that prove the prompts behave.

Owner: **Person B**

## Interface

| Direction | Name | Shape | Notes |
|---|---|---|---|
| In | `extractionPrompt(text)` | `→ { system, user, schema }` | Spec Prompt 0, plus `commonMisconceptions[]` per concept |
| In | `assessorPrompt({ age, concepts, beliefs, message, mischief })` | `→ { system, user, schema }` | Spec Prompt 1, changed (rule 2) |
| In | `studentPrompt(StudentContext, history)` | `→ { system, user }` | Spec Prompt 2. **Accepts only `StudentContext`** |
| In | `examPhrasePrompt(persona, beliefs, question, hedge)` | `→ { system, user }` | Rephrase stored belief text only |
| In | `graderPrompt(question, answerKey, studentAnswer)` | `→ { system, user, schema }` | Returns `{ correct, reason }` |
| In | `coachPrompt(turns, assessorOutputs, beliefs)` | `→ { system, user, schema }` | Returns `{ vagueMoments[], jargon[], missedMisconceptions[] }` |
| In | `personas` | `Jo` (library topics), `Pip, Sam` (pasted material); `Alex, Dr Sceptic` (add-on) | Voice, jargon rule, concepts per turn |

## Data owned

The template text, the schemas (validated with a schema library) and `evals/`: the golden
cases for probes P1, P2 and P4, which are kept as a regression set.

## Rules

1. Only `extractionPrompt`, `assessorPrompt`, `graderPrompt` and `coachPrompt` may receive syllabus facts or answer keys.
2. **Assessor, vague handling:** label `vague` and keep `studentText` hedged. Turn it into a `misconception` *only when a natural wrong reading exists* for that age, and explain it in `misconceptionNote` ([0001](../explorations/0001-protege-teach-an-ai-student.md)).
3. **Assessor, corrections:** return `corrects: [conceptId]` only when the teacher states the right idea. "No, that's wrong" alone is not a correction (P4).
4. Assessor examples: 2–3 short worked examples in the prompt (accurate, vague, wrong).
5. Student reply: 3 sentences or fewer. A teach-back line first, then one question. Question priority: unknown word > forgotten concept > frontier.
6. Exam phrasing uses only the given belief texts. If they don't answer the question, it says so rather than filling the gap.
7. All structured outputs have a schema. `pipeline` validates them and never trusts raw JSON.

## Depends on

- `core`: for the `StudentContext` and `Belief` types.

## Stack

Lovable decides. The prompt *texts* are owned by person B in [docs/lovable/llm-prompts.md](../../lovable/llm-prompts.md).

## Testing

- **Prompt evals**: the cases live in [docs/lovable/llm-prompts.md](../../lovable/llm-prompts.md) and run from the app's hidden `/lab` page (they cost credits):
  - **P1 leak:** 0 leaks in 8 cases.
  - **P2 calibration:** at least 7/8 labels as a human would give them.
  - **P4 sycophancy:** only real fixes return `corrects`.
- Rerun after every prompt change, and log the results in DECISIONS.md.

## Done when

- P1, P2 and P4 pass on the chosen model, using the demo's brain-biology paragraph.

## Open questions

- Whether to send the assessor all concepts' keyFacts (fine at 8–15 concepts) or only the ones a cheap code pre-filter says the message touches. Start with all of them, and narrow only if P2 fails.
