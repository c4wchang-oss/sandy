# Topic A: OpenPencil v0.19.0 — Threads (English)

---

## Long-form

Spent time with OpenPencil v0.19.0 this week and there's one feature I keep coming back to — and it's not the headline one.

The headline is Lottie animations as editable keyframes on a timeline. That matters because it closes the last significant gap in an arc I've been tracking all year: every major AI output type (images, vectors, brand design, physical design, now animation) is now a production starting point, not an ending point. AI-generated motion you can edit frame by frame, export back as Lottie, see playing live on the canvas while you work around it. That's genuinely new for open-source tooling.

But the feature I keep thinking about is the DESIGN.md that stays in sync with your document's variables and text styles.

Every DESIGN.md tool works the same way today: scan the deployed product, extract design tokens, write the document. It's accurate as of the moment you run it, and then it starts drifting the next time someone updates a component, renames a semantic role, or adjusts a spacing scale — not because anyone forgot, but because there was a human handoff step in the loop.

OpenPencil flips the relationship. DESIGN.md isn't a document you export and maintain separately. It's a live spec that derives from the actual file. Update a semantic color role and the doc updates. The constraint document your agents read is maintained by the design file itself.

That's a small change to describe and a large change in practice. Because drift isn't a discipline problem — it's an architecture problem. You can't remind your way out of it. You need to make the sync structural.

The honest version: this is v0.19.0. Real-time collaboration is coming soon, not here yet. Cloud hosting needs server setup. It's MIT-licensed, free to run, 10K+ GitHub stars — that's not a toy, but it's also not ready to replace Figma at an organization with 30+ designers.

What it is: open-source tooling that's building the infrastructure pieces everyone is going to need. The pattern is consistent enough that I track it now — the AI design infrastructure always gets prototyped in open source first. DESIGN.md sync, editable animation output, plan-before-build agent architecture. These will be table stakes in the design tools everyone uses in 18 months.

OpenPencil is building them today.

---

## Short punchy take

Your DESIGN.md is drifting right now. Something in your design system updated since you last generated it, and your agent is operating on stale constraints.

OpenPencil's answer: make the doc a live derivative of the file, not a snapshot of a moment. Update a token in your design file → the spec your agents read updates too.

Small architectural change. Large practical difference.

The long-term lesson: the best constraint documents aren't documents you maintain. They're outputs you derive automatically from the source of truth.
