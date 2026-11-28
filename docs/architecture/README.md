# Protégé: architecture

Status: Draft (A4 awaiting approval)
Last checkpoint: A3 approved 2026-11-28; A4 (Lovable hand-off) awaiting approval
Source spec: [../build-spec.md](../build-spec.md) · Explorations: [0001 the idea](explorations/0001-protege-teach-an-ai-student.md) · [0002 competitors](explorations/0002-competition-learn-by-teaching-tools.md)

## Brief

**Positioning:** *explanation rehearsal with proof.* Teacher sims train how you handle a class,
and Feynman apps grade you with a judge who already knows the answer. Protégé shows what a
student of a chosen age actually walks away believing, and an exam proves it
([0002](explorations/0002-competition-learn-by-teaching-tools.md)). The pitch leads with
teachers: teaching assistants reviewing their material and experienced teachers revising
theirs. The product works just as well for any student who learns by teaching.

**Core loop:**
1. Someone who has to explain a topic (a TA, a teacher, or a student learning by teaching) pastes in their material.
2. They teach an AI student of a chosen age in a chat. Beside the chat, the student's web of ideas fills in, and it goes wrong exactly where their explanation was vague or wrong.
3. The student sits an exam using only what it believes. The teacher gets a score in which each wrong answer links back to the turn that caused it, plus a coach report on their explanations.

**MVP (the contained session, which must work end to end in the demo):**
1. **Pick a topic:** three built-in AQA A-level Biology topics (nerve impulses, enzymes, membranes and transport), or paste your own material, which is extracted into 8–15 concepts. Shown as a fogged web ([change 0001](changes/0001-built-in-a-level-syllabi-and-prior-knowledge.md)).
2. **Set up:** library topics use Jo (17, Year 12), who starts with GCSE prior knowledge stored as beliefs, including a typical misconception. Pasted material uses Pip (6) or Sam (12), starting blank. Memory is Elephant, so nothing is forgotten in the MVP.
3. **Teach:** each turn runs two separate calls.
   - The **assessor** sees the source and writes beliefs. A vague explanation becomes a misconception only when there's a natural wrong reading.
   - The **student** sees only its beliefs. It gives a teach-back line and asks one question.
   - Corrections flip a misconception to accurate.
4. **Web of ideas:** live graph with fog, colour for quality and edges for prerequisites.
5. **Exam (code-gated):** code decides whether the student knows, has forgotten or never learned each concept. The LLM only phrases the answer from the stored belief text, and a grader marks it. The result is a score, and clicking a wrong answer jumps to its turn.
6. **Coach report (simple):** one end-of-session call listing vague moments, unexplained jargon and misconceptions you missed. Nothing carries over to the next session yet.

**Add-ons after the MVP, in order** (each can be dropped without breaking the demo):
1. Forgetting: strength computed on read, Goldfish/Normal modes, the time slider and *Skip 3 days*, fading nodes, re-asking.
2. Mischief.
3. XP and *Bug caught* animations.
4. Two pre-seeded demo students and a recorded backup video. This is demo prep, so do it whatever else is cut.
5. PDF upload.
6. Alex and Dr Sceptic personas.

The exam is never cut; it is the pitch.

**Non-goals (for now):**
- Classroom management: several students at once, behaviour or emotional personas. Competitors are ahead here ([0002](explorations/0002-competition-learn-by-teaching-tools.md)).
- Dynamic multi-day campaigns, and a teacher profile that shapes later sessions. This is the first thing for the "grow" phase.
- Voice, badges and student level-up.
- Teacher dashboards over real students, LMS integration, class rosters.
- Mobile layout. The demo runs on a laptop browser.
- Validated persona realism. The personas are plausible, not research-grade, and we say so.

**Constraints:**
- **Time and team:** a 4-hour hackathon build, team of 2–3, then grow afterwards. Avoid choices that only work as a throwaway.
- **Budget: Lovable credits.** Lovable credits pay for building, Cloud hosting *and* the AI calls the deployed app makes, all from one balance. The included monthly AI grant is small (4 credits), and when credits run out the deployed app's AI features stop working ([Lovable credits and usage](https://docs.lovable.dev/introduction/credits-and-usage)). Each teaching turn makes two calls, so we budget credits for rehearsal and demo runs.
- **Stack implication, decided in stages 2 and 4:** Lovable builds React + Vite + Tailwind, with its own Lovable Cloud backend (database, auth including managed Google sign-in, Edge Functions, Realtime) and the Lovable AI gateway (Gemini models, Gemini 3 Flash by default) ([Lovable AI](https://docs.lovable.dev/features/ai), [managed Google auth](https://lovable.dev/faq/authentication/google-oauth/lovable-managed-google-auth)). Firebase has no native Lovable integration, so the spec's Firebase/Firestore choice is reopened rather than assumed.
- **The app is built in Lovable** (confirmed at A1).
- **Privacy:** users paste their own study or teaching material. The MVP stores no data about real school students.
- **Demo:** the 90-second script in the spec, on a laptop and projector, with a recorded backup in case the network or credits fail.

**Riskiest assumption:** *the assessor judges explanations fairly.* It has to tell accurate, partial, vague and wrong explanations apart against the source facts, and accept a correction only when it really fixes the misconception. If it misjudges, the student's mistakes feel invented, the exam trace-back points at the wrong turns, and the pitch ("every wrong answer traces back to your teaching") collapses.
→ **Validated by:**
1. Probes P2 (calibration) and P4 (sycophancy), run before or during the build ([0001](explorations/0001-protege-teach-an-ai-student.md), [0002](explorations/0002-competition-learn-by-teaching-tools.md)), on the model the app will use.
2. The walking skeleton, using the demo's own brain-biology paragraph.

**Second-tier risks:** the student leaks real-world knowledge in teaching turns (P1; the exam is protected by code gating), two calls per turn feel slow (P3), and credits run out mid-demo.

## Terms

| Term | Meaning | In code |
|---|---|---|
| Teacher | **The person using Protégé**, whoever they are (TA, teacher, or a real-life student learning by teaching) | `teacher` in UI copy and prompts; the auth user is `user` / `user_id` |
| Student | **The AI** being taught, never a real person | `student` |
| Persona | The student's age level and voice: Pip 6, Sam 12 (MVP); Alex 16, Dr Sceptic (add-on) | `persona` |
| Memory mode | How fast the student forgets: Goldfish, Normal, Elephant | `memoryMode` (S₀ = 0.5, 2, ∞ sim-days) |
| Teaching session | One sitting of teaching, from setup to exam and coach report. **Not** an auth session | `teaching_sessions`, `TeachingSession`. Never `session` alone, which clashes with Supabase's auth session |
| Session type | Contained (fresh student, one-shot) or dynamic (persistent student across days; grow phase) | `sessionType` |
| Turn | One message, by the teacher or the student | `turns`, `turnId` |
| Syllabus graph | Ground-truth concepts extracted from the pasted material | `syllabus`, `concept` |
| Key facts | The source-backed facts of a concept. Only the assessor, grader and coach see them | `keyFacts` |
| Belief | What the student thinks about one concept, in its own words | `belief`, `studentText` |
| Prior knowledge | Beliefs the student starts with on a library topic (GCSE level), possibly wrong | `source = 'prior'`; concepts with `prior: true` |
| Library topic | A built-in syllabus shipped as static JSON | `library_id`; files in `docs/lovable/syllabi/` |
| Web of ideas | The on-screen graph of syllabus concepts and beliefs | UI only: `IdeaWeb` |
| Fog | A syllabus concept the student hasn't heard of yet, drawn as a grey outline | `displayQuality = 'fog'` |
| Quality | Stored label of a belief: accurate, partial, vague, misconception, unknown-word | `quality` |
| Display quality | What the web shows. An uncaught misconception *displays* as accurate. UI labels: "Understood" = accurate, "Partial" = partial or vague, "Unknown word" = unknown-word | `displayQuality()` |
| Misconception / Bug | A stored wrong belief. "Bug caught" is the UI word for correcting one | `quality = 'misconception'`, `misconceptionCaught` |
| Teach-back | The first line of every student reply, restating what it understood | — |
| Strength | Memory strength 0–1, computed on read and never stored | `strength()` |
| Stability | How slowly a belief fades. It doubles on each reinforcement | `stability` |
| Sim-day | Simulated day used for forgetting. The demo compresses it | `simNow`, `lastReinforcedSim` |
| Bucket | How the student can use a belief right now: confident, fuzzy, forgotten, unknown-word, missing | `Bucket` |
| Frontier | The next concepts to learn: untaught, with all prereqs taught | `frontier()` |
| Assessor | The LLM call that sees the source and writes beliefs | `assessorPrompt`, `assess` function |
| Student reply | The LLM call that speaks as the student, from beliefs only | `studentPrompt`, `student-reply` function. Not to be confused with the `student` entity |
| Grader | The LLM call that marks exam answers against the answer key | `graderPrompt` |
| Exam | Questions answered from beliefs only, gated by code | `exam`, `examPlan()` |
| Trace-back | The link from a wrong exam answer to the turn that caused it | `traceTurnId` (= the belief's `learnedFromTurn`) |
| Coach report | End-of-session feedback on the teacher's explanations | `coach`, `coach_report` |
| Mischief | Optional mode: the student sometimes stores a classic misconception on purpose | `mischief`, `rollMischief()` |
| Brain health / XP | Average strength across beliefs / points for good teaching | `brainHealth()`, `xp` |

## Context

```mermaid
flowchart LR
  teacher([Teacher<br/>TA, teacher or student]) -->|pastes material, teaches, sits exam| sys[Protégé<br/>web app on Lovable Cloud]
  sys -->|sign-in| google[(Google sign-in<br/>managed by Lovable)]
  sys -->|assessor, student, grader,<br/>extraction, coach calls| ai[(Lovable AI gateway<br/>Gemini models)]
  team([Team, dev time]) -.->|two-way sync| gh[(GitHub repo)]
  gh -.-> sys
```

## Shape

| Decision | Choice | ADR |
|---|---|---|
| Form factor | Web app built in Lovable (framework is Lovable's choice: TanStack Start for new projects), laptop browser | [0001](adr/0001-web-app-built-in-lovable.md), [0006](adr/0006-lovable-decides-implementation.md) |
| Backend and data | Lovable Cloud: Postgres with row-level security on every table, and server functions | [0002](adr/0002-backend-lovable-cloud.md) |
| Identity | Google sign-in, managed by Lovable | [0002](adr/0002-backend-lovable-cloud.md) |
| LLM | Lovable AI gateway (Gemini, OpenAI and, in newer apps, Claude models), called only server-side through one `llm` module | [0003](adr/0003-llm-via-lovable-ai-gateway.md) |
| Core separation | The student never sees the source. The exam is gated by code and the LLM only phrases answers. Enforced server-side. | [0004](adr/0004-separated-pipeline-and-code-gated-exam.md) |
| Updates | Request/response: the assess result redraws nodes, then the student reply streams | [0005](adr/0005-request-response-updates.md) |
| Team workflow | One Lovable driver for the UI. Others work locally on prompts, probes and pure logic, pushing to the synced GitHub branch. | DECISIONS.md |

**Quality priorities (tie-breakers, in order):**
1. **Fairness and trace-back integrity.** Every student mistake must come from the teaching, and every wrong exam answer must point at the right turn.
2. **Demo reliability.** The node updates in under 3 s, credits don't run out, and there's a backup video.
3. **Build speed.** Four hours, so prefer whatever Lovable does by default unless it breaks 1 or 2.

**Seams for change:** the LLM provider (`llm` module), the backend (`store` module, because moving off Lovable Cloud is a manual migration), and the forgetting model (pure code; its numbers are tuning values).

## Containers

```mermaid
flowchart LR
  subgraph browser[Browser]
    ui[ui<br/>React screens + web of ideas]
    coreB[core<br/>display, strength]
  end
  subgraph cloud[Lovable Cloud]
    fn[pipeline server functions<br/>ingest · assess · student-reply · exam · coach]
    coreS[core + prompts + llm]
    db[(Postgres<br/>row-level security)]
  end
  ai[(Lovable AI gateway<br/>Gemini)]
  ui -->|calls as the signed-in user| fn
  ui -->|reads via store| db
  ui --- coreB
  fn --- coreS
  fn -->|reads/writes via store| db
  coreS -->|prompts| ai
```

## Modules

| Module | Responsibility | Owns data | Depends on | Owner | Doc |
|---|---|---|---|---|---|
| core | Pure rules: forgetting, buckets, exam gating, Mischief, XP, syllabus validation, student context | Shared types only | nothing | C | [core](modules/core.md) |
| prompts | Prompt templates, output schemas, eval cases (P1, P2, P4) | Templates, `evals/` | core (types) | B | [prompts](modules/prompts.md) |
| llm | The single gateway to the model: validated JSON, streams, usage log | none | Lovable AI gateway | C | [llm](modules/llm.md) |
| pipeline | Server functions for each step. Enforces the student/assessor separation | none (writes via store) | core, prompts, llm, store | C | [pipeline](modules/pipeline.md) |
| store | Schema, row-level-security policies, typed data access | All tables | Lovable Cloud | C | [store](modules/store.md) |
| ui | Screens and the web of ideas, built in Lovable | UI state | core, store, pipeline | A | [ui](modules/ui.md) |

**Team of 3:**
- **A (Lovable driver):** `ui`.
- **B:** `prompts` and the probes, plus the coach report prompt and the demo material.
- **C:** `core`, `store`, `llm` and `pipeline`.

Since [ADR 0006](adr/0006-lovable-decides-implementation.md), Lovable writes the code and ownership means owning the rules and checks:
- **A** drives Lovable with the build prompts.
- **B** owns the AI prompt texts and the eval cases.
- **C** owns the data model, reviews the access rules, and runs the acceptance checks.

With only 2 people, B and C merge into one.

## Design

- **Source:** the UI will be generated in Google Stitch from [design/stitch-prompt.md](../../design/stitch-prompt.md), then exported into `design/` (`01-setup.*`, `02-teaching-room.*`, …).
- **Source of truth:** colours, type, spacing, radius and per-screen layout. The semantic knowledge palette (green accurate, amber partial/vague, purple unknown word, grey dashed fog, red only for wrong exam answers) is fixed by `core.displayQuality`.
- **Inspiration only:** Stitch's sample text and data, and any invented navigation or buttons.
- **Left out until it has a function:** extra tabs, settings pages, profile menus, and the "coming soon" personas beyond a dimmed card.
- **Until the export exists:** Lovable's defaults (shadcn/Tailwind) are fine, and restyling later is cheap.

## Testing strategy

| Part | How it's tested |
|---|---|
| core | **Unit tests on the dev machine** (seconds): every rule in [core](modules/core.md), including "student context contains no keyFacts" and "Elephant never decays" |
| prompts | **Prompt evals** run by hand against the gateway (cost credits): P1 leak (0 leaks), P2 calibration (≥7/8), P4 sycophancy (only real fixes return `corrects`). Rerun after every prompt change |
| llm | Smoke call from a deployed function. Timing and credits recorded during P3 |
| pipeline | Separation is covered by core's unit test. End-to-end runs follow the manual checklist |
| store | **Manual two-account row-level-security check.** A human reviews the policies |
| ui | Manual checklist: [docs/testing.md](../testing.md) |

## Stack

**Lovable decides the implementation** ([ADR 0006](adr/0006-lovable-decides-implementation.md)). We fix only what's below.

| Part | Fixed by us | Left to Lovable |
|---|---|---|
| App | A web app built in Lovable and published on Lovable's hosting | Framework (TanStack Start for new projects), routing, components, styling system |
| Backend | Lovable Cloud: Postgres, Google sign-in, and the tables and row-level-security rules in [store](modules/store.md) | Migrations, client library, server-function mechanism |
| AI | Lovable AI gateway, server-side only, through one `llm` module. Prompt texts from [docs/lovable/llm-prompts.md](../lovable/llm-prompts.md) | The call code and schema-validation library. Model ids are a tuning choice (fast model for the student, stronger for assessor and grader) |
| Student-mind rules | One framework-free TypeScript file with unit tests ([core](modules/core.md)) | Where it lives, and the test runner |
| Graph | Force-directed, with the colour, opacity and edge rules in [ui](modules/ui.md) | The library (suggestion: react-force-graph-2d) |
| UI look | The knowledge palette. Otherwise the Stitch export in `design/` | Everything else |

**Hand-off pack:** [docs/lovable/](../lovable/README.md) has the knowledge file, the build prompts with checks, the AI prompts and evals, and the demo material.

**Agent skills:** none needed for the Lovable build. For local work in the synced repo,
`supabase/agent-skills` may help with SQL and row-level-security review, since Lovable Cloud
runs on Postgres. Vet any skill before installing it.

## Build order

Times are for the 4-hour hackathon. Each step lists the owners (A/B/C).

0. **Prep (before the hackathon if allowed, otherwise 0:00–0:30):**
   - **A:** Lovable project, Cloud on, Google sign-in, GitHub sync, empty screens from the Stitch export.
   - **B:** run probes P1–P4 on the chosen model with the demo's brain-biology paragraph, and draft the prompts.
   - **C:** migrations and row-level security, plus the `core` skeleton with tests. (status: )
1. **Walking skeleton (0:30–1:15, all):** sign in → paste → `ingest` → one `assess` turn → belief row → `student-reply` → one code-gated exam question graded, with a trace link. This validates the riskiest assumption inside the app. (status: )
2. **Teaching loop (1:15–2:15):**
   - **A:** chat, persona picker (Pip, Sam), and the web of ideas with fog, colours and immediate node updates.
   - **B:** assessor tuning until P2 and P4 still pass.
   - **C:** belief writes, corrections and XP events. (status: )
3. **Full exam with trace-back (by 2:15):**
   - **C:** all questions, the grader and the score.
   - **A:** exam screen, and clicking a wrong answer jumps to the turn. (status: )
4. **Coach report (2:15–2:45):** B writes the prompt, C the function, A the screen. (status: )
5. **Add-ons in order (2:45–3:30), each droppable:**
   - forgetting, the time slider and *Skip 3 days* (C+A)
   - Mischief (B+C)
   - XP and the "Bug caught" animation (A)
   - PDF upload
   - more personas (status: )
6. **Demo freeze (3:30–4:00):** seed 2 demo students, rehearse the 90-second script, record the backup video. Nothing new after 3:30. (status: )

## Changes

| # | Change | Size | Status |
|---|---|---|---|
| [0001](changes/0001-built-in-a-level-syllabi-and-prior-knowledge.md) | Built-in AQA A-level Biology topics, with GCSE prior knowledge as beliefs | Large | Approved 2026-11-28 |

## Human-only steps

- [ ] **Lovable workspace:** confirm the credit balance, who owns the workspace, and whether auto top-up is on, so the demo doesn't stop on HTTP 402.
- [ ] **Create the Lovable project and connect GitHub sync**, then copy this folder's `docs/`, `design/` and `CLAUDE.md` into the repo Lovable creates.
- [ ] **Paste [knowledge.md](../lovable/knowledge.md)** into Lovable's Project Knowledge.
- [ ] **Google sign-in:** use Lovable's managed Google auth. If you switch to your own OAuth client, the Google Cloud consent screen setup is manual.
- [ ] **Generate the UI in Google Stitch** from [design/stitch-prompt.md](../../design/stitch-prompt.md), and export it into `design/`.
- [ ] **Review the row-level-security policies by hand** after step 0a (C). Run the two-account check with two Google accounts.
- [ ] **Have a biology teacher check** the three topic files in [docs/lovable/syllabi/](../lovable/syllabi/), [demo-material.md](../lovable/demo-material.md) and the [sample lesson notes](../lovable/sample-lesson-notes-nerve-impulses.md) before the demo. They were written by Claude in its own words.
- [ ] **Run evals P1–P4** on `/lab` and log the results (B).
- [ ] **Demo:** decide who holds the demo account, rehearse the 90-second script on the venue network, and record the backup video.
- [ ] **Hackathon rules:** check whether work done before the event (the docs, the Stitch designs, step 0) is allowed.

## Risks and open questions

- **Lovable drifts from the contract:** generated code may quietly break a non-negotiable (for example sending keyFacts to the student call). Each build prompt ends with acceptance checks, and C runs them.
- **Probes run inside the app:** the gateway is reached from the app's server side, so probes P1–P4 run from a hidden `/lab` page that Lovable builds in step 0 ([ADR 0006](adr/0006-lovable-decides-implementation.md)).
- **Credit burn:** how many credits a 20-turn session plus exam plus coach report costs on Gemini 3 Flash. Measure during P3.
- Spec deviations recorded so far:
  - Firestore → Postgres with row-level security ([store](modules/store.md)).
  - Extraction also returns `commonMisconceptions[]` per concept, used by Mischief.
  - Vague explanations become misconceptions only when a natural wrong reading exists.
  - The exam is gated by code.
