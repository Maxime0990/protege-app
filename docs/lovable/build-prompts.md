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

*Updated 2026-11-28 for builds that already have change 0001 and steps 2–3. Short version to
send: "Read docs/lovable/build-prompts.md and do Step 4 exactly as written. Don't start Step 5."*

```text
Build Step 4, the coach report, on top of what exists now. Don't change the other AI
prompts, the exam gating or the existing screens except where this step says so.

1. Server function `coach` {sessionId}: use Prompt 4 from docs/lovable/llm-prompts.md
   verbatim (the version with SYLLABUS and the source column). The coach may see keyFacts
   (rule 1 allows it); it runs server-side through the llm module like every other call.
2. Validate the coach output against its schema, then check every turnId and conceptId
   against the database: drop any item whose ids don't exist (never show a made-up turn).
   A missed misconception from prior knowledge has turnId null and source "prior".
3. Save the result on teaching_sessions.coach_report with the number of turns it covered.
   When the screen opens: if there's no report, or there are new turns since it was made,
   generate it again; otherwise show the saved one (no extra AI call).
4. Triggers: "End session" in the Teaching room sets ended_at and opens the report; enable
   the "See coach report" button on the Exam results screen (it was disabled in step 3).
5. Coach report screen. No Stitch export: reuse the tokens, fonts and card style from
   design/code.html. No red on this screen (red is only for wrong exam answers).
   - Header: "Your coach report – {topic} with {student name}".
   - Summary strip with three numbers: vague moments, unexplained jargon, missed
     misconceptions; plus the coach's 2-sentence summary.
   - Card "Vague moments": the teacher's quote and what the student took away, each with
     "Turn N →".
   - Card "Unexplained jargon": purple word chips, each with "Turn N →".
   - Card "Misconceptions you missed": what the student believed, the truth, the exam
     question it cost (if any), and "Turn N →" or, for prior knowledge, a GCSE tag with
     "From prior knowledge, never corrected".
   - Up to 3 tips.
   - Buttons: "Teach again" (back to the same student) and, if no exam yet, "Take the exam".
6. "Turn N →" opens the Teaching room scrolled to that turn with a brief highlight, and opens
   the concept's belief panel when the item has a conceptId.
7. Empty states: if the session has fewer than 2 teacher turns, show "Teach a bit more to
   get a report" instead of calling the AI.

When done, list the files you changed and confirm the other AI prompts and the exam gating
are unchanged.
```

Checks (C):
- [ ] After the demo's vague synapse line and no correction, the report lists it under vague moments and missed misconceptions, each with a working "Turn N →".
- [ ] A Jo who never had "electricity in a wire" corrected shows it as a missed misconception with a GCSE tag and no turn link.
- [ ] Undefined A-level words appear as purple chips with their first turn.
- [ ] Reopening the report with no new turns makes no AI call. After one more turn it regenerates.
- [ ] No item points at a turn that doesn't exist. Check two links by hand.
- [ ] Fewer than 2 teacher turns shows the empty state and makes no AI call.
- [ ] "See coach report" now works from the exam screen, and "End session" opens the report.
- [ ] The student-reply payload still has no keyFacts (re-check `/lab` or the server log).

## Step 5: add-ons (in order; stop wherever time runs out)

*Updated 2026-11-28. Send each one separately: "Read docs/lovable/build-prompts.md and do
Step 5a exactly as written." (then 5b, and so on). Tick its checks before the next.*

### 5a. Forgetting (recommended: it's demo step 4)

```text
Build Step 5a, forgetting, on top of what exists now. Use the strength, simNow, bucket and
reinforce rules already in the student-mind rules file; add unit tests for anything new.

1. Setup: add a memory-mode control (Goldfish / Normal / Elephant) with one-line
   descriptions, default Normal. It sets the student's stability S0 for new taught beliefs
   (0.5 / 2 / Infinity sim-days). Prior (GCSE) beliefs always stay at stability Infinity:
   they never fade in this version.
2. Time: by default 1 sim-day = 1 real day (real_ms_per_sim_day = 86,400,000). In the
   Teaching room header, add a compact slider "Demo speed" with Off (real time) and
   "1 real minute = 1 sim-day", saved on the student. Show the student's current sim-day.
3. Un-hide "Skip 3 days" (hidden in step 2): it adds 3 to the student's offset_days.
   Right after a skip, run one student reply with no teacher message, so the student
   immediately re-asks about a forgotten or fuzzy concept (the existing priority: unknown
   word > forgotten > frontier). Save it as a normal student turn.
4. Web of ideas: recompute strength every few seconds and after a skip; node opacity
   follows strength and fades smoothly. The belief panel shows "Fuzzy" or "Forgotten" when
   that's the bucket. The "Brain health" bar drains accordingly.
5. Re-teaching: when the assessor reinforces a concept that was fuzzy or forgotten, apply
   reinforce (stability x 2, last_reinforced_sim = now) and add +5 XP.
6. Student reply and exam already use the buckets: make sure fuzzy beliefs are hedged and
   forgotten ones give "I learned that, but I forget." in the exam, with no AI call.

Don't change the AI prompt texts. When done, list the files you changed.
```

Checks (C):
- [ ] A Goldfish Jo, after *Skip 3 days*, shows faded A-level nodes, while the GCSE nodes stay solid.
- [ ] Right after the skip, Jo re-asks, for example "Wait, what was depolarisation again?", without you typing anything.
- [ ] Re-teaching a faded concept restores its opacity and gives +5 XP.
- [ ] The exam answers forgotten concepts with "I learned that, but I forget." and makes no AI call for them.
- [ ] Elephant never fades. With Demo speed off, nothing visibly fades during a session.
- [ ] The unit tests pass, including "prior beliefs never decay".

### 5b. Mischief (optional)

```text
Build Step 5b, Mischief. Add a "Mischief" toggle on Setup ("the student sometimes
misunderstands on purpose"), saved on the student. On each assess call, roll a random number
in code (never ask the AI); when Mischief is on and the roll is below 0.25, pass "apply" to
the assessor (rule 8 of Prompt 1 already handles it). In the belief panel and with the reveal
toggle on, show a small "mischief" tag on misconceptions whose note starts with "mischief:".
Catching one gives the usual +25. Add a unit test for the roll with an injected random
function. Don't change the prompt texts.
```

Checks (C):
- [ ] With Mischief on, over about 8 accurate explanations roughly 2 hidden misconceptions tagged "mischief" appear, and catching one gives +25.
- [ ] With Mischief off, none appear.

### 5c. XP check (quick)

```text
Do Step 5c: check that every XP rule in the project knowledge is implemented exactly once
and fix only discrepancies: +10 new accurate concept, +25 misconception caught while
teaching (prior ones too), +5 re-teaching a fuzzy or forgotten concept, exam XP only on the
first attempt or above the best previous score, nothing for errors exposed only by the exam.
Show a small "+N" float in the header whenever XP changes. List what you changed.
```

Check: one scripted session (a new concept, a catch, a re-teach after a skip, an exam) adds up to the expected total.

### 5d. PDF upload (optional)

```text
Do Step 5d: in "Use my own material", add "Upload a PDF". Extract the text in the browser
(e.g. pdf.js), show it in the paste box so the teacher can trim it, then use the existing
ingest flow. Limit to about 20 pages or 40,000 characters with a clear message beyond that,
and say "This PDF has no selectable text" for scanned PDFs. Don't store the PDF file itself.
```

Check: a text PDF of the sample lesson notes gives the same concepts as pasting them.

### 5e. More personas (optional)

```text
Do Step 5e: add the Alex (16) and Dr Sceptic personas, using the voice and jargon rules in
docs/lovable/llm-prompts.md. Offer them in Setup for both flows: library topics still insert
the topic's GCSE prior knowledge whatever the persona; pasted material still starts blank.
Jo stays the default for library topics.
```

Check: Dr Sceptic pushes back and asks for a reason at least once in 3 turns, and still uses only its beliefs.

## Step 6: demo freeze (nothing new after this)

*Updated 2026-11-28. Short version to send: "Read docs/lovable/build-prompts.md and do Step 6
exactly as written."*

```text
Do Step 6, demo prep. No new features after this.

1. On the hidden /lab page, add "Seed demo students" (only for the signed-in user, using the
   normal inserts so row-level security applies):
   - "Demo 1 – fresh": Jo on the nerve-impulses library topic, Goldfish memory, Demo speed
     "1 real minute = 1 sim-day", no turns yet (GCSE prior beliefs only).
   - "Demo 2 – mid-way": Jo on the enzymes library topic, Goldfish memory, taught with the
     5 teacher messages in docs/lovable/demo-material.md ("Demo 2 seed script"), sent through
     the normal assess and student-reply flow once. Then save a snapshot of that student's
     beliefs, session and turns.
2. Add "Reset demo students": deletes only those two seeded students (and their beliefs,
   sessions, turns and exams) and recreates them. Demo 2 is restored from the saved snapshot,
   so a reset makes no AI calls and every rehearsal starts the same.
3. Name them clearly in the student list so they're easy to find during the demo.
4. Change nothing else.
```

Then, without Lovable:
- [ ] Rehearse the 90-second script in [demo-material.md](demo-material.md) on the demo laptop and the venue network, three times, resetting the demo students each time.
- [ ] Record the backup video of a full run.
- [ ] Check the credit balance: enough for at least 3 more rehearsals plus the live demo, and auto top-up on.
- [ ] Final safety check: the student-reply payload has no keyFacts, and the two-account access check still passes.
