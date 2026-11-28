# Stitch prompts for Protégé

How to use these:
1. Paste the **first prompt** into Google Stitch in web (desktop) mode.
2. Then send the **screen prompts** one at a time, refining one screen per message. Stitch does better with small follow-ups than with one huge prompt.
3. Export each screen (HTML/CSS or Figma) into this `design/` folder as `01-setup.*`, `02-teaching-room.*` and so on, plus screenshots.

What we take from the export ([README Design section](../docs/architecture/README.md#design)):
- **Source of truth:** colours, type, spacing, corner radius and the layout of each screen.
- **Inspiration only:** sample text, sample data, and any extra buttons, tabs or navigation Stitch invents.

---

## 1. First prompt (the whole app and its style)

```text
Design a desktop web app called "Protégé". Tagline: "Teach it. Then see what it learned."

What it is: a rehearsal tool for teachers and teaching assistants. You paste in the material
you need to explain (for example notes on how the brain works). You then teach an AI student
of a chosen age through a chat. Beside the chat, a live "web of ideas" (a node graph) shows what
the student believes. Nodes start fogged, light up as you teach, and quietly go wrong where your
explanation was vague. At the end the student sits an exam using only what it believes, and
each wrong answer links back to the moment in the chat that caused it.

Audience: working teachers and university TAs. Tone: calm, credible, a little playful.
Professional, not childish. Think a modern learning tool, not a kids' game.

Visual style:
- Light theme, lots of white space, soft off-white background (#F7F7F5), white cards with
  subtle 1px borders and 12px corner radius, gentle shadows only on floating elements.
- Typography: a clean humanist sans-serif (e.g. Inter) for UI; a friendly rounded font for
  the AI student's chat bubbles only.
- One brand accent: deep indigo (#3B3B98) for primary buttons and focus states.
- A fixed semantic palette for the student's knowledge, used consistently everywhere:
  green (#2E9E6B) = understood correctly, amber (#E0A030) = partial or vague,
  purple (#7A5AF8) = a word it doesn't know, grey dashed outline = not taught yet ("fog"),
  red (#D64545) only for wrong exam answers.
- Fading: nodes the student is forgetting are shown at lower opacity.
- Desktop, 1440px wide. No mobile layout needed.

Screens: 1) Setup, 2) Teaching room, 3) Exam results, 4) Coach report, plus a simple sign-in
page with a "Continue with Google" button. Start with the Teaching room, which is the main
screen.
```

## 2. Teaching room (main screen)

```text
Teaching room, two-pane layout.
Left pane (about 40%): a chat. The teacher's messages are right-aligned in plain cards; the
AI student's replies are left-aligned bubbles with a small avatar and name ("Sam, 12"). Each
student reply starts with a teach-back line in italics, e.g. "So… it's like a spark jumping
between two wires?", followed by one question. A message box at the bottom with a Send
button.
Right pane (about 60%): the "web of ideas", a force-directed graph of about 12 rounded
nodes with labels (Neuron, Synapse, Action potential, Neurotransmitter, Dendrite, Axon…).
Show a mix of states using the semantic palette: 4 green, 2 amber, 1 purple, the rest grey
dashed "fog". Faint thin lines for prerequisites, solid lines for links the student made.
One green node has a small "+25 Bug caught" badge floating above it.
Top bar: student name and persona chip, a circular progress ring "Syllabus uncovered 42%",
a horizontal "Brain health" bar, and an XP counter.
Bottom right of the graph: a small toggle "Reveal hidden misconceptions" and a legend.
Bottom of the screen: primary button "Take the exam", secondary "End session".
Also show a compact time control near the top bar: a slider "1 min = 1 day" and a button
"Skip 3 days".
```

## 3. Setup

```text
Setup screen, one page, three steps stacked vertically in cards.
Step 1 "Add your material": a large text area to paste notes (with a small "or upload a PDF"
link), and a button "Build syllabus". Under it, a preview of the fogged web of ideas: grey
dashed nodes with concept names, and a line "12 concepts found".
Step 2 "Pick your student": selectable cards for "Pip, 6 – needs analogies, asks 'but why?'"
and "Sam, 12 – curious, mixes ideas up", with two dimmed cards marked "coming soon" for
"Alex, 16" and "Dr Sceptic".
Step 3 "Memory": a segmented control Goldfish / Normal / Elephant with a one-line
description each, and a toggle "Mischief: the student sometimes misunderstands on purpose".
Primary button at the bottom: "Start teaching".
```

## 4. Exam results

```text
Exam results screen.
Top: a big score "7 / 10" with the student's avatar and a one-line verdict ("Sam understood
most of it. Three answers trace back to your explanations.").
Below: a list of 10 exam questions. Each row: the question, the student's answer in its own
words (in the rounded student font), and a status chip: green "Correct", red "Wrong",
grey "Never taught", or "Forgot". Wrong rows have a link "Show where this came from →".
Right side: a small version of the web of ideas with the node linked to the selected
question highlighted.
Bottom: buttons "See coach report" and "Teach again".
```

## 5. Coach report

```text
Coach report screen for the teacher.
Header: "Your coach report – brain biology with Sam, 12".
Three sections as cards, each item linking to a moment in the chat ("Turn 4 →"):
1) "Vague moments": quotes of the teacher's vague sentences and what the student took
   away from them.
2) "Unexplained jargon": words used without defining them, shown as purple chips.
3) "Misconceptions you missed": what the student wrongly believed and the exam question it
   cost.
A short summary strip at the top with three numbers: vague turns, jargon words, missed
misconceptions.
Primary button: "Teach Sam again".
```

## 6. Sign-in

```text
Simple sign-in page: the Protégé name and tagline, a small illustration of a node graph
lighting up, one line for teachers ("Rehearse explaining your material before you're in
front of the class"), and a single "Continue with Google" button.
```
