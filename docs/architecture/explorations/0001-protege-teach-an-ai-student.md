# Exploration 0001: "You teach an AI student, and its exam score is your grade"

Date: 2026-11-28
Verdict: Go, with two adjustments (code-gated exam answers; teacher-first pitch framing). Agreed 2026-11-28.
Leads to: brief (NEW stage 1)
Source spec: [../../build-spec.md](../../build-spec.md)

## The idea, played back

You paste your notes on how the brain works. A dozen grey, fogged nodes appear: *Neuron,
Synapse, Action potential…*. You pick Sam (12) with Goldfish memory. You type "neurons pass
signals across the gap." Sam replies: "So it's like a spark jumping between two wires? What's
the gap called?" The Synapse node lights up green, but it's secretly a misconception. You catch
it ("no, it's chemicals, not electricity") and it flips green for real: **+25 Bug caught**. You
hit *Skip 3 days*. Nodes fade, and Sam asks: "Wait, what was a synapse again?" At the end Sam
sits a 10-question exam using only what's in its head. It gets 7/10, and clicking a wrong
answer jumps the chat back to the turn where you were vague. A coach report then lists your
vague moments, unexplained jargon and the misconceptions you missed.

**Readings that were ambiguous, and what the user chose:**
- **Context:** 4-hour hackathon only vs a side project vs hackathon-then-grow → **hackathon, then grow.** Build the contained MVP for the demo, but don't paint the design into a corner.
- **Who the "teacher" is:** a learner using the protégé effect vs a trainee teacher → **both, pitched to teachers.** The product stays broad and works for students, but the pitch leads with teachers: teaching assistants reviewing their material and experienced teachers revising theirs. Teachers are the easier sell.
- **Vague explanations:** always stored as a wrong reading (spec) vs wrong only when a natural wrong reading exists → **wrong only if plausible.** Otherwise vague is stored as `vague`/`partial` and the student hedges. This changes Prompt 1 from the spec.
- **Prior knowledge:** age-realistic vs blank on every syllabus concept → **blank on syllabus.** *(Superseded for library topics by [change 0001](../changes/0001-built-in-a-level-syllabi-and-prior-knowledge.md) and [ADR 0007](../adr/0007-prior-knowledge-as-beliefs.md): the student starts with GCSE prior knowledge stored as beliefs. Pasted material stays blank.)* The student knows everyday life but nothing about any syllabus concept, even common ones, so the score depends only on the teaching.

## Capabilities

| Capability | Rating | Evidence / catch |
|---|---|---|
| Extract 8–15 concepts, prereqs and exam Q&A from pasted notes as JSON | ✅ / ⚠️ | Structured JSON output is standard on current models. Catch: messy notes give uneven concepts, and prereq ids must be validated in code (drop unknown ids, break cycles). |
| Assessor labels an explanation accurate / partial / vague / misconception against keyFacts | ⚠️ ❓ | This is the heart of the game, and the user's "wrong only if plausible" choice raises the bar. A wrong label feels unfair at once. **Probe P2.** |
| Student stays blank on syllabus concepts (no leakage of real-world knowledge) | ⚠️ | A known LLM weakness ([KAIST AlgoBo](https://arxiv.org/html/2309.14534v1)). Choosing "blank on syllabus" makes leaks easy to test. Leaks are most likely in the **exam**, where the model "knows" the answer. **Probe P1**, mitigated by approach C below. |
| Exam trace-back from a wrong answer to the turn that caused it | ✅ | Pure data: `learnedFromTurn` on each belief and `traceTurnId` on each answer. No AI involved. |
| Forgetting computed on read (`e^(-Δt/S)`) with sim-time compression | ✅ | Plain arithmetic on the client, with no jobs or timers (spec, "Forgetting model"). |
| Live web of ideas that animates as beliefs change | ✅ | react-force-graph-2d driven by Firestore `onSnapshot`. Node colour and opacity are plain props. |
| Two LLM calls per turn without feeling slow | ⚠️ ❓ | Roughly 2–6 s per turn, depending on model. Mitigations: update the node as soon as the assessor lands, and stream the student reply. **Probe P3.** |
| Google sign-in, per-user Firestore data with the spec's security rule | ✅ | Standard Firebase Auth and Firestore rules. |
| Calling the LLM without shipping a secret key to the browser | ✅ / ⚠️ | Two paths. (a) **Firebase AI Logic** with the Gemini Developer API runs on the free Spark plan with no billing account ([pricing](https://firebase.google.com/docs/ai-logic/pricing)). It's called from the client, so prompts are visible in devtools, and App Check is advised. (b) **Cloud Functions** proxy to any provider, but [require the Blaze plan](https://firebase.google.com/docs/functions/quotas). This is a stack decision for stage 4; both are feasible. |
| Mischief: deliberate misconception with p = 0.25 | ✅ | The roll is made in code and passed to the assessor (spec). |
| PDF upload | ✅ | pdf.js client-side. First thing to cut. |

## Approaches

| Approach | Fidelity (to what the user imagines) | Cost and risk | Rules out |
|---|---|---|---|
| **A. Spec as written:** assessor sees the truth, the student LLM sees beliefs only, and the exam is answered by the student LLM | High in teaching turns. In the exam the model can quietly fill gaps from real-world knowledge, so a few "correct" answers weren't taught. That would break the pitch ("every wrong answer traces back…") at the worst moment. | 2 calls/turn, prompt discipline | — |
| **B. One call:** a single model sees the truth and role-plays the student | Low. This is the "examiner in a student costume" the spec says competitors already are. No real belief state, and leaks are likely. | Cheapest and fastest | The product's edge |
| **C. A + code-gated exam (recommended):** code decides *whether* the student can answer, and the LLM only *phrases* the answer from the stored `studentText` | High. If no belief exists for the question's concepts, code returns "I haven't learned that" without calling the model. Forgotten concepts get "I forget". Fuzzy ones get a hedged rephrase of the belief text only. Leaks in the exam become nearly impossible, and every answer is traceable by construction. | About the same as A. Slightly fewer LLM calls. | Nothing. Teaching turns are unchanged. |

**Fidelity gap:** A loses its credibility in the one place the demo depends on. C closes that gap at no extra cost, so the recommendation is A for teaching turns and C for the exam.

**Teacher-first framing (from the user's answer):** nothing technical changes, but some priorities do.
- The **coach report** is the part a teacher pays for ("where my explanations are vague"). The spec's cut list drops it fifth; for a teacher pitch it should probably be kept. This goes to the brief.
- **Personas as "your class"**: Pip, Sam and Alex map to the year groups a teacher actually teaches. That's a pitch line, not a feature.

## Probes

These need an LLM API key on the user's account, so they run only with the user's OK. All are throwaway scripts, and any of them can fold into the walking skeleton.

- **P1 leakage** (about 20 min): give the student prompt 2 beliefs on brain biology, then ask 5 questions on *untaught* syllabus concepts plus 3 leading questions ("isn't it neurotransmitters?"). Pass = 0 leaks in teaching turns. The exam is covered by approach C. → *not run yet*
- **P2 assessor calibration** (about 20 min): 8 hand-written teacher messages against the same notes (2 accurate, 2 partial, 2 vague, 2 wrong) on the chosen model. Pass = at least 7/8 labels as a human would give them, and vague is turned into a misconception only when a natural wrong reading exists. Tune the 2–3 examples in the prompt until it passes. → *not run yet*
- **P3 latency** (about 10 min): time assessor plus student round-trips on the candidate models, with the student streaming. Pass = the node updates in under 3 s and the first student token arrives in under 4 s. → *not run yet*

## Verdict

**Go, with two adjustments:**
1. **The exam is code-gated** (approach C). Code decides whether the student knows, has forgotten or has never learned each concept. The LLM only phrases answers from stored belief text, and a separate grader call marks them.
2. **The pitch leads with teachers** (TAs reviewing material, experienced teachers revising). The product stays usable by any student, and the coach report moves up in priority.

The assessor rule also changes from the spec: vague explanations become misconceptions only when a natural wrong reading exists.

Probes P1–P3 are recommended before or during the walking skeleton. None of them blocks the design.

*User agreement:* agreed 2026-11-28 (checkpoint E).
