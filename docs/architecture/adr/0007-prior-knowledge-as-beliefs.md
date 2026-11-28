# 0007: Prior knowledge is stored as beliefs; built-in syllabi are static data

Date: 2026-11-28
Status: Accepted
Decided by: user (the goal), Claude (the modelling, delegated)

## Context

The user wants the student to arrive with default knowledge, and wants the MVP to focus on
specific syllabi (AQA A-level Biology), with pasting as a secondary option
([change 0001](../changes/0001-built-in-a-level-syllabi-and-prior-knowledge.md)). This
reverses exploration 0001's "blank on syllabus" choice. ADR 0004 must still hold: the student
never sees syllabus facts.

## Options considered

1. **Prior knowledge as beliefs** (`source = 'prior'`, written in the student's voice, possibly including GCSE misconceptions): everything that works for taught beliefs works for these too / content has to be written per topic.
2. **A background paragraph in the student prompt**: quick / untraceable, invites leaks, and breaks the separation.
3. **Built-in syllabi in a shared database table**: editable without redeploying / a new table that's readable by everyone, plus new access rules.
4. **Built-in syllabi as static JSON, copied into the user's `syllabi` row when picked**: no new table, and the access rules are unchanged / editing content means redeploying.

## Decision

Options 1 and 4. Prior beliefs are inserted when a student is created on a library topic, with:
- `source = 'prior'`
- `learnedFromTurnId = null`
- stable memory in the MVP

Prior concepts appear in the syllabus with `prior: true`. They are drawn already lit with a "GCSE" badge, excluded from the "uncovered" %, and can appear in exam questions. A wrong answer that traces to a prior belief shows "from prior knowledge, never corrected".

Exploration 0001's "blank on syllabus" holds only for pasted material.

## Consequences

- The separation (ADR 0004) is intact: prior knowledge is belief text, never keyFacts.
- New teaching moment for the demo: catching what the student "already knew" wrongly.
- Topic content lives in `docs/lovable/syllabi/*.json`, must be written in our own words, and needs a subject-expert check.
- Revisit for a growing library: move topics to a shared read-only table with an admin editor.
