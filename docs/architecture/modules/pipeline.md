# Module: pipeline

**Responsibility:** the server-side steps of a session (ingest, assess, student reply, exam,
coach). Each one is a server function that wires `core`, `prompts`, `llm` and `store`
together and enforces the student/assessor separation.

Owner: **Person C**

## Interface

| Direction | Name | Shape | Notes |
|---|---|---|---|
| In | `POST ingest` | `{ title, text } → { syllabusId, syllabus, warnings[] }` | extraction → `validateSyllabus` → save |
| In | `POST assess` | `{ sessionId, message } → { turnId, updates[], corrects[], newLinks[], jargon[], xpDelta }` | Saves the teacher turn, the assessor output and the belief changes. The client redraws nodes from this response |
| In | `POST student-reply` | `{ sessionId } → text stream` | Builds the prompt from `studentContext` only. Saves the student turn when the stream ends |
| In | `POST exam` | `{ studentId } → { examId, score, answers[] }` | `answers[] = { qId, studentAnswer, correct, conceptIds, bucket, traceTurnId }` |
| In | `POST coach` | `{ sessionId } → { vagueMoments[], jargon[], missedMisconceptions[], summary, tips[] }` | Sees syllabus keyFacts (allowed). Drops items whose turn or concept ids don't exist. Stored on the teaching session with the turn count it covered, and regenerated only when there are new turns. Under 2 teacher turns: no AI call |

Creating a student and a teaching session is a plain insert from `ui` through `store`. No function is needed.

## Data owned

None of its own. It writes through `store`.

## Rules

1. **Separation:** only `ingest`, `assess`, the grader step of `exam` and `coach` load syllabus keyFacts or answer keys. `student-reply` and the phrasing step of `exam` receive only `StudentContext` or belief texts ([ADR 0004](../adr/0004-separated-pipeline-and-code-gated-exam.md)).
2. **Exam:** follow `core.examPlan` for each question. Canned answers make no LLM call. Phrased answers are graded by `graderPrompt`. `score` counts correct answers.
3. **Mischief:** call `core.rollMischief` and pass the result to the assessor. Never ask the model for randomness.
4. **Belief writes** in `assess`:
   - A new concept gets `stability = S₀(memoryMode)` and `learnedFromTurn = turnId`.
   - A re-explained concept gets `core.reinforce`.
   - A `corrects` result sets `misconception.caught = true`, sets quality to `accurate` and moves `learnedFromTurn` to the correcting turn.
5. **Identity:** every function runs as the calling user (their JWT), so row-level security applies. **The service-role key is never used.**
6. **Failure:** if the LLM output is invalid after one retry, change nothing, return an error, and let the UI show "the student didn't catch that, try again".
7. Latency target: `assess` responds within 3 s, and the first `student-reply` token arrives within 4 s (P3).

## Depends on

- `core`: rules, types, context and exam plan.
- `prompts`: templates and schemas.
- `llm`: model calls.
- `store`: reads and writes.

## Stack

Server functions, as Lovable generates them (TanStack server functions for new projects). The names below are the contract; Lovable picks the mechanism.

## Testing

- **Unit:** the payload passed to `studentPrompt` contains no keyFacts string. This is tested through `core.studentContext`.
- **Manual:** the walking-skeleton and MVP sections of [docs/testing.md](../../testing.md).

## Done when

- One teaching turn and a full exam run end to end on the deployed app, with trace-back pointing at the right turn.
