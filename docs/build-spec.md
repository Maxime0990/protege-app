# Protégé — Build Spec

Nov 28, 2026 · @Maxime

## Concept

**Protégé: you teach an AI student, and its exam score is your grade.** The student knows only what you have taught it. That knowledge is stored as a web of ideas that fades, gets muddled and has to be corrected.

- **Why it works:** the protégé effect. In Betty's Brain studies, students worked harder learning for a teachable agent than for themselves, most of all lower achievers ([Stanford](https://purl.stanford.edu/zm369yx3532)).
- **What exists:** several "Feynman AI" apps score your explanation and stop. The AI acts as an examiner in a student costume, with no persistent student.
- **Our edge:** the student's brain is a database. Its beliefs are stored and can be inspected, they decay over time and can be wrong. It sits an exam answering only from those beliefs, and every wrong answer traces back to the moment you taught it badly.
- **Known pitfall we solve:** LLMs make poor tutees because they already know everything ([KAIST, AlgoBo](https://arxiv.org/html/2309.14534v1)). Our student never sees the source document, only its own belief graph.

## User flow

Setup is one screen and three choices. Everything else happens in the teaching room.

1. **Sign in** with Google.
2. **Add material:** upload a .txt, .md or PDF, or paste text. The app extracts 8–15 concepts and their prerequisites, then shows the syllabus as a fogged-over web.
3. **Pick a student:** choose a persona (age level), a memory mode (forgetfulness) and a session type (dynamic or contained). Optionally turn on Mischief.
4. **Teach:** chat (voice is a stretch goal). The student restates what it understood in its own words, asks questions and re-asks things it has forgotten. The web of ideas updates live beside the chat.
5. **Exam:** the student answers syllabus questions using only its beliefs. You get a score, and each wrong answer links to the turn that caused it.
6. **Coach report:** your vague moments, unexplained jargon and uncaught misconceptions. This is saved to your teacher profile and shapes the next session.

## Knowledge representation: two graphs

The core idea is two overlaid graphs. The **syllabus graph** is the ground truth, extracted from your documents. The **belief graph** is what the student thinks, in its own words. The gap between them is the game.

**Syllabus concept** (one per node, made once at upload):

| Field | Example |
| --- | --- |
| id, label | `synapse`, "Synapse" |
| keyFacts | "Gap between neurons; signal crosses chemically via neurotransmitters" |
| prereqs | `["neuron", "action-potential"]` |
| examQuestions | 1–2 Q&A pairs drawn from the source |

**Student belief** (one per concept the student has heard about):

| Field | Meaning |
| --- | --- |
| studentText | What it believes, in persona voice: "neurons text each other across a tiny gap" |
| quality | `accurate` · `partial` · `vague` · `misconception` · `unknown-word` |
| misconception | `{ note, caught: false }`: the hidden error, if any |
| stability, lastReinforcedAt | Drives forgetting (see Forgetting model) |
| timesTaught, learnedFromTurn | Trace-back for the exam |
| links | Student-made edges: `{ to, relation: "causes", correct: false }` |

**How the web renders** (react-force-graph-2d):

- **Fog:** syllabus nodes not taught yet are grey outlines. Teaching uncovers them.
- **Colour = quality:** green accurate, amber partial or vague, purple unknown word. Misconceptions look green until caught or exposed by the exam; a toggle reveals them in easy mode.
- **Opacity = memory strength:** nodes visibly fade as the student forgets.
- **Edges:** syllabus prerequisites as faint lines, the student's own links as solid ones. A wrong link is a misconception too.

## Modes

Modes are prompt snippets plus a few numbers, assembled per turn. These are the "skills" a stateless model gets from your database.

**Personas (age level)**

| Persona | Voice and behaviour | Jargon rule | Concepts per turn |
| --- | --- | --- | --- |
| Pip, 6 | Short sentences, "but why?", needs analogies | Any jargon becomes an `unknown-word` node and is re-asked | 1 |
| Sam, 12 | Curious, mixes ideas up, likes examples | Asks for a definition once, then uses the word | 1–2 |
| Alex, 16 | Wants mechanisms, asks "what if" edge cases | Accepts jargon if it was defined earlier | 2–3 |
| Dr Sceptic | Pushes back and demands evidence (the "Challenger" role) | Fine | 3+ |

**Memory modes** (base stability S₀ in sim-days; see Forgetting model)

| Mode | S₀ | Feel |
| --- | --- | --- |
| Goldfish | 0.5 | Forgets within a sim-day and re-asks constantly. Drills fundamentals |
| Normal | 2 | Human-ish spaced repetition |
| Elephant | ∞ | Never forgets. Good for first teach-through or contained sessions |

**Mischief** (toggle): with probability p = 0.25 per accurate explanation, the student stores a classic misconception for its age level instead. Catching it earns bonus XP.

**Session types**

- **Dynamic (campaign):** one persistent student across days. Forgetting runs on real time (or demo-compressed time). It opens each session by probing faded concepts and your known weak spots.
- **Contained (one-shot):** a fresh student, Elephant memory or fast in-session decay, ending in an exam. Nothing carries over except your teacher stats. Build this first because it's the simplest demo.

## Forgetting model

Strength is calculated whenever it's read, never stored. That means no background jobs, timers or Cloud Scheduler.

```latex
\text{strength} = e^{-\Delta t \,/\, S}
```

- Δt = sim-days since `lastReinforcedAt`. S = the belief's `stability`, starting at the mode's S₀.
- **Reinforcement:** each time the teacher re-explains or the student uses the concept correctly, S ×= 2 and `lastReinforcedAt` = now. This is spaced repetition for free.
- **Thresholds:** above 0.5 the student is confident. From 0.2 to 0.5 it's **fuzzy**: it hedges ("I think it was… something about chemicals?"). Below 0.2 it's **forgotten**: the student re-asks, and in the exam it answers "I forget".
- **Demo time compression:** a slider sets 1 real minute = 1 sim-day, plus a "skip ahead 3 days" button, so judges can watch nodes fade and the student re-ask within seconds.
- **Contained sessions:** use Elephant, or count Δt in turns instead of days (for example S₀ = 6 turns).

## Misconceptions

Misconceptions come from three sources. They always surface the same way: the student says its belief back in its own words, and you have to notice.

1. **Your vagueness:** the assessor marks an explanation `vague` against the source facts and writes the most natural *wrong* reading a student of that age would take away. Example: "signals jump between neurons" becomes "electricity jumps across the gap like a spark".
2. **Your errors:** the assessor marks it `misconception` and the student faithfully stores the wrong fact.
3. **Mischief mode:** a deliberate garble of a correct explanation, using a classic misconception list for the topic.

**Surfacing:** the student's reply always starts with a teach-back line ("So… neurons are like phones texting each other?"). Its end-of-session recap and the exam also expose stored errors.

**Correcting:** when the teacher fixes it, the assessor returns `corrects: conceptId`. The node flips to green with a little animation, `misconception.caught = true`, and you earn +XP "Bug caught". If an error is caught only in the exam, you get no XP, and the coach report lists it.

## Gamification

The exam is the core mechanic. Everything else is light polish to add if time allows.

- **Exam with trace-back:** 8–10 syllabus questions. The student answers each one from its beliefs only (fuzzy ones are hedged, forgotten ones get "I forget"). A grader call marks the answers. Clicking a wrong answer highlights the node and scrolls the chat to `learnedFromTurn`.
- **Fog of war:** the percentage of the syllabus uncovered, shown as a progress ring.
- **Brain health:** average strength across the beliefs, shown as a bar that drains as the student forgets.
- **XP:** +10 per new accurate concept, +25 per misconception caught, +5 per re-teach of a faded concept, plus the exam score × 10.
- **Badges** (stretch): Bug Squasher (5 catches), Crystal Clear (a session with no vague turns), Jargon-Free (Pip learned it all with no unknown words).
- **Student level-up** (stretch): Pip graduates to Sam when the exam score is 80% or higher.

## Turn pipeline and prompts

Each teacher message runs two separate LLM calls. Keeping them separate is what stops the student from "already knowing" the topic.

&#91;embedded content: one teaching turn · 2 LLM calls\]

The assessor is the only call that sees the source. The student is prompted from Firestore beliefs alone, so its mistakes are real and can be traced.

**Implementation notes**

- Roll Mischief's random number in code and pass it in. Don't ask the LLM to be random.
- Use structured JSON output for the assessor. Use a fast model for the student to keep latency low.
- Strength is computed client-side before the student call, which buckets beliefs into confident, fuzzy and forgotten.

**Prompt 0: concept extraction** (once, at upload)

```text
Build a syllabus graph from this study material.
Return JSON: {concepts:[{id, label, keyFacts:[], prereqs:[ids]}],
              examQuestions:[{id, conceptIds:[], question, answer}]}
Rules: 8-15 concepts. keyFacts only from the text. prereqs only from this list.
1-2 exam questions per concept, answerable from keyFacts alone.
MATERIAL: {{text}}
```

**Prompt 1: assessor** (per turn, sees ground truth)

```text
You grade a teacher's explanation for an AI student aged {{age}}.
You see the ground truth; the student never does.
SYLLABUS FACTS: {{concepts + keyFacts}}
CURRENT BELIEFS: {{id, studentText, quality}}
TEACHER SAID: {{message}}
MISCHIEF: {{on|off}}  ROLL: {{0-1 from code}}
For each concept the message touches return JSON:
{updates:[{conceptId, studentText, quality, misconceptionNote?, reinforce}],
 corrects:[conceptId], newLinks:[{from, to, relation, correct}],
 unexplainedJargon:[word]}
studentText = what a {{age}}-year-old would take away, in their words.
quality: accurate | partial | vague | misconception | unknown-word.
If vague: store the most natural WRONG reading and explain it in misconceptionNote.
If MISCHIEF is on and ROLL < 0.25: replace one accurate belief with a classic misconception.
```

**Prompt 2: student** (per turn, beliefs only)

```text
You are {{name}}, aged {{age}}. {{persona snippet}}
You know only everyday things a {{age}}-year-old knows, plus these beliefs:
CONFIDENT: {{strength > 0.5}}
FUZZY (hedge when you use these): {{0.2-0.5}}
FORGOTTEN (you know you learned it but cannot recall it): {{labels < 0.2}}
Never use facts outside this list. If asked about something else, say you haven't learned it.
Reply in 3 sentences or fewer:
1. Teach-back: what you just understood, using your stored studentText, mistakes included.
2. One question. Priority: unknown word > forgotten concept >
   teacher weak spot {{teacherProfile.weakConcepts}} > next prerequisite {{frontier}}.
```

**Prompt 3: exam.** Use the student prompt plus "Answer using only your beliefs: {{question}}". Then a grader call compares the answer to the answer key and returns `{correct, conceptId}`.

**Prompt 4: coach report** (end of session). Feed in the session turns and assessor outputs. It returns the vague moments, unexplained jargon, uncaught misconceptions and updated `weakConcepts`, which are written to `teacherProfile`.

## Architecture and Firestore schema

The stack is React + Vite on Firebase. Firebase covers Auth (Google sign-in) and Firestore. Cloud Functions proxy the LLM calls so the API key never reaches the browser.

| Layer | Choice | Note |
| --- | --- | --- |
| Frontend | React + Vite + Tailwind | Two-pane teaching room: chat left, web of ideas right |
| Graph | react-force-graph-2d | Node colour, opacity and size are driven straight from beliefs |
| Auth | Firebase Auth, Google only | No password flows |
| Data | Firestore | Live `onSnapshot` on beliefs, so the graph animates as the assessor writes |
| LLM | Cloud Functions (needs the Blaze plan, so switch early) or Firebase AI Logic with Gemini | Model-agnostic prompts |
| PDF | pdf.js client-side, or paste text | Cut this first if time is short |

```text
users/{uid}
  displayName, createdAt
  teacherProfile: { weakConcepts[], vagueRate, jargonCount, sessionsTaught }

users/{uid}/syllabi/{syllabusId}
  title, sourceText, concepts[{id, label, keyFacts[], prereqs[]}],
  examQuestions[{id, conceptIds[], question, answer}]

users/{uid}/students/{studentId}
  name, persona, memoryMode, sessionType, mischief, syllabusId,
  xp, level, simClock { realMsPerSimDay, offsetDays }

users/{uid}/students/{studentId}/beliefs/{conceptId}
  studentText, quality, misconception { note, caught },
  stability, lastReinforcedAt, timesTaught, learnedFromTurn,
  links[{ to, relation, correct }]

users/{uid}/students/{studentId}/sessions/{sessionId}/turns/{turnId}
  role, text, assessorOutput, createdAt

users/{uid}/students/{studentId}/exams/{examId}
  score, answers[{ qId, studentAnswer, correct, conceptId, traceTurnId }]
```

**Security rule** (ask your coding tool for exactly this): `match /users/{uid}/{document=**} { allow read, write: if request.auth.uid == uid; }`

## 4-hour build plan

Build a contained-session MVP by 2:00. Every later block is optional, so it can be dropped without breaking the demo.

1. **0:00–0:20 Scaffold:** Vite + React, Firebase Auth (Google), Firestore rules, and one Cloud Function that echoes an LLM call.
2. **0:20–0:50 Ingestion:** paste text, run Prompt 0, save the syllabus, and list the concepts.
3. **0:50–2:00 Core loop (MVP):** the chat UI, assessor and student calls, beliefs written to Firestore, and a persona picker (Sam and Pip only).
4. **2:00–2:30 Web of ideas:** react-force-graph with fog, quality colours and live `onSnapshot`.
5. **2:30–3:05 Exam:** questions, answers from beliefs only, a grader call, a score, and click-through to the turn that caused a wrong answer.
6. **3:05–3:30 Forgetting:** strength on read, the time-compression slider, fading nodes and re-asking. Add Mischief if there's time.
7. **3:30–4:00 Polish and demo prep:** XP, two pre-seeded demo students, and a recorded backup video.

**Cut list, in this order:** badges and level-up, then PDF upload (paste text instead), then dynamic sessions (keep contained only), then Mischief, then the coach report. Never cut the exam: it is the pitch.

## Demo script (90 seconds)

1. Paste brain-biology notes. The fogged web appears with 12 concepts.
2. Choose Sam, age 12, Goldfish memory. Teach vaguely: "neurons pass signals across the gap".
3. Sam replies: "So it's like a spark jumping between wires?" Correct him, and the node flips green with **+25 Bug caught**.
4. Hit **Skip 3 days**. Nodes fade, and Sam asks: "Wait, what was a synapse again?"
5. Run the exam: **7/10**. Click a wrong answer and it jumps to the turn where you were vague.
6. Close on the protégé effect: students try harder when teaching someone else, and now that someone never gets tired.

## Risks

| Risk | Mitigation |
| --- | --- |
| Student leaks real-world knowledge | Strict beliefs-only prompt, "say you haven't learned it", a fast small model, and a test with off-syllabus questions |
| Two LLM calls per turn feel slow | Show the assessor result (the node update) as soon as it lands, and stream the student reply |
| Assessor misjudges vague vs accurate | Pass only the touched concepts' keyFacts, and give 2–3 examples in the prompt |
| Demo forgetting is too slow to see | Time-compression slider and the skip-ahead button |
| Blaze plan or billing setup stalls you | Switch plans in the first 10 minutes, or use Firebase AI Logic with Gemini |
