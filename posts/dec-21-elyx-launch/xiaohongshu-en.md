# Topic 2: Elyx 1.0 — Design File as Code Citizen
# Platform: 小紅書 (Xiaohongshu)
# Language: English
# Date: Dec 21, 2026
# Format: Review / Analysis

---

## XIAOHONGSHU POST

**Title:** Elyx 1.0 — Sketch's founders bet on a different architecture for AI design

---

Elyx shipped 1.0 on December 17th. It's from the co-founders of Sketch (Pieter Omvlee and Emanuel Sá). It's free to start. And it's making a completely different argument than every other AI design tool that launched this year.

The argument: the problem isn't AI quality. It's the medium design lives in.

**What Elyx is:**

① .elyx file format — plain text, human-readable, structured around files, imports, components, tokens, and overrides. Git-diffable. Lives next to your source code in the same repo.

② Visual editor — available on macOS (Apple Silicon required, macOS Tahoe 26), Windows, and Linux. Import real React components so design and implementation stay anchored to the same truth.

③ Free CLI — any agent (Claude Code, Codex, any harness) can read, write, lint, inspect, and render .elyx files without MCP, without rate limits, without vendor lock-in.

**Why this is structurally different:**

Every design tool's AI integration this year used the same pattern: MCP server bridges an agent to a cloud-hosted file. Rate limits apply. Tools are limited per session. Agent reads/writes through the bridge.

Elyx skips the bridge. .elyx files are plain text in your file system. Same place as code. Agent reads design the same way it reads code — directly.

**Jets (Pro): multi-agent parallel design work:**

Multiple agents ("jets") work simultaneously on the same canvas, each on its own task. Their cursors show where each one is working. No conflicts if you give them distinct layers or files. Sub-jets: a coordinating jet can delegate tasks to specialist sub-jets (one per screen, one per component) and pull results together.

**Practical workflow:**

→ Select layers on canvas → Command-J → voice or type prompt → jet starts on exactly what you're pointing at
→ Run exploration jets on different screens simultaneously
→ Agents can read design context (the .elyx file) the same session they write code

**Honest caveats:**

→ macOS: Apple Silicon + macOS Tahoe 26 required — not every designer's machine qualifies
→ Real-time collaboration (live multiplayer) = coming to Pro, not live yet
→ Scheduling (run jets overnight) = on roadmap, not live yet
→ Design ecosystem is still Figma-shaped. .elyx is a paradigm shift bet, not a practical migration path for most teams right now
→ Free = single agent at a time; jets need Pro subscription

**Who this is for right now:**

Designers working alongside code every day. Teams where design and engineering are already in the same repo. Anyone frustrated with MCP rate limits and wanting agents to work overnight on design explorations.

**The question it raises:**

We've built 18 months of infrastructure to give agents access to cloud design tools. Elyx is asking: what if that infrastructure is the problem?

#Elyx #AIDesign #DesignTools #UXDesign #DesignSystemsEng #FigmaAlternative #AIWorkflow #DesignEngineering #AgentNativeDesign

---

