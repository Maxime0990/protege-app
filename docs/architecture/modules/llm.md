# Module: llm

**Responsibility:** the single gateway to the language model. It sends prompts, returns
validated JSON or a text stream, and logs usage.

Owner: **Person C** (Person B uses it for evals)

## Interface

| Direction | Name | Shape | Notes |
|---|---|---|---|
| In | `complete({ model, system, user, schema })` | `→ Promise<T>` | Validates against `schema`. Retries once on invalid JSON, then throws `LlmOutputError` |
| In | `stream({ model, system, user })` | `→ ReadableStream<string>` | For the student reply |
| Out | usage log line | `{ fn, model, inputTokens, outputTokens, ms }` | To estimate credit burn (P3) |

## Data owned

None. It uses the gateway key that Lovable manages (`LOVABLE_API_KEY`), server-side only.

## Rules

1. Runs only on the server (whatever server functions Lovable uses). It is never imported by browser code.
2. One model per call type, set in one config object. The choices are tuning values logged in DECISIONS.md.
3. Timeouts: 15 s for `complete`, then throw. The caller decides the fallback.
4. Nothing else in the codebase calls the gateway directly. This is the seam for switching provider ([ADR 0003](../adr/0003-llm-via-lovable-ai-gateway.md)).

## Depends on

- Lovable AI gateway (external).

## Stack

Lovable decides the call mechanism. Model choice is a tuning value. Suggested: a fast model for the student reply, and a stronger one for the assessor and grader. In newer apps the gateway also offers Claude models.

## Testing

Manual: a smoke call from a deployed function. Timing and credit numbers are recorded during P3.

## Done when

- `complete` returns a validated object and `stream` streams tokens from the deployed app.
