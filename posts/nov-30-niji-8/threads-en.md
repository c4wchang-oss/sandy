# Topic 2: Niji 8 — Character Consistency Moves from Text to Reference Image
# Platform: Threads
# Language: English
# Date: Nov 30, 2026

---

## THREADS POST

**Long-form personal reflection:**

Brand illustration has always had a character consistency problem. If you're making a campaign with 20 scenes featuring the same character, you need them to look like the same person across all 20. Text-to-image tools have been genuinely bad at this.

Niji 6 (2024) solved it with cref: pin a reference image, keep the character. Niji 7 (early 2026) dropped cref and tried a different approach — same words, same character. Literal prompt interpretation as consistency mechanism. It mostly worked if you were disciplined enough to repeat the exact description every time.

Niji 8 launched this week with a deliberate reversal. The same text prompt now produces variety — that's by design, not a regression. And character consistency moves to the edit feature: a reference image you maintain. The workflow: generate a character you like → save it as your character reference → for each new scene, attach the reference → prompt the edit model to place your character in a new background. Best with two images (character sheet + target background).

What struck me: Luma shipped their Character Library last week (Nov 25) — @character as a named brand asset, same formal level as a wordmark. Face, body, wardrobe, expressions all stored as a named resource. For video character consistency. And now Niji 8 arrives this week with the same underlying principle for illustration. A character's face is a visual asset, not a text description. Two platforms, one week, same conclusion arrived at independently.

The honest thing to say about the consistency claim: Midjourney's launch video is vendor-produced best-case footage, and I can see the character's hair bun drifting between shots. Edit limits and GPU cost are entirely undocumented. The independent evidence isn't there yet. If you're building a production workflow on this, test it properly before committing.

The practical implication for Niji 7 users: prompt-locked consistency breaks in Niji 8 by design. This is a workflow migration, not just a feature addition.

---

**Short punchy take:**

Niji 7 bet that text could replace a reference image for character consistency.
Niji 8 bet the opposite.

Same conclusion Luma published for video last week: a character's face is a visual asset, not a text description.

Your illustration brief changed: "here's the character sheet" is now the starting point, not "here's a paragraph describing what they look like."

---
