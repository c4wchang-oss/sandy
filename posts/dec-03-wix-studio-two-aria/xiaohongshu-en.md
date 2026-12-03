# Topic 1: Wix Studio Two + Aria 2.0
# Platform: 小紅書 (Xiaohongshu)
# Language: English
# Date: Dec 3, 2026
# Format: Opinion + Practical

---

## XIAOHONGSHU POST

**Title:** Wix's new AI update exposes a gap most design teams don't know they have

---

Wix Studio Two launched Dec 1. The core is Aria 2.0, a web production AI agent. The interesting part isn't the AI — it's what the architecture requires from you.

**What "Aria Skills" actually does:**

Skills are saved instruction files you write for Aria — your agency's design standards, layout rules, brand constraints, accessibility requirements. Aria reads them on every project. It's the same constraint-document architecture that's appeared in Figma, Framer, Webflow, and Notion. Now it's in a web production canvas for agencies.

**The brief-quality gate: Plan Mode**

① Turn on Plan Mode for a new client project
② Aria asks questions to fill gaps in the brief
③ Aria generates 3 homepage directions with shared visual language
④ Client chooses a direction
⑤ Build from there

This flips the default pattern. Most AI tools: generate → react → iterate → fix. Wix Plan Mode: brief → options → choose → generate. The order matters.

**What the brand brief should contain:**
→ Logo files (Aria reads them directly)
→ Product/lifestyle photos
→ URL of a site whose look and feel you like (visual reference, not content to copy)
→ Filled-in questionnaire or brand deck
→ Any written brand guidelines

**The one constraint you need to know:**

One Skill per request. You cannot stack multiple Skills on a single prompt. If you have layout rules AND brand color rules AND accessibility rules as three separate Skills, only one will apply per prompt.

The practical fix: consolidate related rules into one comprehensive Skill. This requires upfront investment. But it also means lazy or fragmented Skills documentation produces lazy AI output — and you won't see a failure message, just mediocre results.

**What "open architecture" means in practice:**
→ Standard React code output — not Wix-proprietary
→ Import projects from other tools; export back
→ Deploy on Wix infrastructure or take the code elsewhere
→ Connect any AI tool you already use

**Honest limits:**
→ Aria can produce unexpected or inaccurate results (Wix's own words)
→ Always build a review step before publishing
→ Skills are account-level, not project-level — team governance needs design
→ One-skill-per-request is a real constraint on complex multi-rule briefs

**The reframe for agency designers:**

Your Aria output quality = your Skills quality. Skills quality = how well you've documented your agency's design standards. If you've never written them down formally, Aria will generate to its own defaults. The first step isn't learning Aria. It's writing the constraint documents.

#UXDesign #AIDesign #WixStudio #AgencyDesign #DesignTools #AIWorkflow #ProductDesign

---
