# Decisions

Every decision, however small, gets a line: shape choices, module splits, stack picks, and
later changes and tuning values. Newest at the bottom.

| Date | Stage | Decision | Reason |
|---|---|---|---|
| 2026-11-28 | Explore 0001 | Build for a hackathon first, then grow into a real app | User's choice: demo the contained MVP, but don't paint the design into a corner |
| 2026-11-28 | Explore 0001 | Pitch to teachers (TAs reviewing material, experienced teachers revising); keep the product usable by students | User's choice: teachers are the easier sell, and the product idea stays broad |
| 2026-11-28 | Explore 0001 | A vague explanation becomes a misconception only when a natural wrong reading exists; otherwise it is stored as vague/partial and hedged | User's choice: fairer, and avoids the AI inventing errors (changes spec Prompt 1) |
| 2026-11-28 | Explore 0001 | The student is blank on every syllabus concept; it knows only everyday life | User's choice: the score depends only on the teaching, and leaks are testable |
| 2026-11-28 | Explore 0001 | Verdict proposed: Go, with a code-gated exam (approach C) and teacher-first framing | The exam is where the student LLM is most likely to leak real knowledge; code gating closes that at no extra cost. Awaiting user agreement |
| 2026-11-28 | Explore 0002 | Competitor desk search done: 5 groups (Feynman apps, research teachable agents, teacher-training sims, AI teacher assistants, tutor-testing tools), 7 gaps | User asked what gaps exist, especially for teacher-oriented tools |
| 2026-11-28 | Explore 0002 | Verdict proposed: Go; position as "explanation rehearsal with proof"; classroom management is a non-goal; add probe P4 (assessor sycophancy) | No tool found combines a belief-based outcome, leak-proof state, your own material, a visible state and forgetting; teacher sims train interaction, not content. Awaiting user agreement |
| 2026-11-28 | Explore 0001, 0002 | Both verdicts agreed (Go; code-gated exam; position as "explanation rehearsal with proof") | User accepted at checkpoint E |
| 2026-11-28 | A1 brief | Build: 4 hours, team of 2–3 | User's answer |
| 2026-11-28 | A1 brief | Budget: Lovable credits; assumed the app is built in Lovable, so the spec's Firebase stack is reopened for stages 2/4 | User has Lovable credits; credits cover building, Cloud and AI gateway calls from one balance |
| 2026-11-28 | A1 brief | A simple coach report (one end-of-session call, no profile carry-over) is in the MVP | User's choice: it's what teachers would pay for |
| 2026-11-28 | A1 brief | MVP = contained session: ingest → Pip/Sam with Elephant memory → assessor + student turns → live web → code-gated exam with trace-back → simple coach report. Forgetting is the first add-on | Gets the pitch (exam + trace-back) working first; forgetting is valuable for the demo but droppable |
| 2026-11-28 | A1 brief | Riskiest assumption: the assessor judges explanations and corrections fairly; validated by probes P2 + P4 and the walking skeleton | If it misjudges, mistakes feel invented and the trace-back is wrong |
| 2026-11-28 | A1 brief | Brief approved, including the assumption that the app is built in Lovable | User approved at checkpoint A1 |
| 2026-11-28 | A2 shape | Forced: web app; server functions for every LLM call; hosted database with sign-in; Google sign-in; forgetting as plain code | Lovable and laptop demo; keys can't live in the browser; demo students and "then grow"; exam gating depends on testable maths |
| 2026-11-28 | A2 shape | Backend: Lovable Cloud (ADR 0002) | User's choice: zero setup, managed Google auth, works with the AI gateway; migration later is manual, so data access sits behind a `store` module |
| 2026-11-28 | A2 shape | LLM: Lovable AI gateway behind one `llm` module (ADR 0003) | User's choice: paid from credits, no key; the provider is the likeliest thing to change |
| 2026-11-28 | A2 shape | The student never sees the source; the exam is gated by code, enforced server-side (ADR 0004) | From explorations 0001 and 0002; prompt-only students leak and drop misconceptions |
| 2026-11-28 | A2 shape | Request/response updates with a streamed student reply, no realtime subscriptions (ADR 0005) | User's choice: simpler and easier to secure; revisit for shared or multi-device views |
| 2026-11-28 | A2 shape | Team flow: one Lovable driver for the UI; others push prompts, probes and pure logic to the synced GitHub branch | User's choice: Lovable sync is two-way; avoids serialising the whole team through one editor |
| 2026-11-28 | A2 shape | Quality priorities: 1 fairness and trace-back integrity, 2 demo reliability, 3 build speed | Proposed by Claude; confirmed by user at A2 |
| 2026-11-28 | A2 shape | Shape approved | User confirmed at checkpoint A2 |
| 2026-11-28 | A3 modules | Six modules: core (pure), prompts, llm, pipeline (Edge Functions), store (schema + row-level security), ui | Keeps the logic that matters most (forgetting, gating, separation) pure and unit-testable; the provider and backend sit behind one module each |
| 2026-11-28 | A3 modules | Team of 3: A = ui (Lovable driver); B = prompts + probes; C = core, store, llm, pipeline | User: 3 people; the split follows module boundaries so nobody edits the same files |
| 2026-11-28 | A3 modules | Tables: profiles, syllabi, students, beliefs, teaching_sessions, turns, exams; `user_id = auth.uid()` row-level security on all | Replaces the spec's Firestore schema and rule (ADR 0002) |
| 2026-11-28 | A3 terms | "Teaching session" in code is `teaching_sessions` / `TeachingSession`, never bare `session` | Clashes with Supabase's auth session |
| 2026-11-28 | A3 terms | The LLM call that speaks as the student is `student-reply` / `studentPrompt` | Avoids confusion with the `student` entity |
| 2026-11-28 | A3 modules | Beliefs store `lastReinforcedSim` in sim-days, not timestamps; Skip 3 days adds to `offset_days` | Makes time compression and skipping plain arithmetic |
| 2026-11-28 | A3 modules | Extraction also returns `commonMisconceptions[]` per concept | Mischief needs a classic misconception list for the topic (spec gave no source for it) |
| 2026-11-28 | A3 modules | Edge Functions run as the calling user; the service-role key is never used | Row-level security then protects every write too |
| 2026-11-28 | A3 modules | The assessor gets all concepts' keyFacts to start; narrow with a code pre-filter only if P2 fails | 8–15 short concepts fit easily; simpler first |
| 2026-11-28 | A3 design | No designs yet; UI to be generated in Google Stitch from design/stitch-prompt.md. Tokens and layout are the source of truth, sample content is inspiration only | User asked for a Stitch prompt |
| 2026-11-28 | A3 build | Build order: prep and probes → walking skeleton → teaching loop → exam + trace-back → coach report → add-ons → demo freeze at 3:30 | The walking skeleton validates the riskiest assumption in the app; the exam lands by the midpoint |
| 2026-11-28 | A3 modules | Module map approved | User approved at checkpoint A3 |
| 2026-11-28 | A4 hand-off | Reshape stage 4: Lovable decides the implementation (framework, server functions, layout, libraries); we hand over a behaviour contract in docs/lovable/ (ADR 0006, supersedes 0001's framework detail) | User: "give enough context and architecture to Lovable". New Lovable projects use TanStack Start since 2026-05-13, so stack-level docs would already be stale |
| 2026-11-28 | A4 hand-off | Team roles change: A drives Lovable; B owns AI prompt texts and eval cases; C owns the data model, the access-rule review and the acceptance checks | Lovable writes the code, so ownership moves to rules and checks (partly replaces the A2 team-flow line) |
| 2026-11-28 | A4 hand-off | Probes P1–P4 run from a hidden /lab page inside the app | The Lovable AI gateway is reached from the app's server side |
| 2026-11-28 | A4 hand-off | Hand-off pack written: docs/lovable/ (knowledge, build prompts with checks, AI prompt texts and evals, demo material) plus CLAUDE.md | Gives Lovable the behaviour contract and gives the team the order of work |
| 2026-11-28 | A4 hand-off | Model choice is a tuning value: a fast model for student reply and exam phrasing, a stronger one for assessor and grader | Fairness is the riskiest assumption; student-reply latency matters most |
| 2026-11-28 | Change 0001 | MVP focuses on built-in syllabi: three AQA A-level Biology topics (nerve impulses & synapses, enzymes, membranes & transport); pasting stays as a secondary option | User's choice |
| 2026-11-28 | Change 0001 | The student gets default knowledge: GCSE-level prior beliefs (`source = 'prior'`), including one typical misconception per topic (ADR 0007). Pasted material stays blank | User chose "both"; storing prior knowledge as beliefs keeps ADR 0004's separation |
| 2026-11-28 | Change 0001 | Library topics are static JSON in the app, copied into the user's `syllabi` row; no shared table, no change to row-level security | Simplest for the hackathon (ADR 0007) |
| 2026-11-28 | Change 0001 | New persona Jo (17, Year 12, did GCSE) for library topics; Pip and Sam stay for pasted material | A-level topics need an A-level-age student |
| 2026-11-28 | Change 0001 | Prior beliefs don't fade in the MVP (stability Infinity) and are excluded from the "uncovered" %; a trace to one shows "From prior knowledge, never corrected" | Keeps the forgetting add-on unchanged; makes the GCSE-misconception moment visible in the exam |
| 2026-11-28 | Change 0001 | Topic content written by Claude in its own words, using only AQA topic headings and references; needs a biology teacher's check | The AQA specification is copyrighted; accuracy matters for a teacher pitch |
| 2026-11-28 | Change 0001 | Demo uses generated sample lesson notes (labelled as sample) for the "use my own material" moment; no copied internet or textbook material | Teachers bring their own material, but copyrighted resources can't go in a product pitch; generated notes match the library topic and are checked once |
| 2026-11-28 | Open idea | Prior knowledge for pasted material (match to a library topic, or pick a level) — a medium change, after the hackathon | Raised when discussing teacher material; the paste path currently starts blank |
| 2026-11-28 | Build step 2 | Step 2 prompt rewritten for the current build (change 0001 done, Stitch export in design/code.html); Setup, server functions, prompts and database untouched | The original prompt predated change 0001 and the design export, and would have rebuilt Setup |
| 2026-11-28 | Build step 2 | New in step 2: click a node to inspect the student's belief (studentText, display quality, GCSE tag, "Learned in turn N"), never keyFacts | Makes the "inspectable brain" edge visible; respects hidden misconceptions |
| 2026-11-28 | Build step 2 | "Skip 3 days" hidden until the forgetting add-on (5a), although the export shows it | No buttons for features that don't exist (ui rule 4) |
| 2026-11-28 | Terms | UI label "Understood" = stored quality `accurate`; "Partial" covers `partial` and `vague` | The Stitch export uses "Understood" |
| 2026-11-28 | Build step 3 | Step 3 prompt rewritten for the current build: reuses design/code.html tokens (no Stitch export for this screen), keeps exam gating, adds the "Doesn't know the word" chip, the prior-knowledge trace, an answer key on expand, filters, opening the node's belief panel, retakes | The original prompt predated change 0001, the design export and step 2's belief panel |
| 2026-11-28 | Build step 3 | Exam XP: first exam +10 per correct answer; a retake earns +10 only per point above the best previous score | Stops retakes farming XP (updates the XP rule in knowledge.md and core) |
| 2026-11-28 | Build step 3 | The answer key is shown to the teacher on the exam screen only, never to the student calls | The teacher needs it to see why an answer was wrong; ADR 0004 is about what the student sees |
| 2026-11-28 | Build steps 4–6 | Steps 4–6 rewritten for the current build (change 0001, steps 2–3, design tokens) | The originals predated change 0001, the design export and the step 2–3 screens |
| 2026-11-28 | Build step 4 | Coach sees syllabus keyFacts (needed for "the truth"); its output ids are checked against the database and invalid items dropped; the report is cached by turn count; no AI call under 2 teacher turns | Rule 1 allows the coach to see facts; LLMs can invent ids; saves credits |
| 2026-11-28 | Build step 4 | Missed misconceptions include uncorrected prior (GCSE) beliefs, with turnId null and source "prior" (Prompt 4 updated) | Change 0001 makes these a key teaching moment |
| 2026-11-28 | Build step 5a | Memory mode on Setup, default Normal; prior beliefs never fade; default time is real time with an optional "Demo speed" of 1 real minute = 1 sim-day; after "Skip 3 days" the student re-asks immediately with no teacher message | Matches demo step 4 without decaying everything during normal use |
| 2026-11-28 | Build step 5c | XP polish reduced to a check that each XP rule is implemented once, plus a "+N" float | Most XP was built in steps 2–3 |
| 2026-11-28 | Build step 5d | PDF text is extracted in the browser, limited to about 20 pages / 40,000 characters; the PDF file is not stored | Keeps uploads small and avoids storing third-party documents |
| 2026-11-28 | Build step 5e | Alex and Dr Sceptic offered for both flows; prior knowledge belongs to the topic, not the persona | Simplest rule; Jo stays the default for library topics |
| 2026-11-28 | Build step 6 | Demo students are seeded from /lab; Demo 2 uses a written 5-message enzymes script, then a saved snapshot, so "Reset demo students" makes no AI calls | Repeatable rehearsals without spending credits |
