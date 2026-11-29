# Topic 1: Hexby v0.4 — Mobile Enters the Production-Code Canvas
# Platform: Threads
# Language: English
# Date: Nov 29, 2026

---

## THREADS POST

**Long-form personal reflection:**

Mobile UX work has always had a heavier handoff penalty than web. Web mockups live in Figma, web builds live in browsers, and you can at least look at both on the same screen. Mobile mockups live in Figma, builds live on simulators or physical devices, and the feedback loop — design → build → test → revise — involves a full context switch at every step.

Hexby v0.4 (Nov 27) shipped React Native and Expo support. It's one of a cluster of tools now converging on the same end state: a canvas that IS the running production codebase, not a mockup of it. Dessn is the cloud version. Onlook is local-first and free. Hexby is somewhere in between — a team product, desktop app, Mac-only, with a visual editing layer, branch reviews, and now mobile.

What matters about Hexby v0.4 isn't just the platform extension. It's the feedback model. Review comments pin directly on the running app screen. You make changes from the same surface — chat, annotations, Design mode. You resolve the pin in place. There's no Figma detour. No Jira ticket. The feedback artifact lives where the edit happens.

This is structurally the same insight as Inflight (Oct 21), which routed prototype feedback through MCP to a coding agent. But Hexby skips the MCP layer — the feedback and the edit are on the same canvas.

The piece I'm still calibrating with this whole category of tools: the BYOA model. You bring your own agent. Hexby is the canvas, not the intelligence. The quality of your output is a function of which agent you use, what system instructions you've given it, and whether your codebase has the structure for it to navigate correctly. The canvas makes the gap visible faster. It doesn't fix an underspecified design system. It amplifies whatever quality you started with.

This is v0.4. It's early. "Start from scratch" is the genuinely exciting addition for teams who want to prototype in a real stack rather than a vibe-coded sandbox. But the production-codebase canvas model delivers the most value on existing apps where the structure is already there.

---

**Short punchy take:**

The production-code canvas is now mobile-native. Hexby v0.4 ships React Native + Expo. Feedback pins on the actual running screen. No Figma detour. No Jira ticket.

For mobile UX work, the feedback loop just lost a full context switch.

---
