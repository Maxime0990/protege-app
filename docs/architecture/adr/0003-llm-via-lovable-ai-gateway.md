# 0003: LLM calls through the Lovable AI gateway, behind one interface

Date: 2026-11-28
Status: Accepted
Decided by: user

## Context

Each teaching turn makes two LLM calls (assessor, student), plus extraction at upload, the exam
grader and the coach report. Credits pay for gateway calls ([Lovable AI](https://docs.lovable.dev/features/ai)).
The provider is the thing most likely to change (for example a better assessor model, or
leaving Lovable Cloud).

## Options considered

1. **Lovable AI gateway** (Gemini 3 Flash default; 3.1 Pro, 3.1 Flash Lite, 2.5 Pro/Flash available): no key to manage, paid from credits / Gemini only, and it stops working when credits run out.
2. **Your own provider key in an Edge Function secret**: any model / separate billing outside your credits.

## Decision

The Lovable AI gateway, called only from Edge Functions through a single `llm` module (`complete(prompt, schema?)`, `stream(prompt)`). Model choice per call is decided at stage 4 and recorded as a tuning value.

## Consequences

- Swapping provider later is a change to one module.
- Credits are a runtime dependency. Measure credit burn per session during probe P3, and keep a recorded backup demo.
- Structured JSON for assessor, extraction and grader must be validated in code, never trusted as-is.
