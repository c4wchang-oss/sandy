# X Thread — Stylus (EN)
# Dec 25, 2026

---

**Tweet 1 (hook)**
Two tools shipped in one week making the same radical argument.

Elyx (Dec 17) and Stylus (Dec 24) don't add AI to an existing design tool.

They build a new file format that AI can actually work in natively.

---

**Tweet 2**
The existing AI design tool stack looks like this:

Figma → DESIGN.md → MCP → agent → generates → back to Figma

Every layer is a translation. Each translation drops information.

Elyx and Stylus both argue: fix the format upstream, not the bridge.

---

**Tweet 3**
Stylus uses XSVG — an XML extension of SVG.

Shapes, text, gradients, effects stay as editable objects.
Not baked into pixels. Not flattened.

An MCP server exposes the full document tree + spatial index.
Agent can render, measure, and mutate precisely.

No translation layer.

---

**Tweet 4**
The authorship tracking is what caught my attention.

Every edit is a node in a commit graph — actor-stamped.
Agent edits vs your edits are distinct in the history.

You can tell Codex rewrote your icon vs you adjusted the kerning.
That's not a UX detail. That's the trust architecture.

---

**Tweet 5**
Branched history means exploration doesn't cost you a version.

Agent tries direction A. You explore direction B.
Both live in the graph. Neither overwrites the other.

This is the correct answer to the "AI tried something and I lost my work" problem.
Wonder (Oct) solved it via auditable memory. Stylus solves it at the file level.

---

**Tweet 6**
Visual pointing is built in.

You mark a region → agent edits only that region.
Not a text description. A spatial selector.

This is the 8th instance of the pattern I've been tracking since October.
(MagicPath → Skisso → Ilse → Onlook → Hexby → Miora → Manus → Stylus)

Canvas / live CSS / dev app / mobile / multi-modal / AI image / vector.

---

**Tweet 7**
Honest caveats:

This is v1.0.9. It shipped Dec 24. Setup requires signing in, installing a local model, connecting your agent via CLI — each step optional but real friction.

"Cursor for graphic design" is a directional claim. Cursor took years to earn it.

Worth watching. Not worth betting a client project on today.

---

**Tweet 8 (CTA)**
The real signal isn't Stylus specifically.

It's that two independent tools shipped in the same week making the same bet:

The constraint doc stack (DESIGN.md → MCP → skills) is a workaround for the wrong file format.

Whether they're right matters a lot for the next 2–3 years of design tooling.

stylus.dev is free. Worth installing just to understand the argument.
