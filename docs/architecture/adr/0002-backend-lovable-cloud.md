# 0002: Lovable Cloud as the backend

Date: 2026-11-28
Status: Accepted
Decided by: user

## Context

Protégé needs a hosted database (pre-seeded demo students, several team laptops, "then
grow"), Google sign-in and server functions for LLM calls. Lovable has its own backend; the
spec assumed Firebase, which Lovable doesn't integrate natively.

## Options considered

1. **Lovable Cloud**: zero setup, managed Google sign-in, Edge Functions, works with the AI gateway, paid from credits / no one-click move to your own Supabase later (it's a manual export and rebuild, [Lovable Cloud docs](https://docs.lovable.dev/integrations/cloud)), and teammates can't open the database dashboard directly.
2. **Your own Supabase project**: owned and portable, with dashboard access / about 15 minutes of Google OAuth setup, and the AI gateway probably needs replacing with your own provider key.
3. **Firebase (spec)**: matches the spec's schema / everything is wired by hand, and LLM calls need the Blaze plan or run in the browser.

## Decision

Lovable Cloud: Postgres tables, Lovable-managed Google sign-in, and Edge Functions for every LLM call.

## Consequences

- The spec's Firestore schema becomes Postgres tables. The spec's security rule becomes a **row-level-security policy on every table** (`user_id = auth.uid()`). These policies *are* the backend's security, and a human must review them (human-only step).
- All data access goes through one `store` module, so a later move to your own Supabase or elsewhere touches one place.
- Revisit when growing beyond the hackathon if you need dashboard access, your own billing, or a different region.
