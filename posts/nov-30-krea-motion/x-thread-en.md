# Topic 1: Krea Motion — Code-Driven Motion Graphics, Not Diffusion
# Platform: X (Twitter) Thread
# Language: English
# Date: Nov 30, 2026
# Source: krea.ai/motion + krea.ai/docs/changelog — Nov 26, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Krea Motion launched this week.

It's a motion graphics editor powered by a code reasoning model (Fable 5.2).

Not a diffusion video model.

That's not a footnote. It's the entire architecture decision.

🧵

---

**[Tweet 2]**
Before the feature list, one important distinction.

AI motion work splits into two fundamentally different types:

**Video generation:** Footage, B-roll, storytelling sequences. Diffusion models (Kling, Seedance, Veo 3) are good here.

**Motion graphics:** Animated titles, kinetic text, UI demos, data charts. These are structured, geometric, text-dependent layers.

Diffusion models are bad at the second category — temporal drift and geometric warping destroy the precision you need most.

Krea Motion is built for the second category.

---

**[Tweet 3]**
The architecture decision: Fable 5.2 (code reasoning model) under the hood, not diffusion.

Animation written as code:
→ No temporal drift (each frame is computed, not approximated)
→ No geometric warping (shapes stay shapes)
→ Text renders correctly (literal, not synthesized)

This is why it handles animated titles, callouts, UI mockup animations, and data charts. These layers need code precision, not diffusion approximation.

---

**[Tweet 4]**
What it ships with:

- Animated title presets (kinetic typography for social, launch, announcements)
- UI-style animation presets (interface mockup animations, demo flows)
- Animated chart presets (data visualization in motion)
- MP4 and keyframe exports
- Templates with "Edit in Claude" directly
- MCP-scriptable: up to 5 Motion exports at once from Krea MCP

The presets aren't just speed shortcuts. They encode structured workflows for common motion graphic types — same constraint-first principle as Layoza (71 motion mechanics) but applied to the structured-output layer specifically.

---

**[Tweet 5]**
The MCP-scriptability deserves its own callout.

Up to 5 Motion exports at once via Krea MCP, scriptable from Claude Code or Cursor.

What this enables: motion graphics as a step in an agent workflow, not only a human-facing editor.

You could write: "for each of these 5 product screens, generate an animated title + data chart intro using the launch preset → export MP4."

That loop closes at the structured motion layer. Diffusion video couldn't do this reliably — too much drift per run.

---

**[Tweet 6]**
Where Krea Motion fits in the motion tooling arc:

Jitter AI Opus 5.5 (Oct 3): high-capability animation with editable layers
Figma Motion custom styles (Oct 6): named motion tokens at library scale
Layoza (Oct 19): 71 niche-aware mechanics, structured constraints for web design motion
Krea Motion (Nov 26): code-driven structured motion graphics for the layers video AI handles badly

Each fills a different layer. Krea Motion specifically targets: "I need an animated title for a social post and a UI demo animation." Not "I need video footage."

---

**[Tweet 7]**
Honest caveats:

→ Free to try, but commercial license requires a paid plan (Basic = $9/mo). Free tier's commercial license position is officially unstated.
→ Cost per generation: Krea hasn't published whether Motion draws from your compute unit allowance or at what rate. "Free to try" ≠ a usable daily allowance without knowing the meter.
→ Limited documentation at launch. Export specs, duration limits, aspect ratios: not published.
→ Not a full motion design tool. Complex motion design, character animation, compositing: still After Effects or Jitter territory.
→ Krea MCP exports: up to 5 at once. Parallelism is the value, not unlimited scale.

---

**[Tweet 8]**
The reframe:

The question for AI motion work isn't "can it make videos?"

It's: which layers of your motion work need temporal accuracy, and which need creative generation?

For footage → diffusion video models.
For structured motion (titles, UI demos, charts, kinetic text) → code-driven generation.

Krea Motion is the clearest example yet of a tool designed around that distinction rather than trying to cover both.

[Krea Motion · krea.ai/motion · Nov 26, 2026]

---
