# X Thread — Polymet .fig File Upload (EN)
# Dec 26, 2026

---

**Tweet 1 (hook)**
Polymet shipped something small-sounding on Dec 25 that actually closes a significant gap.

Drop a .fig file into the prompt. No Figma connection. No subscription required. Agent reads your design system directly from the file.

---

**Tweet 2**
What it reads from the .fig:

- Colors and variables
- Typography and fonts
- Layout structure
- Component names and hierarchy

You don't need a Figma plan. You don't need a configured MCP server. You don't need to export anything.

The file IS the brief.

---

**Tweet 3**
This is the reference-beats-description pattern taken to the design artifact layer.

Before: describe your design system in a constraint document
After: hand the AI your actual design system file

Same principle as Claude Design's /design-sync.
Same principle as Dessn reading your component at file:line.

The reference supersedes the description.

---

**Tweet 4**
There's a genuinely interesting tension with Elyx, which shipped one week earlier (Dec 17).

Elyx argues: .fig is the wrong abstraction. Build a new format (.elyx) — plain text, Git-diffable, natively AI-readable from the ground up.

Polymet argues: .fig is good enough as agent context. Read it directly, skip the new format.

Two independent teams. Same week. Opposite answers.

---

**Tweet 5**
The portability angle is what I find most useful for smaller teams.

You can brief an agent on your design system without:
- An active Figma subscription
- A configured MCP server
- A written constraint document

Design system portability: your DS travels with the .fig file.

---

**Tweet 6**
Honest constraint of the .fig-as-brief approach:

A .fig file encodes what a designer put in it, not what the design system specification says.

If production drift happened — tokens partially implemented, components used inconsistently — the AI reads that drift as intent.

Same forensics caveat as every scan-based tool.

---

**Tweet 7**
Four different answers to the same question have shipped in 90 days:

.fig file → Polymet agent (Dec 25)
.elyx file → CLI agent (Dec 17)
Figma canvas live → ChatGPT / Claude agent (Dec 15)
Running app code → Dessn / Onlook agent (Nov–Dec)

Same question: how does design system context reach the agent?
Four different bets on what format wins.

---

**Tweet 8**
The brief quality ceiling hasn't moved.

.fig file is as good as what your team actually put in it.
Variables properly named? Tokens correctly applied? Components used consistently?

Format portability solves the access problem.
Brief quality is still the ceiling.

---
