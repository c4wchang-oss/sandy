# Topic 1: Hexby v0.4 — Mobile Enters the Production-Code Canvas
# Platform: X (Twitter) Thread
# Language: English
# Date: Nov 29, 2026
# Source: hexby.ai/releases — Nov 27, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Hexby shipped React Native + Expo support this week.

Mobile just entered the production-code canvas.

The arc is now: web apps, mobile apps, and new projects from scratch — all on the actual running codebase, not a mockup.

🧵

---

**[Tweet 2]**
Quick context on what Hexby is.

It's a production-code canvas — same end goal as Dessn (cloud) and Onlook (local/Mac). The canvas IS the running app. Your AI assistant edits real files. Changes are real changes in git.

v0.3 (Nov 10): Design mode (Figma-like controls on the live canvas), review boards, Angular/Vue/Nuxt support.
v0.4 (Nov 27): React Native, Expo, start from scratch, feedback pins on the running app.

---

**[Tweet 3]**
What's new in v0.4 specifically:

**React Native + Expo:** Preview, edit, and review your mobile UI in Hexby — same workflow as web. Visual edits (Design mode) + AI chat + branch reviews, now on mobile screens.

**Start from scratch:** Next.js, React, Angular, Vue, HTML/CSS, or React Native → describe your idea → build with AI assistant. Canvas is now also a starting surface, not only an editing one.

**Feedback on canvas:** Review comments pin directly on your running app designs. Make changes via chat, annotations, or Design mode. Resolve the pin when done.

---

**[Tweet 4]**
Why mobile being here matters.

The pattern of "canvas = production codebase" has been building since at least July.

Dessn (Nov 22) — cloud, any framework, MCP-native.
Onlook (Nov 19) — local-first, Mac, React.
Ilse (Oct 30) — React dev apps, visual pointing toolbar.
Wonder (Oct 27) — BYOA canvas, web.
Hexby v0.3 — web apps.

Hexby v0.4 extends the pattern to mobile. React Native covers the last major platform gap in this category.

---

**[Tweet 5]**
The feedback-on-canvas feature is worth separating from the mobile story.

Previously: design feedback lived in Figma comments or Jira. The feedback artifact is divorced from the thing you're editing. You move between contexts constantly.

Hexby v0.4: pin comments directly on the running app screen. Make changes from the same surface. Resolve the pin in place.

This is the Inflight pattern (Oct 21: prototype feedback → MCP → coding agent) but at the native production canvas layer, with no MCP translation step.

---

**[Tweet 6]**
Design mode from v0.3 deserves a callout in this context.

You can edit spacing, colors, typography, layout on the canvas without prompting the AI. Supported edits save back to real code immediately.

The distinction Hexby draws in their docs:
→ Adjust a color, padding, corner radius? Design mode.
→ Add a new section, interaction behavior, data? AI Agent.

This is progressive disclosure at the interaction layer. Direct manipulation for precision; AI for complexity. Same two-mode principle as Adobe's Claude plugin (Sep 26).

---

**[Tweet 7]**
Honest caveats:

→ Hexby is Mac-only. Linux users are excluded; check the roadmap before committing.
→ Design mode's supported edits are well-defined (spacing, colors, typography, fills, layout). Git/file-system-dependent changes still go to AI.
→ "Start from scratch" bootstraps the project — your design system still needs to be in the codebase for the canvas to find it. Pass guidelines to the agent manually if it isn't.
→ BYOA model: Hexby is the canvas. Claude, Copilot, or another agent is the AI. Canvas quality ceiling = agent + codebase structure quality.

---

**[Tweet 8]**
The reframe:

The production-code canvas is now mobile-native. For mobile UX work specifically, this collapses a workflow that used to be:

Figma frame → handoff → dev implements → test on device → feedback in Figma/Jira → dev fixes → repeat.

Into:

Running app on canvas → edit directly or via agent → pin feedback on actual screen → resolve in-place → git diff.

The canvas isn't where you design. It's where you work.

[Hexby v0.4 · hexby.ai/releases · Nov 27, 2026]

---
