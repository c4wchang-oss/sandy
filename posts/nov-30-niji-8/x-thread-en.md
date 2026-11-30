# Topic 2: Niji 8 — Character Consistency Moves from Text to Reference Image
# Platform: X (Twitter) Thread
# Language: English
# Date: Nov 30, 2026
# Source: nijijourney.com/blog/niji-8 — Nov 24, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Midjourney released Niji 8 this week.

The important design decision isn't the speed, the HD quality, or the improved spatial reasoning.

It's this: they deliberately made the same text prompt produce different characters.

Then built the edit feature to lock them.

🧵

---

**[Tweet 2]**
Quick history to understand why this matters.

Niji 6 (2024): had cref — a character reference setting. Pin a reference image, keep the character.

Niji 7 (early 2026): dropped cref. Tried a different approach: same text = same character. Literal prompt interpretation as consistency mechanism.

Niji 8 (Nov 24): drops prompt-locked consistency intentionally. Same words now give variety — by design. Character consistency moves to the edit feature: a reference image you keep.

---

**[Tweet 3]**
How the edit feature works:

1. Generate your character. Find one you like.
2. Save that image as your character reference sheet.
3. For each new scene: open Quick Edit on a finished image → attach the reference → prompt "take the character from image 1 and put it into image 2."
4. The model poses your character into the new background while maintaining consistency.

Best setup: two images. Image 1 = character sheet (sharp, good lighting). Image 2 = target background/scene.
One image also works, but gives less control.

---

**[Tweet 4]**
Why this matters from a brand illustration standpoint.

The character bible used to be a text document:
"lime green hair, single bun, blue eyes, athletic build, school uniform, slight fang."

You'd paste that into every prompt and hope Niji 7's literal reading kept it steady.

Niji 8's answer: the character bible is an image you maintain. The reference image is the source of truth. Not the description.

This is reference-beats-description applied to character identity in illustration.

---

**[Tweet 5]**
This maps directly to what Luma shipped last week (Nov 25) with their Character Library.

Luma: @character = face as a named, reusable brand asset. Same formal level as a wordmark. Character Library stores face/body/wardrobe/expressions → agent uses library as source of truth for every scene.

Niji 8: character sheet reference image = the character's identity document. Lock with image, not with text.

Same principle. Two platforms. One week. Illustration and video converging independently on: a character's face is a visual asset, not a text description.

---

**[Tweet 6]**
An important caveat on what Niji 8 changed, specifically for Niji 7 users.

Niji 7 relied on prompt-locked consistency. Same words = same look. Many users built workflows on this.

Niji 8 deliberately breaks it. Same words = variety. The blog is explicit: "Niji 7 aesthetics combined with Niji 6 variety."

If you built a character-consistent illustration workflow on Niji 7 text prompts: that workflow needs to change. The character reference image is now the character.

That's a workflow migration, not just a feature addition.

---

**[Tweet 7]**
Honest caveats:

→ Consistency claim rests on Midjourney's own launch video (17 scenes, same character). Zero independent testing at scale as of this writing.
→ Character drift is visible in the launch video itself: the hair bun comes and goes between shots.
→ Edit limits and GPU cost: entirely undocumented. Omni Reference previously used 2× GPU time on V7. Watch your plan's usage before building a full sequence on edits.
→ Character sheet quality = output quality ceiling. Blurry or inconsistently lit reference → weaker results every time.
→ Niji 8 is Midjourney's paid product. No free tier.

---

**[Tweet 8]**
The reframe:

Niji 7 bet that text could replace a reference image for character consistency.
Niji 8 bet the opposite.

For brand illustration work, the practical implication is clear: start building your character asset library now. The reference image is the character. The text description is the scene instruction.

Your illustration brief changed: "here's the character sheet, now put them in this scenario."

[Niji 8 · nijijourney.com/blog/niji-8 · Nov 24, 2026]

---
