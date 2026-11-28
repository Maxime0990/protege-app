# Change 0001: Built-in A-level syllabi, with GCSE prior knowledge for the student

Date: 2026-11-28
Status: Approved (2026-11-28, by the user's answers; the Lovable prompt was requested)
Size: Large (the data model changes, and it reverses the "blank on syllabus" decision from exploration 0001)
Decided by: user, with the modelling choices delegated to Claude
Related: [exploration 0001](../explorations/0001-protege-teach-an-ai-student.md), [ADR 0004](../adr/0004-separated-pipeline-and-code-gated-exam.md), [ADR 0007](../adr/0007-prior-knowledge-as-beliefs.md)

## Frame

**Goal:**
- The MVP focuses on real, specific syllabi instead of "paste anything". The demo ships three AQA A-level Biology topics:
  - Nerve impulses & synaptic transmission
  - Enzymes
  - Cell membranes & transport
- The student arrives with **default knowledge** at the right level: an A-level student who has done GCSE Biology, including typical GCSE misconceptions you have to catch.
- Pasting your own material stays as a secondary option.

**Must not break:**
- The student still never sees syllabus facts (ADR 0004). Prior knowledge goes in as *beliefs*, never as keyFacts.
- The exam stays code-gated, and trace-back stays honest.
- Row-level security on every table.

**Constraints:** the 4-hour build. Syllabus content must be written in our own words, because the AQA specification is copyrighted; we use only its topic headings and references. Content must be checked by someone who knows A-level Biology.

## Impact

| Area | Impact |
|---|---|
| Modules | **core:** new rules for prior beliefs (creation, display, trace-back, the "uncovered" count). **prompts:** persona Jo, a prior-knowledge list in the student-reply prompt, an assessor rule for prior misconceptions. **pipeline:** `ingest` is skipped for built-in topics. **ui:** the Setup topic picker, the prior-knowledge node style, exam rows saying "from prior knowledge". **store:** new columns |
| Data / stored state | `beliefs.source` (`prior` / `taught`). Concepts gain `prior: true`. `syllabi.library_id`, `board` and `spec_ref` (nullable). `students.persona` gains `jo`. Built-in topics are **static JSON in the app**, copied into the user's own `syllabi` row when picked, so there's no shared table and no change to the access rules |
| UI / design | Setup leads with three topic cards, with "Use my own material" as a smaller link. The graph shows prior nodes as already lit, with a small "GCSE" badge. A prior misconception displays green until caught, like any misconception |
| Terms | **Prior knowledge:** beliefs the student starts with (`source = 'prior'`). **Library topic:** a built-in syllabus (`library_id`) |
| Permissions / platform | None new. Content copyright is handled by writing in our own words |
| Tests | Unit: prior beliefs are created with `learnedFromTurnId = null` and are excluded from the "uncovered" %; the student context still has no keyFacts. Manual: new checklist section |
| Rollout / rollback | One Lovable prompt. Rollback = hide the topic picker. Old pasted syllabi keep working |
| Defaults on upgrade | Existing students get `source = 'taught'` on all beliefs |

## Options

1. **Prior knowledge as ordinary beliefs marked `prior`** (recommended): reuses the whole belief machinery (teach-back, exam gating, corrections, trace-back), and the student sees only belief text, so ADR 0004 holds / content has to be written per topic.
2. **Prior knowledge as a free-text "background" in the student prompt**: quick / the AI would fill gaps from it, it can't be traced, and it breaks the separation.
3. **Do less: built-in topics only, student still blank**: simplest / loses the realistic "Year 12 who half-remembers GCSE" twist, and the chance to catch GCSE misconceptions.

## Decision

Option 1, with built-in topics as static JSON copied per user and Jo (17, Year 12) as the default A-level persona. Pasted material keeps Pip and Sam, and starts with no prior knowledge in the MVP.

## Plan

1. Add the three topic files from `docs/lovable/syllabi/` as static data, and add the Setup topic picker (done when: picking a topic creates a user `syllabi` row with its concepts and questions).
2. Add the `beliefs.source` and `syllabi.library_id`/`board`/`spec_ref` columns, and insert prior beliefs when a student is created (done when: Jo starts with 3–4 lit nodes, one of them a hidden misconception).
3. Add the Jo persona and the prior-knowledge changes to the assessor and student-reply prompts (done when: Jo's teach-back can say "at GCSE we learned…").
4. Exam: a question that touches a prior misconception traces to "prior knowledge, never corrected" (done when: the row shows that label instead of a turn link).
5. Update the docs: module docs, knowledge.md, the build prompts, the testing checklist, DECISIONS.md.

## Test plan

- **Unit:**
  - prior beliefs have `source = 'prior'`, `learnedFromTurnId = null` and Elephant stability in the MVP
  - the "uncovered" % counts only non-prior concepts
  - `studentContext` still contains no keyFacts string
  - a correction of a prior misconception sets `misconceptionCaught = true` and gives +25 XP
- **Manual:** see "Change 0001" in [docs/testing.md](../../testing.md).

## Open questions

- Should prior knowledge fade with Goldfish/Normal memory? For the MVP, no: it stays stable. Revisit with the forgetting add-on.
- Should pasted material also get generated prior knowledge? Not in the MVP.
- Content review: a biology teacher must check all three topic files before the demo.
