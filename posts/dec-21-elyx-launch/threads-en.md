# Topic 2: Elyx 1.0 — Design File as Code Citizen
# Platform: Threads
# Language: English
# Date: Dec 21, 2026

---

## THREADS POST

**Long-form personal reflection:**

I wrote about Elyx in September when it was still in beta. The frame then was: design file format as an AI integration design decision. Every MCP bridge, every DESIGN.md, every constraint document is a workaround for the fact that design files weren't designed for agents to read and write.

Elyx shipped 1.0 on December 17th. And the bet is exactly what I thought it was.

The launch post puts it plainly: "An agent squeezes through a narrow, rate-limited MCP straw to write a design into a cloud silo. Then, another agent sips it back through the same straw for implementation." They're not arguing about which design tool has better AI features. They're arguing that the medium design lives in is wrong.

Their answer: .elyx files. Plain text. Human-readable. Git-diffable. Lives in the same repo as your source code. The free CLI means any agent — Claude Code, Codex, anything — can read and write design directly without an MCP server, without rate limits, without vendor lock-in. Design drift becomes a git diff. Design review happens in the same pull request as code review.

The jets feature (Pro) is the real headline if you're thinking about multi-agent workflows. Multiple agents working simultaneously on the same canvas, each on their own task. One explores layout. One handles a screen. One refines a component. Sub-jets take this further — a coordinating jet delegates work to specialists and pulls it back together.

This is coordinator-worker architecture built into the design tool. Not grafted on top via some external orchestration layer.

Honest caveats: macOS requires Apple Silicon and macOS Tahoe 26, which not everyone has. Real-time collaboration and scheduling (things the Pro roadmap promises) aren't live yet. Free is single-agent. And the design ecosystem is still Figma-shaped — .elyx is a bet on a paradigm shift that hasn't happened yet, not a practical migration path for most teams right now.

The deeper question it raises: we've spent 18 months building agent access on top of cloud design tools. MCP servers, constraint documents, skills, agent harnesses — all translation layers bridging agents to a file format they weren't built for. Elyx is making the argument that the translation layer is the problem, not the solution.

I don't know if that argument wins. But it's the most coherent alternative thesis I've seen to the cloud-tool-plus-MCP model that everything else is building.

Sketch's co-founders built the first tool that made design files feel like real software artifacts. This is a second attempt at the same intuition.

---

**Short punchy take:**

Elyx 1.0 is the .elyx file format in production. Plain text, Git-diffable, lives in your repo, free CLI for any agent.

The argument: every MCP bridge and constraint doc is a workaround for the wrong medium. Put design in the file system. Same place as code.

---

