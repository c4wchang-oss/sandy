# Topic 1: Hexby v0.4 — Mobile Enters the Production-Code Canvas
# Platform: Xiaohongshu (Little Red Book)
# Language: English
# Date: Nov 29, 2026

---

## XIAOHONGSHU POST

**Hexby v0.4 ships React Native + Expo — the mobile UX feedback loop just changed**

Mobile was the last major gap in the "canvas = production codebase" pattern. Hexby v0.4 (Nov 27) closes it. Here's the breakdown of what's new and what it means for how mobile UX work actually flows.

---

**What is Hexby (quick context)**

Hexby is a production-code canvas — a desktop app (Mac) that runs your actual codebase and puts a design-and-AI editing layer on top of it. Changes made in Hexby are real code changes in your git repo. Not mockups. Not Figma files.

Previous versions supported web frameworks (React, Next.js, Angular, Vue, Nuxt, HTML/CSS). v0.4 adds mobile.

---

**What's new in v0.4:**

1. **React Native + Expo support** — Preview, edit, and review your mobile UI in Hexby, same workflow as web. Design mode (visual controls) + AI chat + branch reviews now available for mobile screens.

2. **Start from scratch** — Choose a framework (Next.js, React, Angular, Vue, HTML/CSS, or React Native), describe your idea, and build it with your AI assistant. Canvas is now a starting surface, not only an editing one.

3. **Feedback pins on canvas** — Review comments appear as pins directly on your running app designs. Make changes via chat, annotations, or Design mode. Resolve each comment when done.

---

**Why feedback pins are the most useful feature here**

The mobile UX feedback loop before Hexby typically looked like:
→ Figma frame → dev implements → test on simulator or device → screenshot + comments in Figma or Jira → dev fixes → repeat

With Hexby v0.4:
→ Running app on canvas → pin comment on the specific UI element → make change in same place (Design mode or AI chat) → resolve pin → next

The feedback artifact lives where the edit happens. No context switch. No "open Figma, find the right frame, leave comment, tag developer, wait."

---

**How Design mode works (and when to use it vs AI)**

Design mode is a panel of Figma-like controls that edit your app visually without prompting the AI. Changes save to code immediately.

Use Design mode when:
- Adjusting a color, padding, corner radius, or font size
- Reordering existing elements
- Fixing spacing across a layout

Use AI Agent when:
- Adding a new section or screen
- Adding interaction behavior or data loading
- Applying a change across multiple screens
- Anything that requires understanding the broader component structure

This two-mode distinction avoids the "ask AI to change one padding value" problem that wastes tokens and breaks unrelated things.

---

**The BYOA model: what it means in practice**

Hexby is the canvas. You bring your own AI agent (Claude, GitHub Copilot, etc.). The agent uses your subscription.

This means:
- Output quality = canvas quality × agent quality × codebase structure
- If your codebase has inconsistent component naming, the agent will reflect that confusion
- You can pass design guidelines to the agent manually, but it's your job to maintain that context
- The canvas makes design system gaps visible faster than they'd surface otherwise

---

**Honest caveats:**

- Mac-only. Linux users excluded entirely.
- Design mode supported edits are well-defined — complex structural changes still go to AI.
- "Start from scratch" bootstraps the project; your design system needs to be in the codebase for the canvas to find it.
- v0.4 is early — React Native support is new and may have rough edges.
- Not free: Hexby is a team product with pricing.

---

**Who this is relevant for right now:**

Teams doing active mobile UI iteration on an existing React Native or Expo codebase who want to tighten the design-build-review loop. Particularly useful when the bottleneck is feedback round-trips between design and engineering.

For new project exploration: "Start from scratch" is a credible alternative to building in Expo Snack or a vibe-coded sandbox, especially if you want the output to actually land in a production repo.

#Hexby #ReactNative #MobileUX #ProductionCanvas #AIDesignTools #UIDesign #DesignWorkflow #BYOA #UXDesign #AITools

---
