# Protégé: build prompts for Lovable, in order

Person A sends these one at a time. **Don't send the next prompt until person C has ticked
the checks** for the current step. The checks repeat [docs/testing.md](../testing.md).

Every prompt assumes the project knowledge ([knowledge.md](knowledge.md)) is set and GitHub
sync is on, so Lovable can read `docs/`. If a step goes wrong three times, stop re-prompting
and look at what's actually happening (the stuck detector in `CLAUDE.md`).

---

## Step 0a: project, auth, database

```text
Set up Protégé as described in the project knowledge. Enable Lovable Cloud with Google
sign-in only. Create the tables from "Data model" exactly, each with user_id defaulting to
auth.uid() and row-level-security policies allowing select/insert/update/delete only where
user_id = auth.uid(). Create empty pages for Sign-in, Setup, Teaching room, Exam results and
Coach report, with simple routing between them and no other navigation. Don't build any AI
features yet. Show me the SQL policies you created.
```

Checks (C):
- [ ] Read every policy. Each table is restricted to `user_id = auth.uid()` for all four operations.
- [ ] Sign in with Google works on the published URL.
- [ ] Signed in as account B, none of account A's rows are visible.

## Step 0b: the student-mind rules and the AI gateway, plus the lab page

```text
Create one plain TypeScript module with no framework imports that implements every rule in
"Student mind rules" in the project knowledge (strength, simNow, buckets, reinforce,
display quality, exam trace-back, XP, Mischief roll with an injectable random function,
frontier), plus a function studentContext(...) that returns ONLY labels and studentText
grouped as justLearned/confident/fuzzy/forgotten/unknownWords/frontier. Its type must have
no field for keyFacts, sourceText, answers or commonMisconceptions. Write unit tests for every
rule, including "Elephant never decays" and "studentContext never contains any keyFacts
string".

Then create one server-side llm module that calls the Lovable AI gateway, with
complete(prompt, schema) that validates JSON (retry once) and stream(prompt) for streamed
text, logging model, tokens and milliseconds for every call. No AI call may run in the
browser.

Finally add a hidden /lab page (not linked anywhere) where I can paste a system prompt and
a user message, choose the model, run it through the llm module, and see the output and
timing.
```

Checks (C):
- [ ] The unit tests exist and pass. Ask Lovable to run them and show the result.
- [ ] `/lab` returns a model answer, and the timing is logged.
- [ ] The browser's network tab shows no call going straight to an AI provider.

**Person B, while 0a and 0b run:** prepare the prompts and evals from
[llm-prompts.md](llm-prompts.md). As soon as `/lab` works, run P1–P4 there and log the results.

## Step 1: walking skeleton (thinnest path through the whole loop)

```text
Build the thinnest end-to-end path, using the prompt texts in docs/lovable/llm-prompts.md
verbatim:
1. Setup: a textarea + "Build syllabus" calls server function `ingest` (Prompt 0), validates
   the result (8-15 concepts, unique ids, prereqs only known ids, no cycles) and saves it.
   Show the concept labels. Then a "Start teaching" button creates a student (persona Sam,
   memory Elephant) and a teaching session.
2. Teaching room: a plain chat. Sending a message calls `assess` (Prompt 1), which saves the
   teacher turn and writes beliefs following the rules in the project knowledge; then calls
   `student-reply` (Prompt 2) built ONLY from studentContext, streams the reply and saves it.
   Show the beliefs as a simple list for now (label, quality, studentText).
3. A "Take the exam" button calls `exam`, which for each question uses the code gating from
   the project knowledge (canned answers make no AI call), phrases the rest with Prompt 3a and
   grades with Prompt 3b. Show score and per-question rows with a link that scrolls the chat
   to traceTurnId.
```

Checks (C):
- [ ] Pasting [demo-material.md](demo-material.md) gives 8–15 concepts.
- [ ] One message creates a teacher turn, beliefs and a streamed student reply that starts with a teach-back.
- [ ] The `student-reply` request contains no keyFacts text. Check the server log or ask Lovable to print the prompt in `/lab`.
- [ ] An untaught question answers "I haven't learned that yet", with no AI call logged.
- [ ] A taught question is graded, and its link scrolls to the right turn.

## Change 0001: built-in A-level topics and prior knowledge

Send this **after step 1** if you've already built it. If you haven't started yet, update
the project knowledge first and send it right after step 1 anyway: it builds on the walking
skeleton.

```text
Add built-in syllabus topics and student prior knowledge, following the updated project
knowledge (sections "Words", "Student mind rules", "Data model" and "Screens"):

1. Data: add beliefs.source ('prior' | 'taught', default 'taught'), and nullable
   syllabi.library_id, syllabi.board, syllabi.spec_ref. Add 'jo' as a persona. Keep the
   existing row-level-security policies unchanged and show me the migration.
2. Library: ship the three JSON files in docs/lovable/syllabi/ (aqa-nerve-impulses,
   aqa-enzymes, aqa-membranes-transport) as static data in the app. Concepts with
   "prior": true are prior (GCSE) concepts. Use the files exactly as written; don't
   generate or rewrite their content.
3. Setup: lead with three topic cards (title, "AQA A-level Biology", specRef). Choosing one
   copies it into a new syllabi row for this user (no ingest call) and creates the student
   "Jo" (persona jo). Keep "Use my own material" as a smaller link to the existing paste
   flow with Pip/Sam.
4. Prior knowledge: when a student is created on a library topic, insert one belief per
   priorKnowledge entry with source 'prior', learned_from_turn_id null, stability Infinity.
   Add this to the student-mind rules file with unit tests: prior beliefs excluded from the
   "uncovered" %, and studentContext returns prior beliefs as a separate list with labels and
   studentText only (still never keyFacts).
5. Prompts: update the assessor, student-reply and persona text from
   docs/lovable/llm-prompts.md (assessor rule 9, the "YOU ALREADY KNEW BEFORE THIS TOPIC"
   list, the Jo persona).
6. Graph: prior concepts start lit in their belief colour with a small "GCSE" badge; a
   prior misconception displays green until caught, like any misconception.
7. Exam: if a wrong answer traces to a prior belief (no learned_from_turn_id), show
   "From prior knowledge, never corrected" instead of the turn link.
```

Checks (C):
- [ ] Three topic cards appear. Picking "Nerve impulses" creates Jo with 4 lit GCSE nodes, one of which is a hidden misconception (the reveal toggle shows it).
- [ ] "What do you already know?" gets an answer from prior beliefs only, with no A-level facts.
- [ ] Correcting "electricity like a wire" flips the GCSE node, with "+25 Bug caught".
- [ ] On a fresh enzymes Jo, the exam's temperature question is wrong and says "From prior knowledge, never corrected".
- [ ] The "uncovered" ring starts at 0% even though the GCSE nodes are lit.
- [ ] Paste-your-own still works with Sam and no prior knowledge.
- [ ] The student-reply payload still contains no keyFacts text.

## Step 2: the real teaching room

*Updated 2026-11-28 for builds that already have change 0001 and the Stitch export
`design/code.html`. Short version to send: "Read docs/lovable/build-prompts.md and do Step 2
exactly as written. Don't start Step 3."*

```text
Build Step 2, the real Teaching room, on top of what exists now. Don't change the server
functions, the AI prompts, the database or the Setup screen (it already has the topic cards
and the paste link).

Design source: design/code.html is the source of truth for the look and layout of this
screen: its colour tokens, fonts (Inter for UI, Nunito for the student's messages), spacing,
radius, the two-pane layout and the header. Its sample content is NOT real: replace "Sam,
12", the placeholder text and the example nodes with the real student (Jo for library
topics) and the real syllabus. UI labels map to stored quality like this: "Understood" =
accurate, "Partial" = partial or vague, "Unknown word" = unknown-word, grey dashed = fog
(not taught yet). Red is only for wrong exam answers, never on this screen.

1. Layout: chat on the left ("Rehearsal chat"), "Web of ideas" on the right, header with
   student name and persona chip, the "Syllabus uncovered" ring, the "Brain health" bar and
   XP; footer buttons "End session" and "Take the exam" wired to what already exists. Hide
   "Skip 3 days" for now: it arrives with the forgetting add-on (step 5a).
2. Web of ideas: a force-directed graph (suggestion: react-force-graph-2d). Every syllabus
   concept is a node. Colour from displayQuality, opacity from strength. Untaught = fog.
   Prior (GCSE) concepts start lit in their belief colour with a small "GCSE" badge. Faint
   lines for syllabus prereqs, solid lines for links the student made (a wrong link is
   drawn dashed grey, and only when the reveal toggle is on).
3. Immediate feedback: as soon as `assess` returns, update the touched nodes with a short
   pulse, BEFORE the student reply starts streaming.
4. Bug caught: when the assess result includes `corrects`, flip that node from its hidden
   misconception to Understood with a short animation and a floating "+25 Bug caught".
5. Reveal toggle and legend: "Reveal hidden misconceptions" shows uncaught misconceptions
   (including prior ones) with a distinct outline; the legend matches the export.
6. Inspect a belief: clicking a node opens a small panel with the concept label, the
   student's belief in its own words (studentText), its displayed quality, "GCSE" if prior,
   and "Learned in turn N" linking to that chat turn. Hidden misconceptions stay hidden
   unless the reveal toggle is on. Never show keyFacts here.
7. Header numbers: "Syllabus uncovered" = taught non-prior concepts / all non-prior
   concepts; "Brain health" = average strength of all beliefs; XP from the student record.
8. Chat: student messages in Nunito with the teach-back line in italics; every turn has a
   stable anchor (its turn id) so other screens can scroll to it.

When done, list the files you changed and confirm you didn't touch server functions,
prompts or the database.
```

Checks (C):
- [ ] The screen matches `design/code.html` (layout, colours, fonts) but shows the real student and syllabus, not the sample text.
- [ ] The nodes change colour, with a pulse, **before** the student reply starts.
- [ ] Jo's GCSE nodes are lit with a "GCSE" badge, and "electricity in a wire" displays as Understood until revealed.
- [ ] Teaching "the impulse passes across the synapse" vaguely produces a hidden misconception, and the reveal toggle shows it.
- [ ] A real correction flips it with the animation and "+25 Bug caught". "No, that's wrong" alone does not.
- [ ] Clicking a node shows Jo's belief in her words and a working "Learned in turn N" link, and no keyFacts.
- [ ] "Syllabus uncovered" starts at 0% and rises only for A-level concepts.
- [ ] No "Skip 3 days" button yet, and no red anywhere on this screen.
- [ ] A refresh keeps the beliefs and the chat.
- [ ] Paste flow: Pip turns undefined jargon into a purple node and asks about it.

## Step 3: full exam screen

*Updated 2026-11-28 for builds that already have change 0001 and step 2. Short version to send:
"Read docs/lovable/build-prompts.md and do Step 3 exactly as written. Don't start Step 4."*

```text
Build Step 3, the full Exam results screen, on top of what exists now. Keep the existing
`exam` server function and its code gating (canned answers with no AI call for missing,
unknown-word and forgotten concepts); don't change the AI prompts, the database or the
Teaching room except where item 6 says so. If a simpler exam screen exists from step 1 or
change 0001, replace it with this one and keep the "From prior knowledge" behaviour.

Design: there is no Stitch export for this screen. Reuse the tokens, fonts and card style
from design/code.html (Inter for UI, Nunito for the student's answers). Red (#D64545) is
used ONLY here, for wrong answers.

1. Header: a big score ("7 / 10"), the student's name and topic, and a one-line summary:
   "N answers trace back to your explanations, M to prior knowledge, K were never taught."
2. One row per exam question: the question, the student's answer in its own words (Nunito),
   and one status chip:
   - Correct (green)
   - Wrong (red)
   - Never taught (grey): bucket missing
   - Forgot (grey): bucket forgotten
   - Doesn't know the word (purple): bucket unknown-word
   Canned answers ("I haven't learned that yet.", "I forget.") count as not correct.
3. Wrong rows show where the error came from:
   - if it traces to a turn: a "Show where this came from" link (item 6);
   - if it traces to a prior belief: "From prior knowledge, never corrected" with a GCSE tag
     and no link.
   Never-taught and forgot rows show a short hint ("You didn't teach this" / "Jo learned
   this but forgot it") instead of a link.
4. Expand a row to see the answer key and the grader's short reason. Label it "Answer key"
   so it's clearly the teacher's view; the student never sees it.
5. Filters above the list: All, Wrong, Never taught, From prior knowledge.
6. "Show where this came from": opens the Teaching room, highlights the concept's node,
   opens its belief panel (from step 2) and scrolls the chat to traceTurnId with a brief
   highlight on that turn.
7. XP: the first exam earns +10 per correct answer. A retake earns +10 only for each point
   above the student's best previous score, so retakes can't farm XP. A misconception
   exposed only by the exam earns no XP. Show the XP gained on this screen. Put this rule in
   the student-mind rules file with a unit test.
8. Buttons: "Teach again" (back to the Teaching room with the same student, so the teacher
   can fix what went wrong) and "See coach report" (shown but disabled with "Coming next"
   until step 4 exists). A student can sit the exam again; each attempt is saved, and this
   screen shows the latest, with "Previous: 5/10" if there was one.

When done, list the files you changed and confirm the exam's gating and the AI prompts are
unchanged.
```

Checks (C):
- [ ] The score equals the number of Correct rows, and canned answers are never marked correct.
- [ ] Every wrong row that traces to a turn opens the Teaching room on the right node, with its belief panel open and the chat scrolled to that turn.
- [ ] On a fresh enzymes Jo, the temperature question is Wrong with "From prior knowledge, never corrected" and no link.
- [ ] Untaught questions show "Never taught", and no AI call is logged for them.
- [ ] A Pip question whose concept is a purple unknown word shows "Doesn't know the word".
- [ ] Expanding a row shows the answer key and the grader's reason, and the student-reply payload still has no answers (re-check `/lab` or the server log).
- [ ] The first exam gives +10 XP per correct answer. A retake with the same score gives 0 XP and one point better gives +10. Each attempt is saved, and the screen shows "Previous: N/10".
- [ ] Red appears only on Wrong chips, and the screen uses the same fonts and colours as the Teaching room.
- [ ] "Teach again" returns to the same student with the chat intact.

## Step 4: coach report

```text
Add the `coach` server function using Prompt 4 and the Coach report screen: a summary strip
(vague turns, jargon words, missed misconceptions), three lists whose items link to their
turn, and up to 3 tips. Trigger it from "End session" and from the exam screen.
```

Checks (C):
- [ ] It lists the vague demo line, any jargon and the missed misconceptions, and each links to its turn.

## Step 5: add-ons (in order; stop wherever time runs out)

5a. **Forgetting:**
```text
Make memory modes real: Goldfish and Normal decay using the strength rules; nodes fade
by opacity; the student reply prompt receives fuzzy and forgotten beliefs from studentContext so the
student hedges and re-asks. Add the time slider ("1 real minute = 1 sim-day") and a
"Skip 3 days" button that adds 3 to offset_days.
```
Checks: with Goldfish memory, a skip fades nodes, the student re-asks, and the exam says "I forget". Elephant never fades.

5b. **Mischief:**
```text
Add the Mischief toggle on Setup. Roll in code per assess call; pass "apply" to the assessor
when on and roll < 0.25.
```
Check: over about 8 accurate turns, about 2 misconceptions marked "mischief:" appear.

5c. **XP polish:** XP events and counters as in the rules.

5d. **PDF upload:** extract the text in the browser and feed it to `ingest`.

5e. **More personas:** Alex (16) and Dr Sceptic, using the voices in `llm-prompts.md`.

## Step 6: demo freeze (nothing new after this)

```text
Add a way to seed two demo students under my account: one fresh Jo on the nerve-impulses
library topic, and one Jo on the enzymes topic already taught 5 concepts, with one uncaught
misconception and Goldfish memory.
No other changes.
```

The demo now uses the nerve-impulses library topic with Jo (see `demo-material.md`).

Checks: run the 90-second script on the demo laptop, record the backup video, and confirm credits are left for at least 3 rehearsals.
