# Topic 1: Figma Design in ChatGPT — Platform Inversion Complete
# Platform: Threads
# Language: English
# Date: Dec 4, 2026

---

## THREADS POST

**Long-form personal reflection:**

The platform inversion just completed at Figma.

I've been watching this arc since September, when Adobe made Creative Cloud a plugin for five AI assistants — ChatGPT, Claude, Slack, Copilot, Gemini. At the time I wrote: CC is now AI execution infrastructure, not a creative platform. The gravitational center had shifted from the design tool to the AI assistant.

On December 3rd, Figma shipped a live collaborative Figma canvas inside ChatGPT. It's also available inside Codex. Your team edits Figma in real time. The Figma agent runs in full context. You select any element to give the AI conversation specific design grounding.

The AI is the host. Figma is the panel.

This matters because it answers the question that DevDay 2026 surfaced in September: context assembly is the real bottleneck, not model quality. At the time, Figma's answer was to bring the AI inside the design tool — MCP so coding agents can call Figma operations, Figma agent in conversation, Make for in-canvas generation. That's the design-tool-first answer.

This is the AI-first answer. The AI conversation is where you assemble context. Figma is where you execute. You don't open Figma and then open Claude. You open ChatGPT and Figma is there.

Honest caveats: Code layers still require native Figma. File access settings stay in Figma. Figma AI credits apply even when you're using the Figma agent inside ChatGPT — it's not only OpenAI usage. And Figma published a genuinely interesting security post on December 2nd explaining how they isolate sandboxes per user per file (the Nimbus platform) — worth reading if you care about what authority agents actually hold in a multiplayer file.

The reframe: Figma used to be where design happens. Figma agent + MCP turned it into a service that AI can call. Now Figma is embedded inside the AI tool. The design tool is no longer the host.

---

**Short punchy take:**

Figma 現在是 ChatGPT 的 panel。設計工具從 host 變成 plugin，這不是一個功能更新，是重力中心的移動。Adobe 九月走了同一條路。現在 Figma 也完成了同樣的 arc。

---
