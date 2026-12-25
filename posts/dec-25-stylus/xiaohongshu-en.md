# Xiaohongshu — Stylus (EN)
# Dec 25, 2026

---

**Title:** Cursor for graphic design just dropped — but the real story is the file format

**Body:**

A new tool called Stylus launched Christmas Eve. The creator calls it "Cursor for graphic design."

Before you install it: understand what it's actually arguing.

**What Stylus does differently:**

1. **Shared canvas, not a chat window** — you and Codex or Claude edit the same artwork. When you stop typing, pick up the brush. When you want AI help, hand it back. Bidirectional, not one-shot.

2. **XSVG format** — an open XML extension of SVG. Text stays as text. Shapes stay as shapes. No pixel-baking. Your AI-generated results are actual editable objects, not flat images.

3. **MCP server exposes the document tree** — the agent can render, measure, and edit with spatial precision. No description layer, no interpretation gap.

4. **Authorship-stamped branched history** — every edit records whether you or the agent made it. Agent explored direction A, you tried direction B — both live in history. The "AI overwrote my work" problem is structurally impossible.

5. **Mark a region for the agent** — visual selection instead of text description. Same principle as Manus (Dec 22), just at the vector layer.

6. **VTracer built in** — AI-generated raster images → editable XSVG in one click.

**Honest caveats:**
- v1.0.9, launched Dec 24 — very early
- Setup has real friction (sign in + local model install + CLI for agent)
- "Cursor for graphic design" is a directional claim Cursor took years to earn

**Why it matters structurally:**

Elyx shipped Dec 17. Stylus shipped Dec 24. Same week, two independent teams making the same argument:

The constraint doc stack (DESIGN.md → MCP → skills) is a workaround for the wrong file format. The fix is upstream.

Whether they're right shapes the next 2–3 years of AI design tooling.

Download: stylus.dev (free for Mac/Windows/Linux)

#AIDesign #UXDesign #DesignTools #AIWorkflow #VectorDesign #DesignProductivity #Figma #DesignSystem
