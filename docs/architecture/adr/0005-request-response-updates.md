# 0005: Request/response updates, not realtime subscriptions

Date: 2026-11-28
Status: Accepted
Decided by: user

## Context

The web of ideas must update as soon as the assessor has judged a turn (spec risk: "two LLM
calls per turn feel slow"). The spec used Firestore `onSnapshot`.

## Options considered

1. **Request/response**: the `assess` call returns the belief changes, the client redraws at once, then calls `student` and streams the reply / nothing updates unless this client asked.
2. **Realtime subscriptions on beliefs**: any writer animates the graph / more moving parts, and realtime access rules to secure.

## Decision

Request/response, with the student reply streamed.

## Consequences

- Simpler and easier to secure, and the latency target is unchanged (node first, then the streamed reply).
- Rules out multi-device or shared live views for now. Revisit for dynamic campaigns or a teacher watching a student's session.
