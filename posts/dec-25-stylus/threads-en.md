# Threads — Stylus (EN)
# Dec 25, 2026

---

**Long-form post:**

Stylus launched on Christmas Eve. It's being called "Cursor for graphic design."

That framing is correct directionally. But the more interesting thing isn't the product — it's the argument it's making about why everything before it was wrong.

---

For the past 18 months, the AI design tool stack has converged on the same workaround:

Take an existing design tool (Figma, Sketch, Illustrator). Write a constraint document describing what's in it (DESIGN.md, Library Guidelines). Build an MCP server so agents can read and edit it. Ship skills that tell agents how to use the tool correctly.

This works. I've been tracking it and it genuinely works. But every step is a translation. And translations drop information.

The design file is in one format. The constraint document is in another. The MCP server is interpreting between them. The agent is working from an interpretation of an interpretation.

---

Stylus (and Elyx, which shipped Dec 17) make a different argument:

Fix the file format.

XSVG is an XML extension of SVG. Text stays as text objects. Shapes stay as shapes. Effects stay live. Everything is addressable. The MCP server exposes the full document tree and a spatial index — the agent can render, measure, and mutate the actual objects, not a description of them.

Elyx does the same thing with `.elyx` — plain text, Git-diffable, lives next to your source code.

Two independent teams. Same week. Same bet.

---

The authorship tracking in Stylus is worth calling out separately.

Every edit is stamped with who made it — you or the agent. Branched history keeps every direction you explored. Agent experiment A and your direction B both live in the commit graph. Neither overwrites the other.

This is the trust architecture for a tool you share editing authority with.

The "AI overwrote my work" problem is a file format problem. If the format tracks authorship, it can't happen.

---

Honest caveats, because there are real ones:

Stylus is v1.0.9. It launched Dec 24. The setup involves signing in, installing a local image model (FLUX.2 Klein), and connecting your agent through a CLI tool. Each step is skippable, but it's real friction for a first session.

"Cursor for graphic design" took Cursor years of iteration to earn. Stylus is directionally right but it's genuinely early software.

The XSVG format is the most interesting thing here. The editor is the vehicle.

---

The reframe:

We spent 18 months building better bridges over the wrong river.

Elyx and Stylus are asking if we should move the river.

That's a harder bet to win. But it's a structurally cleaner argument.

stylus.dev — free desktop app.

---

**Short punchy take:**

The constraint doc stack (DESIGN.md → MCP → skills) is a workaround for a bad file format.

Two tools shipped this week arguing the fix is upstream.

They might be right.
