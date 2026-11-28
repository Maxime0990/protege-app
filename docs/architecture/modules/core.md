# Module: core

**Responsibility:** the pure rules of the student's mind. Forgetting, buckets, exam gating,
Mischief, XP, syllabus validation and the student's context are all plain TypeScript with no
platform imports.

Owner: **Person C**

## Interface

| Direction | Name | Shape | Notes |
|---|---|---|---|
| In | `strength(belief, simNow)` | `Belief, number → number` (0–1) | `e^(−Δt/S)`. Elephant (`S = Infinity`) → 1 |
| In | `bucket(belief?, simNow)` | `→ 'confident' \| 'fuzzy' \| 'forgotten' \| 'unknown-word' \| 'missing'` | Rule 2 |
| In | `simNow(student, realNowMs)` | `→ number` (sim-days) | Rule 3 |
| In | `reinforce(belief, simNow)` | `→ Belief` | Rule 4 |
| In | `rollMischief(student, rng)` | `→ { on: boolean, roll: number }` | Rule 5. `rng` is injected so tests are deterministic |
| In | `studentContext(student, beliefs, syllabusLabels, simNow)` | `→ StudentContext` | Rule 6. **The type has no source or keyFacts fields** |
| In | `examPlan(question, beliefs, simNow)` | `→ { kind: 'canned', text } \| { kind: 'phrase', beliefs, hedge }` and `traceTurnId` | Rule 7 |
| In | `xpFor(event)` | `→ number` | Rule 8 |
| In | `validateSyllabus(raw)` | `→ { syllabus, warnings[] }` | Rule 9 |
| In | `displayQuality(belief, reveal)` | `→ Quality \| 'fog'` | Rule 10 |
| In | `frontier(syllabus, beliefs)` | `→ conceptId[]` | Concepts not yet taught whose prereqs are all taught |

## Data owned

None stored. It defines the shared types `Concept`, `Syllabus`, `Belief`, `Quality`,
`StudentContext` and `Bucket`, which `store`, `pipeline` and `ui` import.

## Rules

1. **Strength:** `strength = exp(−(simNow − belief.lastReinforcedSim) / belief.stability)`. Strength is never stored, only computed when read.
2. **Buckets:**
   - no belief → `missing`
   - quality `unknown-word` → `unknown-word`
   - strength > 0.5 → `confident`
   - 0.2–0.5 → `fuzzy`
   - < 0.2 → `forgotten`

   The thresholds are tuning values, recorded in DECISIONS.md if changed.
3. **Sim clock:** `simNow = (realNowMs − student.createdAtMs) / student.realMsPerSimDay + student.offsetDays`. *Skip 3 days* adds 3 to `offsetDays`. Beliefs store `lastReinforcedSim` in sim-days, not timestamps.
4. **Reinforce:** `stability ×= 2`, `lastReinforcedSim = simNow`, `timesTaught += 1`.
5. **Mischief:** the roll is made in code, never by the LLM. It applies only when `student.mischief` is on and `roll < 0.25`.
6. **Student context:** confident and fuzzy beliefs carry `{label, studentText}`. Forgotten and unknown-word beliefs carry only labels and words. It also carries the frontier and the persona. **It never contains syllabus keyFacts, source text or exam answers.** A unit test checks this.
7. **Exam gating:** for each question, take the beliefs of its `conceptIds` and find the worst bucket.
   - `missing` → canned "I haven't learned that yet."
   - `unknown-word` → canned "I don't know what *X* means."
   - `forgotten` → canned "I learned that, but I forget."
   - `fuzzy` → `phrase` with `hedge: true`
   - `confident` → `phrase`

   `traceTurnId` is the `learnedFromTurn` of the worst-quality linked belief, or of the most recently taught one on a tie.
8. **XP:**
   - +10 for a new accurate concept
   - +25 for a misconception caught in teaching
   - +5 for re-teaching a fuzzy or forgotten concept
   - +10 × each exam point on the first exam; a retake earns +10 only per point above the best previous score
   - nothing for a misconception exposed only by the exam
9. **Syllabus validation:**
   - 8–15 concepts, otherwise warn
   - ids are slugged and unique
   - prereqs are filtered to known ids
   - cycles are broken by dropping the back edge
   - every concept has at least one exam question, otherwise warn
   - each concept may carry `commonMisconceptions[]` (used by Mischief)
10. **Display quality:** an uncaught `misconception` displays as `accurate` unless the reveal toggle is on. A concept with no belief displays as `fog`.
11. **Prior knowledge** ([change 0001](../changes/0001-built-in-a-level-syllabi-and-prior-knowledge.md)): on a library topic, `priorBeliefs(syllabus)` creates one belief per `priorKnowledge` entry with `source = 'prior'`, `learnedFromTurnId = null` and `stability = Infinity`. `studentContext` returns them as a separate `prior` list (labels and studentText only). "Uncovered %" counts only non-prior concepts. A trace to a prior belief returns `traceTurnId = null` with `traceSource = 'prior'`.

## Depends on

- Nothing. This is deliberate.

## Stack

Lovable decides ([ADR 0006](../adr/0006-lovable-decides-implementation.md)). Ask it to keep these rules in one plain TypeScript file with no framework imports, and to write unit tests for rules 1–10.

## Testing

Unit tests on the dev machine, all rules above. This is the fastest-feedback part of the system.

## Done when

- The test suite passes for rules 1–10, including "studentContext contains no keyFacts string" and "Elephant never decays".

## Open questions

- Contained sessions with in-session decay counted in turns (spec: S₀ = 6 turns) are left for the forgetting add-on.
