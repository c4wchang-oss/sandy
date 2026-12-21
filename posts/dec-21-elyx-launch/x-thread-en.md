# Topic 2: Elyx 1.0 — Design File as Code Citizen
# Platform: X (Twitter) Thread
# Language: English
# Date: Dec 21, 2026
# Source: Elyx launch post Dec 17, 2026 + Elyx docs + 9to5Mac Dec 17, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Sketch's co-founders just shipped a new design tool.

It's not trying to replace Figma.

It's making a different argument: the problem isn't AI quality. The problem is the medium design lives in. 🧵

---

**[Tweet 2]**
Elyx's thesis in one paragraph from their launch post:

"An agent squeezes through a narrow, rate-limited MCP straw to write a design into a cloud silo. Then, another agent sips it back through the same straw for implementation."

They're calling the entire cloud-silo-plus-MCP architecture a bottleneck.

---

**[Tweet 3]**
Their answer: .elyx files.

Plain text. Human-readable. Diffs cleanly in Git. Lives next to your source code in the same repo.

Design is no longer a cloud document. It's a versioned text file. Code reviews include design. Design drift is a git diff.

---

**[Tweet 4]**
Free CLI for any agent. No MCP. No rate limits. No vendor lock-in.

Claude Code, Codex, any harness — they can all read and write .elyx files directly. No tunnel. No limited tool calls per session.

The constraint of "12 MCP calls per hour" doesn't apply here.

---

**[Tweet 5]**
Jets. That's what they call multi-agent mode on Pro.

Multiple agents on the same canvas simultaneously. Each has its own task. Their cursors show you where on the canvas they're working.

One jet explores layout. One handles the watch screen. One refines typography. No conflicts.

---

**[Tweet 6]**
Sub-jets take this further.

A jet can hand off parts of a larger job to sub-jets of its own — one per screen, one per component — and pull their work together when they report back.

This is coordinator-worker architecture built into the design tool, not bolted on top.

---

**[Tweet 7]**
I covered Elyx conceptually back in September — when it was still in beta, pre-launch.

The frame then was: design file format as AI integration design decision. Every MCP bridge, every DESIGN.md, every constraint doc is a workaround for a file format that wasn't designed for agents.

.elyx bets the fix is upstream.

---

**[Tweet 8]**
Honest caveats:

→ macOS requires Apple silicon + macOS Tahoe 26 — not every designer's machine qualifies
→ Real-time collaboration and scheduling are coming (Pro, roadmap) — not live yet
→ React component import is live; full code-design sync round-trip is early
→ Free = single-agent; jets need Pro
→ Design ecosystem is still Figma-shaped. .elyx is a bet on a paradigm shift, not a migration path today

---

**[Tweet 9]**
Where this sits in the broader arc:

Canvas as context: Dessn (Nov) → Onlook (Nov) → Wonder (Oct) → Hexby (Nov) → all bets on canvas as production context.

Elyx's bet is different: skip the canvas-as-service layer. Put design in the file system. Same place as code. No translation layer needed.

---

**[Tweet 10 — CTA]**
Sketch co-founders building Elyx is not an accident.

They built the first tool that made design files feel like real software artifacts. .elyx is a second attempt at the same question from a different angle.

Is the future design-in-the-cloud with agent access, or design-in-the-repo alongside code?

Both ships have sailed. Worth watching which one docks first.

