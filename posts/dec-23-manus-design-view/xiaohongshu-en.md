# Topic 2: Manus Design View — Mark Tool + Visual Pointing Pattern (7th Instance)
# Platform: 小紅書 (Xiaohongshu)
# Language: English
# Date: Dec 23, 2026
# Format: Tutorial / Pattern Roundup

---

## XIAOHONGSHU POST

**Title:** Every serious AI image editor now has a "point at it" mechanic — here's why

---

Manus launched Design View on Dec 22. It's powered by Google Nano Banana Pro and adds surgical image editing to Manus's agent workflow. The headline feature: a Mark Tool that lets you select a region in an AI image and describe the change — only that region updates, everything else holds.

This is the seventh time I've seen this same pattern land independently. Here's the full tracker:

**The 7-tool visual-pointing pattern:**

① MagicPath (Oct 2026)
Point at a canvas element in ChatGPT → it becomes the context for your next message.
Surface: AI canvas

② Skisso (Oct 2026)
Select any element on a live website → generates a precise CSS diff for your coding agent.
Surface: Live production UI

③ Ilse (Oct 2026)
Click on a React component in your running dev app → agent gets exact file path + line number.
Surface: Running dev app

④ Onlook (Nov 2026)
Same as Ilse, for local-first production apps.
Surface: Local app

⑤ Hexby v0.4 (Nov 2026)
Mobile UI layer — press and hold to select on a running React Native app.
Surface: Mobile app

⑥ Tencent Miora (Dec 2026)
Circle-and-describe in multi-modal creative production.
Surface: Multi-modal creative

⑦ Manus Design View (Dec 2026)
Mark Tool — select region in AI image → only that region changes.
Surface: AI image editing ← new

**Why this keeps converging:**

① Description = ambiguous. "Change the cushion in the upper left" might mean different things to you and the AI.
② Selection = precise. The region is the brief. No translation layer.
③ This pattern holds across canvas, live CSS, dev app, mobile, multi-modal, and now AI image editing.

**What's new in Manus:**

Batch editing: mark multiple regions at once, add an instruction to each, send all together. This batches your judgment into one decision step instead of a roundtrip per change.

Mobile: press-and-hold to mark, voice input for instruction. AI image editing from your phone, anywhere.

**Honest caveats:**

→ Mark Tool quality depends on model's region isolation capability — clear boundaries = great; complex overlapping elements = verify
→ Design View is integrated into Manus agent workflow, not a standalone tool
→ Powered by Nano Banana Pro — same caveats as the model (good for clearly bounded regions, verify complex compositions)

**The reframe:**
Text prompts = for creating something new.
Visual selection = for editing something that exists.

This distinction is now architecture. If your AI editing tool can't do it, it's behind.

#ManusAI #AIImageEditing #AIDesignTools #UXPattern #DesignWorkflow #NanoBanana #SeniorDesigner #AITools

---
