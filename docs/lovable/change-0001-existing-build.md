# Change 0001 for an app Lovable has already built

Use this when Lovable built the app **before** change 0001 (library topics and prior
knowledge) and **can't read this repo**. Lovable's code lives in its own repo, so every file
it needs is pasted in. Send the messages in order, one per Lovable message, and read each
reply before sending the next.

## Before message 1

Replace Lovable's Project Knowledge with the current [knowledge.md](knowledge.md), the part below
its line. It now covers library topics, Jo, prior knowledge and the new columns.

---

## Message 1: check what exists (no changes)

```text
Before we change anything: don't edit any code in this message. Answer briefly:
1. List the database tables and their columns as they are now.
2. Where does the student-mind logic live (strength, buckets, exam gating, studentContext)?
   Are there unit tests, and do they pass?
3. Show the exact prompt sent to the student-reply AI call for one turn, and list every
   field that goes into it.
4. How does the exam answer a question about a concept that was never taught? Is an AI
   call made in that case?
5. Which screens exist now (Setup, Teaching room with the web of ideas, Exam results, Coach
   report, /lab)?
```

**What to look for in the answer:**
- **Q3:** no keyFacts, source text, exam answers or commonMisconceptions anywhere in the student-reply prompt.
- **Q4:** a fixed "I haven't learned that yet", with **no** AI call.

If either is wrong, fix it **first**, before change 0001:

```text
That breaks non-negotiable rule 1 / rule 3 in the project knowledge. Fix only that:
the student-reply and exam-phrasing calls must receive only studentContext (labels and
studentText), and untaught, unknown-word or forgotten concepts must get the fixed answers
with no AI call. Show me the corrected prompt payload.
```

## Messages 2–4: the three topic files

Send each file in its own message. Paste the whole JSON from `docs/lovable/syllabi/` after
the line.

```text
Save the JSON below exactly as written as a static data file in the app (for example
src/data/syllabi/aqa-nerve-impulses.json). Don't change, reformat or rewrite its content,
and don't build anything else yet. Reply only with the path you saved it to.

<paste aqa-nerve-impulses.json here>
```

Then do the same for `aqa-enzymes.json` and `aqa-membranes-transport.json`.

## Message 5: the change

```text
Now add built-in syllabus topics and student prior knowledge to the existing app, following
the updated project knowledge ("Words", "Student mind rules", "Data model", "Screens").
Use the three topic JSON files you just saved exactly as written. Change only what's listed:

1. Database: add beliefs.source ('prior' | 'taught', default 'taught'; existing rows become
   'taught'), and nullable syllabi.library_id, syllabi.board, syllabi.spec_ref. Allow persona
   'jo'. Keep all row-level-security policies exactly as they are. Show me the migration.
2. Setup: lead with three topic cards (title, "AQA A-level Biology", specRef). Choosing one
   copies the topic into a new syllabi row for this user (no extraction call) and creates the
   student "Jo" (persona jo). Keep the current paste flow as a smaller "Use my own material"
   link, still with Pip/Sam.
3. Prior knowledge: when a student is created on a library topic, insert one belief per
   priorKnowledge entry: source 'prior', learned_from_turn_id null, stability Infinity.
   Concepts with "prior": true are prior (GCSE) concepts.
4. Student-mind rules file (add unit tests): prior beliefs are excluded from the
   "uncovered" %; studentContext returns prior beliefs as a separate "prior" list with
   labels and studentText only (still never keyFacts); a trace to a prior belief returns
   no turn id and marks it as prior.
5. Assessor prompt: in CURRENT BELIEFS add the source column, so each line is
   "conceptId | source (prior/taught) | studentText | quality | misconceptionNote | caught",
   and add this rule after rule 8:
   "9. Prior beliefs (source = prior) are what the student already knew from earlier study.
   They can be corrected like any misconception (rule 5). An explanation that only repeats a
   prior belief's level of detail for an A-level concept is partial, not accurate."
6. Student-reply prompt: after the "YOU KNOW" list add
   "YOU ALREADY KNEW BEFORE THIS TOPIC (from earlier study, e.g. GCSE):" followed by the
   prior beliefs as "label: studentText". At the end of the "Ask ONE question" instruction
   add: "You may connect new ideas to what you already knew ('at GCSE we learned...'),
   including any mistakes in it."
7. Persona Jo: voice = "You're in Year 12 and did GCSE Biology last year. You're keen and
   like exam-style examples, but you lean on what you remember from GCSE, sometimes wrongly."
   Jargon rule for the assessor = "GCSE-level words are fine. A new A-level term is
   unknown-word until it's defined once."
8. Web of ideas (if it exists): prior concepts start lit in their belief colour with a small
   "GCSE" badge; a prior misconception displays green until caught, like any misconception.
9. Exam results (if it exists): when a wrong answer traces to a prior belief, show "From
   prior knowledge, never corrected" instead of the turn link.

Don't change anything else. When done, list every file and table you changed.
```

## Message 6: if something is missing

If Lovable says part 8 or 9 doesn't exist yet, that part comes with step 2 or step 3 of
[build-prompts.md](build-prompts.md). Carry on from there. Those prompts already assume
prior knowledge, because the knowledge file has it.

## Checks after message 5 (person C)

- [ ] Three topic cards appear. "Nerve impulses" creates Jo with 4 lit GCSE nodes, and the reveal toggle shows one hidden misconception.
- [ ] Ask Jo "What do you already know about nerve impulses?". She answers from the GCSE beliefs only, including "electricity in a wire", and gives no A-level facts.
- [ ] Teach "an impulse isn't a current of electrons, it's a wave of depolarisation where sodium ions rush in". The GCSE node flips, with +25.
- [ ] On a fresh enzymes Jo, the exam's temperature question is wrong and says "From prior knowledge, never corrected".
- [ ] The "uncovered" ring starts at 0%.
- [ ] Old students and the paste flow still work.
- [ ] Repeat message 1's Q3. The student-reply payload still has no keyFacts.

## Sample lesson notes

There's nothing to build for these. In the demo, paste
[sample-lesson-notes-nerve-impulses.md](sample-lesson-notes-nerve-impulses.md) (the part below
its line) into "Use my own material".
