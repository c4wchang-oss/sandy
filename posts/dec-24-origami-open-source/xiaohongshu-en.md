# 小紅書 Post — Origami Studio: Open Source + MCP by Default
# Dec 24, 2026

---

**Title:** Meta open-sourced their internal prototyping tool — and shipped MCP on by default

---

Meta used Origami Studio internally for 10+ years.
Facebook. Instagram. Messenger. WhatsApp.
Now it's open source.
And the most interesting part ships on by default.

**━━━━**

**WHAT THEY RELEASED**

- GitHub: `facebookincubator/origami-oss`
- License: Apache 2.0
- Size: 790,000 lines (Obj-C++, C++, Swift)
- Includes: macOS editor, iOS Viewer, C++ engine — and the MCP server

**━━━━**

**THE MCP SERVER: ON BY DEFAULT**

Meta added MCP support in November (v233).
The source code is now public.
MCP server = on by default.
Test sample client = Claude Code.

**What an agent can do:**
1. Read the patch graph (the interaction logic)
2. Navigate to patches and layers by name
3. Make edits (add, delete, rename, relink, group)
4. Read live prototype values + take Viewer screenshots
5. Restart the prototype

Every agent edit = single undo step. ⌘Z works like any other change.

**━━━━**

**WHY THE PATCH GRAPH MATTERS**

Origami interactions aren't scripted in code.
They're wired as a visual node graph.
State, gestures, timing, logic — all in the graph.

Agent reads the graph → explains what a gesture does
Agent edits the graph → behavior changes immediately
Interaction spec and prototype = same document.

**━━━━**

**HONEST CAVEATS**

OSS build has stand-ins for some rendering features:
❌ Background blur → plain layer
❌ Layer effects → not applied
❌ Keyframes animation → renders nothing
❌ AR tracking → no-ops

These are style-layer features, not interaction logic.
If you use Origami for interaction modeling — the core is fully intact.
Single commit = no git history.

**━━━━**

**THE REFRAME**

Most tools: agent-native interface on a closed codebase.
Origami: open source + MCP on by default, same move.

Not "here's our tool for humans."
"Here's the agent interface. Contributions welcome from both."

origami.design | Apache 2.0 | facebookincubator/origami-oss

---

#AIUX #Origami #Meta #Prototyping #AIAgent #OpenSource #UXDesign #AITool
