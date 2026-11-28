# 0006: Lovable decides the implementation; our docs specify behaviour

Date: 2026-11-28
Status: Accepted (supersedes [0001](0001-web-app-built-in-lovable.md))
Decided by: user

## Context

The app is built in Lovable. Lovable makes its own implementation choices and changes them
over time. New projects have used TanStack Start with server-side rendering and TanStack
server functions, instead of React + Vite with Edge Functions, since 2026-05-13
([Lovable blog](https://lovable.dev/blog/building-apps-using-tanstack-start)). Its AI gateway
now offers Gemini, OpenAI and (in newer apps) Anthropic models ([Lovable AI](https://docs.lovable.dev/features/ai)).
Fixing framework, folders or runtimes in our docs would go stale and fight the tool. The user
wants "enough context and architecture to give to Lovable".

## Options considered

1. **Keep stage 4 as planned** (stack per module, code layout, shared-code runtime): precise / duplicates and contradicts what Lovable decides, and is already out of date.
2. **Hand Lovable a behaviour contract:** a knowledge file with the rules that must hold, the data shape, the AI prompts, build prompts and acceptance checks. Lovable picks the framework, layout and libraries / we must check the generated code against the contract, not trust it.

## Decision

Option 2. The pack lives in `docs/lovable/`. Everything in `docs/architecture/` stays as the
reasoning and the contract. "Module" means a responsibility and its rules, not a folder. The
implementation (framework, server-function mechanism, file layout, component and graph
libraries, schema-validation library, model ids) is Lovable's to choose, with a few
**suggestions** marked as such.

## Consequences

- The non-negotiables stay ours and are written as testable rules:
  - the separation (ADR 0004)
  - the code-gated exam
  - the vague and correction rules
  - row-level security on every table
  - LLM calls only on the server, through one place
- Teammates B and C stop writing app code locally:
  - **B** owns the AI prompt texts and the eval cases.
  - **C** owns reviewing the data and access rules, and running the acceptance checks.
- Probes run inside the app on a hidden lab page, because the gateway is reached from the app's server side.
- ADR 0001's "React + Vite + Tailwind" is replaced by "whatever Lovable generates". The rest of 0001 (a web app built in Lovable, GitHub sync) stands.
- Revisit if Lovable keeps breaking a non-negotiable. Then that part moves into hand-written code in the synced repo.
