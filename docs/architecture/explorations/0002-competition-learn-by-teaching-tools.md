# Exploration 0002: "What gaps exist in tools where an AI acts as the student, especially teacher-oriented ones?"

Date: 2026-11-28
Verdict: Go. The gap is confirmed; sharpen the positioning and add one probe (P4). Agreed 2026-11-28.
Leads to: brief (NEW stage 1), together with [0001](0001-protege-teach-an-ai-student.md)
Method: a desk search (~10 web searches, 2026-11-28) of app stores, Product Hunt, arXiv, ACL/NeurIPS, and vendor and university pages. No competitor was used hands-on. See "Limits of this research".

## The question, played back

Before pitching Protégé to teachers, you want to know who already does "the AI is the student,
you explain, and you learn by teaching", and where those tools fall short. You care most about
tools a teaching assistant or an experienced teacher would use to rehearse or review material,
because that's where you'll sell it. The useful output is a list of gaps Protégé can fill, plus
the places where competitors are ahead and Protégé shouldn't try to compete.

## The landscape: five groups

| Group | Examples | What it does | Who it's for |
|---|---|---|---|
| **1. "Feynman" explain-to-learn apps** | Feynman AI – Study & Learn, FeynmanStudy, Feynman AI: Explain to Learn (≈$9.99/mo), Feynman Apprentice, TeachBack (in development) | You explain a topic, and the AI asks follow-ups, scores your clarity and flags gaps. Some add quizzes and flashcards. | Students and self-learners |
| **2. Research teachable agents** | Betty's Brain (Vanderbilt), AlgoBo/TeachYou (KAIST), Teach2Learn (UC Merced, N=87), MatlabTutee, "unlearning" novice tutees (arXiv 2603.26142) | You teach an agent with a real or simulated knowledge state, and it answers or quizzes from that state | Students in one fixed domain (science, algorithms, CS1) |
| **3. Teacher-training simulations** | Mursion / TeachLivE (80+ universities), GPTeach (Stanford, 800+ novice teachers), Purdue GLOW (266 graduate TAs), EducaSim (Stanford), ETS simulated student, BranchED AuthenTECH | You rehearse classroom or office-hour interactions with avatar or LLM students (Confused, Passive, Aggressive, Distressed) and get rubric feedback | Trainee teachers and TAs |
| **4. AI teacher assistants** | Khanmigo for Teachers (25+ tools: lesson plans, rubrics, exit tickets, IEP assistant) | Generates prep materials. No student simulation beyond a "student mode" preview. | Working teachers |
| **5. Tutor-testing tools** | TeachTune (KAIST) | Teachers configure simulated students to test *AI tutors* against them | Designers of AI tutors |

## What each group gets wrong (the gaps)

| # | Gap | Who has it | Evidence | What Protégé does instead |
|---|---|---|---|---|
| **G1** | **No measurable outcome tied to the content.** Feynman apps grade you with an all-knowing judge ("clarity score"). Teacher sims grade *how you handle a student* (rubrics on talk moves and tone), not *what the student ends up believing*. | 1, 3 | App store listings for group 1. GLOW reports rubric pass rates (51% first attempt), and EducaSim and GPTeach focus on interaction practice. | **The exam.** The score is what the student actually walks away believing, and each wrong answer traces back to a turn. |
| **G2** | **Prompt-only students leak knowledge and drop misconceptions when told the answer.** | 1, most of 3 | Unlearning paper: "prompt-based role assignment does not alter the model's underlying pre-trained knowledge" (2603.26142). NeurIPS 2026: simulators drop assigned misconceptions after corrective feedback, called "sycophantic problem solving" (2605.12748). AlgoBo: an expert tutee discourages teaching (2309.14534). | **An external belief graph.** The student's knowledge lives in the database and the LLM only phrases it. A misconception flips only when the assessor marks it corrected, and the exam is code-gated ([0001](0001-protege-teach-an-ai-student.md), approach C). |
| **G3** | **Fixed domains.** Research teachable agents are built for one subject (middle-school science, algorithms, CS1, MATLAB). | 2 | Betty's Brain, AlgoBo, Teach2Learn and MatlabTutee papers | **Your own material.** The syllabus graph is extracted from whatever you paste. |
| **G4** | **Explicit student state is either manual or hidden.** Betty's Brain has a real concept map that the agent reasons over, but students build it by drag and drop, and it isn't LLM-based or clearly available today. AdaTutor tracks mastered, unmastered and misconceived states, but inside a tutor, not one you teach. | 2 | Betty's Brain papers. AdaTutor (2610.34659). | **The web of ideas.** The graph is built automatically from your explanations, and you can see it live. |
| **G5** | **No forgetting.** None of the tools found models a student forgetting between sessions or re-asking. Researchers note this is only starting to be modelled. | All | Findings ACL 2026 (2026.findings-acl.1807) mentions early work on memory limits, and no forgetting benchmark was found | **Decay and re-asking**, plus Skip-3-days in the demo |
| **G6** | **High cost and scheduling for realistic practice.** Mursion and TeachLivE need a human interactor, and reviews name cost and scheduling as the main barriers. | 3 (mixed reality) | CITE Journal scoping review, Brookings | **Solo and on-demand**, with no human in the loop |
| **G7** | **Nothing for teachers refreshing their own subject knowledge.** Teacher tools focus on lesson prep (Khanmigo) or interaction skills (sims). No commercial product was found where a teacher rehearses *explaining the content* to a simulated class of a chosen age. | 3, 4 | Searches for TA, teacher and subject-review tools returned only research prototypes | **The teacher pitch:** "Rehearse explaining it to the age group you teach, before you're in front of them" |

## Where competitors are ahead (don't fight them here)

- **Classroom dynamics:** group sims (EducaSim, GPTeach, Mursion) handle several students, behaviour and emotional personas. Protégé is one student and one concept web. Call this a **non-goal**; "Explanation rehearsal, not classroom management" is a clean line.
- **Validated personas and deployments:** GLOW tuned its personas with experienced TAs, and GPTeach and EducaSim have deployments with hundreds to thousands of users. Protégé's personas are unvalidated. That's fine for a hackathon, but say so.
- **Cheap, polished consumer apps:** group 1 is crowded and cheap. Protégé's difference has to be *visible in 10 seconds*: the web of ideas and the exam trace-back, not a better chat.
- **Efficacy evidence:** for all LLM tutees it's early (pilots and posters). Protégé can lean on the older Betty's Brain studies for the protégé effect, but shouldn't claim more than that.

## Approaches to positioning

| Positioning | Fidelity to your goal (sell to teachers, stay broad) | Cost and risk | Rules out |
|---|---|---|---|
| **A. "A better Feynman app"** | Low. This puts you in the most crowded group, and teachers aren't its buyers. | Easy to explain, hard to stand out | — |
| **B. "Teacher-training sim"** | Partial. It's the market teachers already know, but you'd be judged on classroom realism you don't model. | Invites comparison with Mursion and GPTeach on their strengths | — |
| **C. "Explanation rehearsal with proof" (recommended)** | High. Teachers and TAs rehearse *content* for the age group they teach, and the exam proves what landed. The same app works for students who learn by teaching. | Needs the exam and trace-back to work flawlessly in the demo (already in the plan) | Classroom-management features (a non-goal) |

**Pitch line (draft):** *Teacher sims train how you handle a class. Feynman apps grade you with
a judge who already knows the answer. Protégé shows you what a 12-year-old actually walks away
believing, and its exam proves it.*

## Probes

- **P4 assessor sycophancy (new, about 15 min, with P2):** the research above (2605.12748) shows LLMs drop a misconception as soon as they're corrected. Protégé moves that risk from the student to the assessor's `corrects` output. Test: give 4 "corrections" to a stored misconception (2 real fixes, 1 vague "no, that's wrong", 1 wrong fix). Pass = only the 2 real fixes return `corrects`. → *not run yet*
- **Hands-on competitor check (optional, about 15 min, on your device):** try 2 of the group 1 apps with the same brain-biology paragraph you'll use in the demo. Note whether any of them keeps state, misreads you, or forgets. → *not run yet*

## Limits of this research

- It's a desk search, mostly from app store marketing and academic preprints. No competitor was tried hands-on.
- Betty's Brain's current availability couldn't be confirmed.
- Products in other languages and markets, and very new launches, may be missing.
- "No forgetting" (G5) and "no subject-review tool for teachers" (G7) are absences of evidence from about 10 searches, not proof.

## Verdict

**Go.** The core idea exists in many forms, but no tool found combines all of these:
- an outcome measured by what the student believes (G1)
- a student that can't leak knowledge or drop a misconception (G2)
- the teacher's own material (G3)
- a visible, automatic knowledge state (G4)
- forgetting (G5)

For teachers specifically, nothing found lets them rehearse explaining the *content* to a chosen age group (G7).

Adjustments for the brief:
1. **Position as "explanation rehearsal with proof"** (C). Classroom management is an explicit non-goal.
2. **Add probe P4** (assessor sycophancy) next to P2.
3. **Make the difference visible in 10 seconds** in the demo: open on the web of ideas, close on the trace-back.

*User agreement:* agreed 2026-11-28 (checkpoint E).

## Sources

Group 1: [Feynman AI – Study & Learn](https://apps.apple.com/us/app/id6740183798) · [FeynmanStudy](https://apps.apple.com/us/app/feynmanstudy/id6753349250) · [Feynman AI: Explain to Learn](https://apps.apple.com/us/app/-/id6738237030) · [Feynman Apprentice](https://www.producthunt.com/products/feynman-apprentice-feynmans-us) · [TeachBack](https://www.indiehackers.com/product/teachback)
Group 2: [AlgoBo/TeachYou](https://arxiv.org/html/2309.14534v1) · [Unlearning novice tutees](https://arxiv.org/html/2603.26142) · [Teach2Learn](https://journalpub.escholarship.org/ucm_mwp_ucmurj/article/65592/galley/50221/download/) · [Betty's Brain](https://link.springer.com/10.1007/s40593-015-0057-9)
Group 3: [GPTeach](https://juliamarkel.github.io/papers/GPTeach_L@S.pdf) · [Purdue GLOW](https://www.cs.purdue.edu/homes/dickeye/posterfiles/SIGCSE26_GLOW_poster.pdf) · [EducaSim](https://arxiv.org/html/2603.11444v1) · [ETS simulations](https://praxis.ets.org/tomorrows-teacher/ai-teaching-simulations-elementary-educators-research.html) · [Mixed-reality scoping review](https://citejournal.org/volume-26/issue-2-26/current-practice/mixed-reality-simulations-in-teacher-education-a-scoping-review/) · [Brookings on classroom simulators](https://www.brookings.edu/articles/using-classroom-simulators-to-transform-teacher-preparation/) · [GenAI deliberate practice review](https://mdpi.com/2227-7102/15/4/405)
Group 4–5: [Khanmigo teacher tools](https://support.khanacademy.org/hc/en-us/articles/14799047733645-What-teacher-tools-are-available-on-Khanmigo) · [TeachTune](https://arxiv.org/abs/2410.04078)
Simulator validity: [Misconception faithfulness (NeurIPS 2026)](https://arxiv.org/html/2605.12748v1) · [Towards valid student simulation](https://arxiv.org/html/2601.05473v1) · [AdaTutor](https://arxiv.org/pdf/2610.34659) · [Findings ACL 2026](https://aclanthology.org/2026.findings-acl.1807.pdf)
