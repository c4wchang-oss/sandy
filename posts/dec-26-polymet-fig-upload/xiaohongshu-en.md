# Xiaohongshu — Polymet .fig File Upload (EN)
# Dec 26, 2026

---

**Title:** Drop a .fig file and your AI agent reads your whole design system — no Figma subscription needed

**Body:**

Polymet just shipped Figma file uploads (Dec 25). Here's what a senior designer needs to understand about why this matters.

**What it does:**

Drop a .fig file onto the prompt input. The agent reads your design system directly from it — colors, variables, typography, layout structure, component names. No Figma connection. No MCP server. No export.

The design file IS the brief.

**How to use it:**

1. In Figma → File menu → "Save local copy…" → saves as .fig
2. Drag .fig onto the Polymet prompt input (or click the file icon)
3. Tell the agent what to build: "build the pricing page from this file"
4. Name specific frames, or paste a Figma link once the file is in the thread

Supports up to 200MB files. For large design systems with many pages, Polymet will tell you what it found and ask which frames to build first.

**Why it matters:**

This is the reference-beats-description principle applied to the design file layer. Instead of describing your design system in a constraint document, you hand the agent the actual file.

Design system portability: your DS travels with the .fig file. Useful for agencies, freelancers, and smaller teams without enterprise MCP setups.

**The interesting tension with Elyx:**

One week before this, Elyx (Dec 17) shipped a new vector design tool arguing .fig is the wrong format for AI — it needs a new format (.elyx) that's plain text, Git-diffable, natively machine-readable.

Polymet says: .fig is good enough, read it directly.

Two opposite bets. Same week. The format question for AI-native design context is unresolved.

**Honest caveats:**

1. The .fig encodes what was put in it, not what the spec says — drift and inconsistency read as intent
2. If your variables are poorly named or tokens partially applied, the AI inherits that quality ceiling
3. This is a "read state" tool, not a "read intent" tool — same caveat as all scan-based approaches
4. Large files work but Polymet reads in parts — for a 300-frame design system, plan multiple prompts

**The brief quality ceiling hasn't moved:**

Format portability solves the access problem.

Variables properly named? Tokens consistently applied? Components used without workarounds? That's still your job. The .fig file is as good as the discipline you put into it.

#AIDesign #FigmaDesign #UXDesign #DesignSystem #AITools #DesignWorkflow #DesignProductivity #Polymet #AIAgent #DesignOps

---
