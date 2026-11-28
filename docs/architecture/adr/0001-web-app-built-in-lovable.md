# 0001: A web app built in Lovable

Date: 2026-11-28
Status: Superseded by [0006](0006-lovable-decides-implementation.md) (the framework detail only)
Decided by: user (A1 brief), with the form factor forced

## Context

Protégé is demoed on a laptop at a 4-hour hackathon by a team of 2–3, then grown afterwards.
The team has Lovable credits. The person using it comes to it on purpose and doesn't need to
see other apps, use sensors or work offline. Mobile is a non-goal.

## Options considered

1. **A web app built in Lovable**: fastest route to a polished React UI, credits already available, and hosting included / one Lovable project can only be edited by one person at a time, and the generated code needs reviewing.
2. **A web app hand-built (React + Vite) as in the spec**: full control / slower for a 4-hour build, and hosting and auth have to be wired by hand.
3. **Native or PWA**: no benefit for a laptop demo.

## Decision

A web app (React + Vite + Tailwind, as Lovable generates it), built in Lovable and synced two-way with a GitHub repo.

## Consequences

- The UI is fast to build, and the code stays in a repo the team owns.
- Team work: one Lovable driver, with the others pushing to the synced branch (see DECISIONS.md, A2).
- Revisit if the Lovable-generated structure fights the module boundaries chosen at stage 3.
