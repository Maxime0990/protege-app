# Module: store

**Responsibility:** the database schema, its row-level-security policies, and the typed
read/write functions that every other module uses to reach the data.

Owner: **Person C** (the schema and policies). Person A uses the client read functions.

## Interface

| Direction | Name | Shape | Notes |
|---|---|---|---|
| In | `getSyllabus(id)`, `saveSyllabus(s)` | | |
| In | `createStudent(input)`, `getStudent(id)`, `updateStudent(id, patch)` | | `patch` covers xp and sim clock |
| In | `getBeliefs(studentId)`, `upsertBeliefs(studentId, beliefs[])` | | |
| In | `createTeachingSession(studentId)`, `saveCoachReport(id, report)` | | |
| In | `addTurn(sessionId, turn)`, `getTurns(sessionId)` | | |
| In | `saveExam(exam)`, `getExams(studentId)` | | |

The same functions work from the browser and from server functions, always as the signed-in user.

## Data owned

Postgres on Lovable Cloud. Every table has `user_id uuid not null default auth.uid()`.

| Table | Key | Columns (main) |
|---|---|---|
| `profiles` | `id` = auth uid | `display_name`, `created_at`, `teacher_profile jsonb` (grow phase) |
| `syllabi` | `id` | `title`, `source_text`, `concepts jsonb` (`{id, label, keyFacts[], prereqs[], commonMisconceptions[]}`), `exam_questions jsonb` (`{id, conceptIds[], question, answer}`) |
| `students` | `id` | `syllabus_id`, `name`, `persona`, `memory_mode`, `session_type`, `mischief`, `xp`, `real_ms_per_sim_day`, `offset_days`, `created_at` |
| `beliefs` | `(student_id, concept_id)` | `student_text`, `quality`, `misconception_note`, `misconception_caught`, `stability` (`'Infinity'` for Elephant), `last_reinforced_sim`, `times_taught`, `learned_from_turn_id`, `links jsonb` (`{to, relation, correct}`) |
| `teaching_sessions` | `id` | `student_id`, `started_at`, `ended_at`, `coach_report jsonb` |
| `turns` | `id` | `session_id`, `seq`, `role` (`teacher`/`student`), `text`, `assessor_output jsonb`, `created_at` |
| `exams` | `id` | `student_id`, `score`, `answers jsonb`, `created_at` |

**Must stay stable:** concept ids inside a syllabus (beliefs and exam questions refer to them), and `turns.id` (trace-back refers to it).

## Rules

1. **Row-level security on every table:** select, insert, update and delete are allowed only where `user_id = auth.uid()`. This replaces the spec's Firestore rule. **A human reviews the policies before the demo** (human-only step).
2. No table is readable anonymously. The two seeded demo students belong to the demo account.
3. Nothing else issues SQL or table queries directly. This is the seam for leaving Lovable Cloud ([ADR 0002](../adr/0002-backend-lovable-cloud.md)).

## Depends on

- Lovable Cloud (Postgres and Auth).

## Stack

Lovable Cloud. Lovable writes the migrations, and person C reviews the policies.

## Testing

Manual: the row-level-security check with two Google accounts in [docs/testing.md](../../testing.md). Account B must see nothing of account A's.

## Done when

- Migrations are applied, the policies have been reviewed, and the two-account check passes.
