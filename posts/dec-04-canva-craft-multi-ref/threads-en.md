# Topic 2: Canva Craft Multi-Reference Image Generation
# Platform: Threads
# Language: English
# Date: Dec 4, 2026

---

## THREADS POST

**Long-form personal reflection:**

Canva Craft just shipped multi-reference image generation, and the architecture is worth understanding precisely.

Previously: one reference image. Style influence. The model interprets the aesthetic of that one image and applies it to your prompt.

Now: up to 12 reference images. Each one gets analyzed. Each one gets broken into parts — product, logo, text, background, pattern. Each part gets a name and a position. The model decides what to keep, what to edit, what to remove. What's new gets planned into the same spatial layout. Then, and only then, does rendering happen.

Craft plans before it creates.

That phrase matters because it describes a fundamentally different architecture from "restyle reference." Craft is running composition IA on your reference set before generating a single pixel. It knows the bottle comes from image 3. The glass from image 7. The pattern from image 11. The headline is new. When you ask for a new background, it knows exactly what "kept" means and what can change.

The "reference beats description" pattern I've been tracking since September just leveled up. The arc was: one reference image → better than a text description of a style. This is: 12 reference images × composition planning step = the reference IS the specification, not a hint.

The editable output story closes this. Magic Layers turns the generated image into individually addressable elements in Canva. The result is a working design, not a flat JPEG.

Honest caveat: Brief quality is now curation quality. 12 blurry, inconsistently lit product shots = 12 noisy inputs. The model's planning step starts from whatever you upload. If your brand photography isn't consistent, the composition starts from an inconsistent foundation. Same pattern as LoRA fine-tuning (Krea 3, Oct 29): the brief is the training data, and here the brief is the reference set.

Also: this is 2K pixel output with Magic Layers for editability. If you need the design structure layer — editable text as text objects, brand variable colors, vector paths — that's what Linearity Vector 1.0 is for. These are complementary tools serving different production stages.

---

**Short punchy take:**

Canva Craft 現在接受 12 張 reference 圖，每張都被分析、命名、定位，然後規劃版面後才生成。Reference 不再是風格提示，它是版面構成的規格文件。Brief 品質 = 素材整理品質。

---
