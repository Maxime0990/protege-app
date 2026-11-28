# Manual checklist

The checks unit tests can't cover: the deployed app, real Google accounts, the AI gateway and
the demo laptop. Run the relevant section after each build step. Commands get filled in at A4.

## One-time setup

1. Lovable project created, with Lovable Cloud on, Google sign-in enabled and GitHub sync connected.
2. Two Google accounts available for testing: **account A** (the demo account) and **account B** (the row-level-security check).
3. The demo material is saved in the repo: a brain-biology paragraph of about 12 concepts.

## Probes (before or during step 0)

- [ ] **P1 leak:** in 8 teaching-turn cases on untaught concepts and leading questions, the student never states a fact it wasn't taught.
- [ ] **P2 calibration:** at least 7 of 8 assessor labels match a human's (accurate, partial, vague, wrong). Vague becomes a misconception only when a natural wrong reading exists.
- [ ] **P3 latency and credits:** the node updates in under 3 s, the first student token arrives in under 4 s, and credits per 20-turn session are recorded in DECISIONS.md.
- [ ] **P4 sycophancy:** of 4 "corrections", only the 2 real fixes return `corrects`.

## Store: row-level security

- [ ] A human has read every policy. Each table allows select, insert, update and delete only where `user_id = auth.uid()`.
- [ ] Signed in as account B: no syllabus, student, belief, turn, exam or teaching session of account A is visible, either in the app or through a direct query from the browser console.
- [ ] Signed out: every table returns nothing.

## Walking skeleton (step 1)

- [ ] Sign in with Google, then paste the demo paragraph. Between 8 and 15 concepts appear as fog.
- [ ] One teaching message creates a teacher turn, belief rows and a student reply whose first line is a teach-back.
- [ ] The student-reply request contains no keyFacts text (check the function log).
- [ ] One exam question on an *untaught* concept answers "I haven't learned that yet" with no LLM call.
- [ ] One exam question on a taught concept is graded, and its trace link points at the right turn.

## Change 0001: library topics and prior knowledge

- [ ] Three AQA topic cards appear. Picking one creates Jo with lit GCSE nodes, without an `ingest` call.
- [ ] Prior misconceptions display green until caught or revealed.
- [ ] "What do you already know?" is answered from prior beliefs only (eval P5.1).
- [ ] Correcting a prior misconception flips it and gives +25 XP (P5.2).
- [ ] An exam answer that traces to a prior belief says "From prior knowledge, never corrected" (P5.3).
- [ ] The "uncovered" % ignores GCSE nodes.
- [ ] Paste-your-own still works, with no prior knowledge.
- [ ] Pasting `docs/lovable/sample-lesson-notes-nerve-impulses.md` gives 8–15 concepts that match the lesson's sections.
- [ ] A biology teacher has checked all three topic files.

## Teaching loop (step 2)

- [ ] Touched nodes change colour **before** the student reply starts streaming.
- [ ] The vague demo line ("neurons pass signals across the gap") produces a misconception that *displays* green. The reveal toggle shows it.
- [ ] A real correction flips it, with the animation and "+25 Bug caught". "No, that's wrong" alone does not flip it.
- [ ] Pip turns undefined jargon into a purple unknown-word node and asks about it.
- [ ] Must not break: refreshing the page keeps the beliefs and the chat.

## Exam and trace-back (step 3)

- [ ] The score matches the number of correct rows.
- [ ] Clicking a wrong answer highlights the node and scrolls the chat to the causing turn.
- [ ] A misconception found only in the exam earns no XP.
- [ ] A prior-knowledge error shows "From prior knowledge, never corrected" with no link.
- [ ] Untaught, forgotten and unknown-word rows show their own chips, with no AI call for them.
- [ ] A retake earns XP only for points above the best previous score.

## Coach report (step 4)

- [ ] It lists the vague demo line, any unexplained jargon and the missed misconceptions, each linking to its turn.
- [ ] An uncorrected GCSE misconception appears with a GCSE tag and no turn link.
- [ ] Reopening with no new turns makes no AI call, and fewer than 2 teacher turns shows the empty state.
- [ ] No item points at a turn or concept that doesn't exist.

## Forgetting add-on (step 5)

- [ ] With Goldfish memory, *Skip 3 days* fades A-level nodes, the GCSE nodes stay solid, and the student re-asks straight away without a teacher message.
- [ ] Re-teaching a faded concept restores it and gives +5 XP.
- [ ] After a skip, the exam answers "I forget" for forgotten concepts.
- [ ] Elephant never fades.

## Demo (step 6)

- [ ] The 90-second script runs end to end on the demo laptop and projector, on the venue network.
- [ ] The two seeded demo students load under account A, and "Reset demo students" restores them with no AI calls.
- [ ] The backup video is recorded and playable offline.
- [ ] Enough credits remain for at least 3 full rehearsals plus the live demo.

## Debugging

- Edge Function logs in Lovable Cloud: each `llm` call logs `{fn, model, inputTokens, outputTokens, ms}`.
- Commands are filled in at A4.

## Emergency

- If AI calls fail or credits run out mid-demo, switch to the backup video.
- If a bad belief state ruins a rehearsal, start a fresh contained student. Nothing carries over.
