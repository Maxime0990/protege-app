# Protégé: project knowledge for Lovable

Paste everything below the line into Lovable → Project settings → Knowledge. The full
reasoning lives in the repo under `docs/architecture/`. The AI prompt texts are in
`docs/lovable/llm-prompts.md`.

---

## What we're building

Protégé is a web app where you teach an AI student, and its exam score is your grade. A
teacher (a TA, a school teacher, or a student learning by teaching) picks a built-in
syllabus topic (MVP: three AQA A-level Biology topics) or pastes their own material. They
teach an AI student in a chat. On built-in topics the student is Jo, 17, a Year 12 who did
GCSE Biology and arrives with GCSE-level prior knowledge, including a typical misconception. Beside the chat, a live "web of ideas"
graph shows what the student believes. The student then sits an exam answering **only from
what it was taught**, and every wrong answer links back to the chat turn that caused it. A
coach report ends the session.

Pitch: "explanation rehearsal with proof". It's built for a laptop browser demo, and mobile
isn't needed.

## Words (use these exactly)

- **Teacher:** the signed-in human user.
- **Student:** the AI being taught, never a real person.
- **Teaching session:** one sitting of teaching. In code it's `teaching_sessions` / `TeachingSession`, never bare `session`, which means the auth session.
- **Syllabus:** the concepts of a topic, each with `keyFacts`, `prereqs`, `commonMisconceptions` and exam questions. It comes from a built-in **library topic** (`library_id`) or is extracted from pasted material.
- **Prior concept / prior knowledge:** a concept marked `prior: true` (GCSE level) and the belief the student starts with about it (`source = 'prior'`). It is written in the student's voice and may be a misconception.
- **Belief:** what the student thinks about one concept, in its own words (`studentText`), plus a `quality`: `accurate`, `partial`, `vague`, `misconception` or `unknown-word`.
- **Assessor:** the server-side AI call that sees the syllabus and writes beliefs.
- **Library topic:** a built-in syllabus shipped as static JSON (`docs/lovable/syllabi/*.json`).
- **Student reply:** the server-side AI call that speaks as the student, from beliefs only.
- **Grader:** the AI call that marks exam answers.
- **Trace-back:** the link from a wrong exam answer to the turn that caused it.

## Non-negotiable rules

These must hold however you implement them.

1. **The student never sees the source.** The student-reply call and the exam phrasing call receive only belief texts, concept labels and the persona. They never receive `sourceText`, `keyFacts`, exam answers or `commonMisconceptions`. Only extraction, the assessor, the grader and the coach report see those.
2. **All AI calls run server-side** through the Lovable AI gateway, from one shared server module (call it `llm`). No AI call or key ever runs in the browser.
3. **The exam is decided by code first.** For each question, look at the beliefs for its concepts:
   - no belief → answer "I haven't learned that yet." (no AI call)
   - an `unknown-word` belief → "I don't know what X means." (no AI call)
   - forgotten → "I learned that, but I forget." (no AI call)
   - otherwise the AI only rephrases the stored `studentText` (hedged if fuzzy), and then the grader marks it.
4. **Randomness is rolled in code** (Mischief), never asked of the AI.
5. **Validate every structured AI output** against a schema. On invalid output, retry once. Then change nothing and show "the student didn't catch that, try again".
6. **Row-level security on every table:** select, insert, update and delete are allowed only where `user_id = auth.uid()`. Server functions act as the signed-in user. **Never use the service-role key.**
7. **The student mind is plain code.** Keep the rules below in one framework-free TypeScript file with unit tests.
8. **Build one step at a time.** Don't add screens, navigation or features that weren't asked for. Ask before changing the data model.

## Student mind rules (plain code, unit-tested)

- `strength = exp(-(simNow - lastReinforcedSim) / stability)`. Elephant memory means `stability = Infinity`, so strength is always 1. Strength is computed when read, never stored.
- `simNow = (nowMs - student.createdAtMs) / student.realMsPerSimDay + student.offsetDays`. "Skip 3 days" adds 3 to `offsetDays`.
- Memory modes set the starting stability S₀: Goldfish 0.5, Normal 2, Elephant Infinity.
- **Buckets:**
  - no belief → `missing`
  - quality `unknown-word` → `unknown-word`
  - strength > 0.5 → `confident`
  - 0.2–0.5 → `fuzzy`
  - < 0.2 → `forgotten`
- **Reinforce** (the teacher re-explains correctly): `stability *= 2`, `lastReinforcedSim = simNow`, `timesTaught += 1`.
- **New belief:** `stability = S₀`, `learnedFromTurnId = this turn`.
- **Correction:** set `misconceptionCaught = true` and `quality = accurate`, and move `learnedFromTurnId` to the correcting turn. This works the same for prior misconceptions (+25 XP).
- **Prior knowledge:** when a student is created on a library topic, insert one belief per `priorKnowledge` entry with `source = 'prior'`, `learnedFromTurnId = null` and `stability = Infinity` (it doesn't fade in the MVP). All other beliefs have `source = 'taught'`. Pasted material has no prior knowledge.
- **Uncovered %** counts only non-prior concepts that have a belief. Prior concepts are drawn already lit, with a small "GCSE" badge.
- **Display:** an uncaught `misconception` *displays* as accurate (green) unless the "Reveal hidden misconceptions" toggle is on. A concept with no belief displays as fog.
- **Exam trace-back:** `traceTurnId` = the `learnedFromTurnId` of the worst-quality linked belief. If that belief is prior (`learnedFromTurnId = null`), the row says "From prior knowledge, never corrected" instead of a turn link.
- **XP:**
  - +10 for a new accurate concept
  - +25 for a misconception caught while teaching
  - +5 for re-teaching a fuzzy or forgotten concept
  - +10 for each correct exam answer on the first exam; a retake earns +10 only per point above the best previous score
  - 0 for errors exposed only by the exam
- **Mischief** (toggle): when on and a code roll < 0.25, the assessor turns one accurate update into a classic misconception from `commonMisconceptions`.
- **Frontier:** untaught concepts whose prereqs are all taught.

## Data model (Lovable Cloud / Postgres)

Every table has `user_id uuid not null default auth.uid()` and the row-level security above.

| Table | Contents |
|---|---|
| `profiles` | `id` = auth uid, `display_name` |
| `syllabi` | `title`, `source_text` (null for library topics), `library_id`, `board`, `spec_ref` (nullable), `concepts` jsonb (`{id, label, prior?, keyFacts[], prereqs[], commonMisconceptions[]}`), `exam_questions` jsonb (`{id, conceptIds[], question, answer}`) |
| `students` | `syllabus_id`, `name`, `persona` (`jo` for library topics; `pip`, `sam` for pasted material), `memory_mode`, `mischief` bool, `xp`, `real_ms_per_sim_day`, `offset_days`, `created_at` |
| `beliefs` | primary key (`student_id`, `concept_id`), `source` (`prior` or `taught`), `student_text`, `quality`, `misconception_note`, `misconception_caught`, `stability`, `last_reinforced_sim`, `times_taught`, `learned_from_turn_id`, `links` jsonb (`{to, relation, correct}`) |
| `teaching_sessions` | `student_id`, `started_at`, `ended_at`, `coach_report` jsonb |
| `turns` | `session_id`, `seq`, `role` (`teacher` or `student`), `text`, `assessor_output` jsonb, `created_at` |
| `exams` | `student_id`, `score`, `answers` jsonb (`{qId, studentAnswer, correct, conceptIds, bucket, traceTurnId}`), `created_at` |

Concept ids and turn ids must stay stable, because beliefs and trace-back point at them.

**Library topics are static data, not a table.** Ship the JSON files from
`docs/lovable/syllabi/` with the app. Picking one copies it into a new `syllabi` row owned by
the user, and creating the student inserts its prior beliefs. The files' `priorKnowledge`
belongs to the student's beliefs only. Their `keyFacts`, `commonMisconceptions` and answers
follow rule 1 like any syllabus.

## Server functions (contract; choose the mechanism)

- **`ingest`** `{title, text}` (pasted material only; library topics skip it) → extraction → validate (8–15 concepts, unique ids, prereqs only known ids, no cycles) → save → `{syllabusId, syllabus, warnings}`.
- **`assess`** `{sessionId, message}` → saves the teacher turn → assessor → writes beliefs → `{turnId, updates, corrects, newLinks, jargon, xpDelta}`. The UI redraws the graph from this response **before** asking for the student reply.
- **`student-reply`** `{sessionId}` → builds the prompt from beliefs only → **streams** the reply → saves the student turn when the stream ends.
- **`exam`** `{studentId}` → code-gated answers, then the grader → saves → `{examId, score, answers}`.
- **`coach`** `{sessionId}` → `{vagueMoments, jargon, missedMisconceptions, summary, tips}` → saved on the teaching session.

Creating a student or a teaching session is a plain insert from the client.

## Screens

1. **Sign-in:** Google only.
2. **Setup** (one page):
   - **pick a topic:** three cards for the AQA A-level Biology library topics (board and spec reference shown), plus a smaller "Use my own material" link to paste text
   - fogged graph preview, with prior (GCSE) nodes already lit
   - student: Jo (17, Year 12) for library topics; Pip (6) or Sam (12) for pasted material (add-on 5e adds Alex and Dr Sceptic for both flows; prior knowledge belongs to the topic, not the persona)
   - memory mode
   - Mischief toggle
3. **Teaching room:** chat on the left, the web of ideas on the right (a force-directed graph).
   - Header: "syllabus uncovered" ring, brain health bar, XP.
   - Buttons: *Take the exam*, *End session*.
   - Add-on: time slider and *Skip 3 days*.
4. **Exam results:** score, per-question answers with status chips, and clicking a wrong answer highlights its node and scrolls the chat to `traceTurnId`.
5. **Coach report:** three lists that link to turns.

**Knowledge colours (fixed):**
- green `#2E9E6B` accurate
- amber `#E0A030` partial or vague
- purple `#7A5AF8` unknown word
- grey dashed outline for fog (not taught)
- red `#D64545` only for wrong exam answers

Node opacity = strength. Faint edges are syllabus prereqs, and solid edges are links the student made. The rest of the look comes from the Stitch export in `design/` if present. Otherwise use clean defaults: light theme, indigo `#3B3B98` accent, calm and professional, not childish.

## Out of scope (don't build)

Several students at once, classroom-management or behaviour personas, multi-day campaigns, teacher dashboards over real students, LMS integration, voice, badges, mobile layout.
