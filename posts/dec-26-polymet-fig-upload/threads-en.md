# Threads — Polymet .fig File Upload (EN)
# Dec 26, 2026

---

**Long-form post:**

Elyx shipped Dec 17 with a clear argument: .fig is the wrong abstraction. Build a new file format (.elyx) — plain text, Git-diffable, natively AI-readable from the ground up. The constraint document stack (DESIGN.md, MCP, skills) is a workaround for the wrong format. Fix it upstream.

One week later, Polymet shipped the opposite answer.

Drop a .fig file into the prompt. No Figma connection needed. No MCP server. No constraint document. The agent reads your colors, fonts, variables, and layout structure directly from the file. The design system travels with the file.

---

Both are correct about the problem. They're making opposite bets about the solution.

Elyx says: the .fig format isn't designed for machine readability, so every downstream tool (MCP server, DESIGN.md, constraint docs) is building a bridge over the wrong river. The fix is upstream.

Polymet says: .fig contains enough structured data that a capable agent can extract what it needs. Build the bridge, ship now, don't wait for format convergence.

The pragmatic answer is Polymet. The architecturally rigorous answer is Elyx.

---

What Polymet's .fig read actually does:

The agent finds the frames in the file and reads their layout, fonts, and variables. You can name a specific frame or paste a Figma link once the file is in the thread. No connection setup. No export step. The file IS the design brief.

This is the reference-beats-description principle applied to the design artifact transport layer. Same logic as Claude Design's /design-sync. Same logic as Dessn reading your actual component at file:line.

---

The portability angle matters for smaller teams:

You can brief an agent on your design system without an active Figma subscription, a configured MCP server, or a written constraint document. Design system context is now a file attachment.

For agencies working across multiple clients with varying tool stacks, that's genuinely useful.

---

The honest constraint nobody's writing about:

A .fig file encodes what a designer put in it, not what the design system specification says. If production drift happened — components used inconsistently, tokens partially applied, naming conventions abandoned — the AI reads that drift as intent.

This is the same forensics caveat as every scan-based tool (Onefold, Open Inspector, Skisso). The file captures deployed state, not documented intent.

If your design file is clean and disciplined, .fig-as-brief works. If your file is a production artifact with accumulated debt, it's a confusing brief.

---

The four formats now competing:

.fig file → Polymet (Dec 25, no Figma connection)
.elyx file → CLI agent (Dec 17, plain text, Git-diffable)
Figma canvas live → ChatGPT / Claude (Dec 15, live connection)
Running app code → Dessn / Onlook (Nov–Dec, production source)

Same question: how does design system context reach the agent?
Four different bets on what format wins.

---

The reframe:

Elyx is the architecturally correct answer for teams building new projects with clean habits.

Polymet is the pragmatically useful answer for teams with existing files and no time to reformat.

Brief quality is still the ceiling in both cases.

---

**Short punchy take:**

Elyx argues .fig is the wrong abstraction.
Polymet says .fig is good enough.

Both shipped the same week.
The format war for AI-native design context is now live.

---
