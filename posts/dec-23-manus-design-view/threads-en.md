# Topic 2: Manus Design View — Mark Tool + Visual Pointing Pattern (7th Instance)
# Platform: Threads
# Language: English
# Date: Dec 23, 2026

---

## THREADS POST

**Long-form personal reflection:**

Seven tools. Same pattern.

I've been noting this for months: every AI design or editing tool that gets serious about editing — not just generation — eventually lands on the same answer. Don't describe the region you want to change. Point to it.

This week, Manus launched Design View with a Mark Tool. Select a region in an AI-generated image, describe what you want changed, and only that region updates. Floor stays. Window stays. The specific throw you pointed at — sage green now. Done.

Previous instances I've been tracking: MagicPath let you point at canvas elements in ChatGPT to set context. Skisso lets you select a live UI element to generate a precise CSS diff for your coding agent. Ilse clicks on a React component in your running dev app to give the agent the exact file location. Onlook does the same for local apps. Hexby brought it to mobile. Tencent Miora added circle-and-describe to multi-modal creative production.

Manus is the seventh instance. And it closes the arc on AI image editing.

The pattern is fully confirmed: selection is the editing interface for AI tools. Text prompts work for creation. For modification — especially the "keep everything else exactly the same" kind of surgical edit — selection is the answer across every surface.

There's a subtler thing in the Manus implementation worth flagging: batch editing. Mark multiple regions, add an instruction for each, send all at once. This isn't just speed. It's about batching judgment into a single decision step. You make all your calls in one pass rather than reacting to each change separately in a roundtrip. That's a meaningfully different workflow pattern.

The mobile angle is new territory too. Hold to mark, voice to instruct, batch on mobile. AI image editing that works from your phone, anywhere, by voice. That's a different context than a designer at a desk, and a genuinely different client base than the professional Figma-and-desktop set.

The honest caveat: Mark Tool quality depends on how well the model isolates the selected region. For simple, clearly bounded regions — excellent. For complex, overlapping elements — verify the result carefully.

The "point at it" pattern is table stakes now. Any AI editing tool that still asks you to describe a region in text has fallen behind.

---

**Short punchy take:**

Seven AI tools. Same answer. Selection over description when editing.

Text prompts for creation. Visual pointing for modification.

That distinction is architecture now.

---
