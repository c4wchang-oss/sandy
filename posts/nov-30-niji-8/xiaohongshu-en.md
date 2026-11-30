# Topic 2: Niji 8 — Character Consistency Moves from Text to Reference Image
# Platform: Xiaohongshu (Little Red Book)
# Language: English
# Date: Nov 30, 2026

---

## XIAOHONGSHU POST

**Niji 8 is out — here's the design decision that matters for brand illustration**

Midjourney released Niji 8 on November 24. The headline features (speed, HD quality, improved spatial reasoning) matter, but the architectural decision that changes how you work is different. Here's what actually changed and why.

---

**What changed: character consistency architecture**

**Niji 6 (2024):** Had cref (character reference) — pin a reference image, keep the character.

**Niji 7 (early 2026):** Dropped cref. Replaced it with literal prompt consistency: same words = same character. Relied entirely on the model reading text literally.

**Niji 8 (Nov 24):** Drops prompt-locked consistency intentionally. Same words now give variety by design. Character consistency moves to the edit feature: a reference image you maintain and attach.

This is the same architectural bet Niji 6 made, but with a better edit model and without the separate cref parameter.

---

**How the edit feature works**

1. Generate a character you like — just describe them and generate until you find the right look.
2. Save that image. This is now your character reference sheet.
3. For each new scene: open Quick Edit on a base image → attach your character reference → describe the pose and background.

Best setup:
→ Image 1: your character sheet (sharp, good lighting, clear details)
→ Image 2: the background or scene you want them in
→ Prompt: "take the character from image 1 and put them into image 2"

One image also works. Two images give more control.

---

**Why this matters for brand illustration work**

Before Niji 8, maintaining character consistency across 20 campaign scenes required:
→ Writing a precise text description of every physical detail
→ Pasting that description into every prompt
→ Hoping the model interpreted it the same way each time
→ Manually selecting and re-generating when it drifted

Niji 8's approach:
→ You have one reference image that IS the character
→ Attach it to any scene prompt
→ The model uses the visual as the source of truth, not your text description

The character bible is now an image file, not a word document.

---

**How this connects to what Luma shipped last week**

Luma Character Library (Nov 25) — same week, same principle, different medium:
- @character = face as a named brand asset, same level as a wordmark
- Upload a few photos, store face/body/wardrobe/expressions as named resource
- Agent uses library as source of truth for every video scene

Both platforms arrived at the same conclusion independently: for character consistency, visual reference beats text description. The character's face is a visual asset you manage, not a prompt you repeat.

---

**Who this changes workflows for**

**Start a character asset library now if you:**
→ Create brand illustration campaigns with recurring characters
→ Build educational or explainer content with consistent characters
→ Make social content featuring brand mascots or personas

**Migration warning for Niji 7 users:**
If you built character consistency on prompt text: that breaks in Niji 8 by design. Same words = more variety. Your workflow needs to adopt the edit feature + reference image instead.

---

**Honest caveats**

- Consistency claim rests on Midjourney's own launch video (17 scenes). No independent testing at scale yet.
- Character drift is visible in the launch video — hair bun inconsistency between shots.
- Edit limits and GPU cost: entirely undocumented. Watch your plan usage before building a full sequence on edits.
- Character sheet quality = output quality ceiling. Blurry or inconsistently lit reference = worse results every time.
- Niji 8 is paid only. No free tier.
- Two-image setup works best; one image gives less control.

---

**The reframe**

Niji 7 bet that text could replace a reference image for character consistency.
Niji 8 bet the opposite.

For brand illustration, the practical takeaway: the reference image is the character. The text description is the scene instruction. Brief quality = reference image quality.

#Niji8 #Midjourney #BrandIllustration #AIIllustration #CharacterDesign #AIDesignTools #UXDesign #CreativeAI #DesignWorkflow #SeniorDesigner

---
