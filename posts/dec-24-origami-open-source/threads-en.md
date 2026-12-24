# Threads Post — Origami Studio: Open Source + MCP by Default
# Dec 24, 2026

---

Origami Studio shaped how touch interactions were designed across a generation of mobile products. Facebook's gesture navigation, Instagram's scroll physics, Messenger's typing indicators — all prototyped in a tool most people outside Meta never used.

Last week, Meta open-sourced it. Apache 2.0, everything included.

The expected headlines cover the license and the size (790,000 lines, single commit). But the detail I've been thinking about is what ships with it: an MCP server that's on by default, with Claude Code as the sample client in the tests.

Origami works as a visual patch graph. Gestures, state, logic, animation — wired together as nodes you can inspect and change. It's essentially a visual programming environment for interaction behavior. The MCP interface gives an agent direct access to that graph: ask what a gesture does, navigate to the patches handling a specific state, make edits, restart the prototype to verify.

Every agent edit is a single undo step. That's the architectural detail worth pausing on — agent edits and human edits sit in the same history, the same undo chain. No separate opaque "AI layer." No divergent state. The human working alongside the agent can see, verify, and undo everything.

This is different from tools that generate prototypes from prompts. The MCP interface is built for understanding and editing interaction logic that already exists. That's closer to the actual prototyping workflow: not "build from scratch" but "help me understand why this transition state is inconsistent, and fix it."

Honest caveats: several rendering features are stand-ins in the OSS build. Background blur renders as a plain layer. Layer effects don't apply. Keyframes animation layers render nothing. AR is no-ops throughout. These are all style-layer features — not interaction logic. If you use Origami for high-fidelity visual polish, you'll notice. If you use it for interaction modeling and behavior specification, the core is fully intact.

No git history. Single commit drop. The institutional knowledge lives in the patches.

The reframe: most tools went agent-native on a closed codebase. Meta went open-source and MCP-on-by-default in the same move. That's a different bet: not that controlling access to the tool is the value, but that making the interaction modeling layer inspectable and editable by whatever agent works alongside you is.

origami.design | Apache 2.0 | facebookincubator/origami-oss
