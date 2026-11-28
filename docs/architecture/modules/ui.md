# Module: ui

**Responsibility:** the screens the teacher sees and the web of ideas, built in Lovable.

Owner: **Person A** (the Lovable driver)

## Interface

Screens, in flow order:

| Screen | Shows | Calls |
|---|---|---|
| Sign-in | Product line and Google sign-in | Lovable auth |
| Setup (one screen) | Three AQA A-level Biology topic cards (default), or "Use my own material" → paste. Fogged syllabus web, with GCSE prior nodes lit. Student: Jo for library topics, Pip / Sam for pasted material. Memory mode, Mischief toggle (add-on) | `store.saveSyllabus` (library copy) or `ingest`, `store.createStudent`, `store.createTeachingSession` |
| Teaching room | Chat on the left, web of ideas on the right. Header: fog ring (% uncovered), brain health bar, XP. Footer: *Take exam*, *End session*. Add-on: time slider and *Skip 3 days* | `assess`, then `student-reply` (streamed) |
| Exam | Score (e.g. 7/10) and the question list with the student's answers, right or wrong. Clicking a wrong answer highlights the node and scrolls the chat to `traceTurnId` | `exam` |
| Coach report | Vague moments, unexplained jargon and missed misconceptions, each linking to its turn | `coach` |

## Data owned

UI state only. Persistent data goes through `store`.

## Rules

1. Node look comes from `core`:
   - colour from `displayQuality`: green accurate, amber partial/vague, purple unknown-word, grey outline for fog
   - opacity from `strength`
   - faint edges for syllabus prereqs, solid edges for the student's own links

   An easy-mode toggle reveals hidden misconceptions.
2. After `assess` responds, the touched nodes update **before** the student reply starts streaming.
3. A correction shows a short flip animation and "+25 Bug caught".
4. There's no navigation or buttons for features that don't exist yet.
5. The chat keeps turn ids as anchors so trace-back can scroll to them.
6. **Inspect a belief:** clicking a node shows the concept label, the student's `studentText`, its display quality, a "GCSE" tag if it's prior, and a "Learned in turn N" link. Hidden misconceptions stay hidden unless the reveal toggle is on. KeyFacts are never shown here.
7. **Design source:** `design/code.html` (Teaching room) sets the tokens and layout. Its sample content isn't real. UI label "Understood" = stored `accurate`, and "Partial" covers `partial` and `vague`.

## Depends on

- `core`: display quality, strength, types.
- `store`: reads.
- `pipeline`: functions.

## Stack

Whatever Lovable generates. Graph library suggestion: react-force-graph-2d (as in the spec), but Lovable may pick another force-directed graph. The look comes from the Stitch export in `design/`, see [design/stitch-prompt.md](../../../design/stitch-prompt.md).

## Testing

Manual: [docs/testing.md](../../testing.md), sections MVP and Demo.

## Done when

- The 90-second demo script runs on the deployed app without touching devtools.
