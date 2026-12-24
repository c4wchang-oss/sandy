# X Thread — Origami Studio: Open Source + MCP by Default
# Dec 24, 2026 | Accent: Rose #F43F5E

---

1/ Meta just open-sourced Origami Studio.

But the most interesting part isn't the license.
It's what ships on by default.

---

2/ Origami Studio has been Meta's internal prototyping tool for 10+ years.
Built products: Facebook, Instagram, Messenger, WhatsApp.

Now on GitHub under Apache 2.0.
790,000 lines. One commit. No prior history.

---

3/ They added MCP support in November (v233).
Now that code is public too.

MCP server: on by default.
Test sample client: Claude Code.

---

4/ What can an agent do with Origami?

→ Read the patch graph (the interaction logic)
→ Navigate to specific patches and layers
→ Make edits (add, delete, rename, relink)
→ Read live prototype values + take Viewer screenshots
→ Restart the prototype

Every agent edit = single undo step. ⌘Z works.

---

5/ Origami's interactions aren't scripted in code.
They're wired as a visual patch graph.
State, gestures, timing, logic — all in the graph.

Agent reads it. Agent explains it. Agent edits it.
Interaction specification and prototype are the same document.

---

6/ This inverts the usual AI-prototype problem.

Most AI tools help you generate prototypes from scratch.
Origami MCP lets an agent understand and edit interaction logic that already exists.

"How does this gesture work?" → patch graph → explanation + edit.

---

7/ Honest caveats:

Several rendering features are stand-ins in the OSS build —
background blur, layer effects, AR, keyframes animation all render as placeholders.

Missing parts are the style layer.
The interaction logic layer is fully intact.
Single commit = no git history.

---

8/ The reframe:

Most tools went agent-native on a closed codebase.
Meta went open-source AND MCP-on-by-default in the same move.

Not "here's our tool for humans."
"Here's the agent interface. Contributions welcome from both."

origami.design | Apache 2.0 | facebookincubator/origami-oss
