# 0004: The student never sees the source; the exam is gated by code

Date: 2026-11-28
Status: Accepted
Decided by: user (explorations 0001 and 0002)

## Context

The product's edge is a student whose knowledge is real state, not a prompt costume. Research
shows prompt-only simulated students leak expert knowledge and drop misconceptions when
corrected ([0002](../explorations/0002-competition-learn-by-teaching-tools.md), G2). The
exam is where leaks would do most damage.

## Options considered

1. **Spec as written**: assessor and student are separate calls, and the student LLM answers the exam freely / the exam can leak real-world knowledge.
2. **One call that role-plays the student**: cheapest / this is the competitors' "examiner in a costume".
3. **Separated calls, plus an exam gated by code**: code decides *whether* the student can answer, and the LLM only phrases stored belief text.

## Decision

Option 3, enforced on the server:
- Only the assessor (and extraction and the grader) receives syllabus facts.
- The student function is built from beliefs alone. Its input type has no field for source text.
- For each exam question, code buckets the linked beliefs:
  - **missing:** "I haven't learned that", with no LLM call
  - **forgotten:** "I forget"
  - **fuzzy:** a hedged rephrase
  - **confident:** a rephrase
- The grader then marks the answer against the key, and the trace-back uses `learnedFromTurn`.

## Consequences

- Leaks in the exam become nearly impossible, and every answer is traceable by construction.
- Fairness now rests on the assessor (the riskiest assumption; probes P2 and P4).
- The gating and forgetting logic is plain code, so it can be unit-tested.
