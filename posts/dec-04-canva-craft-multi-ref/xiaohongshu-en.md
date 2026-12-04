# Topic 2: Canva Craft Multi-Reference Image Generation
# Platform: 小紅書 (Xiaohongshu)
# Language: English
# Date: Dec 4, 2026
# Format: Tutorial / Analysis

---

## XIAOHONGSHU POST

**Title:** Canva Craft's new 12-reference feature changes what "brief" means in AI image design

---

Canva Craft just shipped multi-reference image generation. Here's what the architecture actually does, and what it means for your brand design workflow.

**What it actually does (not what the press release says):**

Most AI image tools "restyle" your reference — they look at the aesthetic and approximate it in the output.

Craft does something different: it plans around your references before it generates.

It reads each image, breaks it into parts (product, logo, text, background, pattern), names and positions each part, then decides what to keep/edit/remove. New elements get planned into the same layout. Then, and only then, it renders.

Craft plans before it creates.

**What you can actually do with 12 references:**

① Take a product from image 1, a prop from image 2, a texture from image 3 — compose them into one scene

② Change only one element (new background, different color) while keeping everything else exactly as-is

③ Use sketches as layout references + photos as visual references simultaneously

④ Brand kit as reference set: logo + product shots + palette + inspiration images all in one prompt

⑤ Surgical campaign iteration: one image approved, adjust one region only for a different market

**Why the "plan-then-render" architecture matters:**

Previous pattern: reference → model approximates overall aesthetic → one output
New pattern: 12 references → model assigns roles and positions → composition plan → rendered output

The model understands that the bottle comes from ref 3, the glass from ref 7, the new headline is not in any reference. That's information architecture at the composition planning layer.

**What also changed: Magic Layers + API**

Magic Layers turns the output into editable elements in Canva (move, change text, adjust layers). Not a flat JPEG.

Multi-reference is now available via public API — brand teams can build automated campaign production pipelines with this.

**Honest caveats:**

→ Brief quality = curation quality: 12 blurry, inconsistent refs = 12 noisy inputs — your photography quality sets the ceiling
→ 2K resolution output — not editable design structure (use Linearity Vector 1.0 for structured brand assets)
→ Magic Layers = editable in Canva, but no Figma variable token binding
→ The planning model understands role and position — complex overlapping references can still produce errors

**The reframe:**

Before: "Here's one reference image so the AI understands the vibe."
After: "Here are 12 reference images — each one plays a specific named role in the composition."

The brief isn't what you type. It's what you curate and upload.

#CanvaCraft #AIDesign #AIImage #UXDesign #BrandDesign #DesignWorkflow #AIWorkflow #ProductDesign

---
