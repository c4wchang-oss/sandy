# Topic B: Figma APAC Survey — Threads (English)

---

## Long-form

Figma published their APAC survey this week. The number I haven't been able to stop thinking about is 47%.

47% of developers said AI tools failed to properly account for the context of existing designs.

This isn't a startup publishing research to sell you a competing product. This is Figma — the company whose revenue model depends on your AI credit usage — publishing data showing that half their users find AI doesn't correctly handle design context. That means the problem is real enough that they can't ignore it.

Their VP APAC summarized it with a customer quote: "Fast, fast, fast — and then slow." Initial development is fast. The last 20% — getting the output to actually fit the existing product — takes considerably more time than expected. 62% said they needed 6–10 additional revision rounds.

I've been writing about this all year as the brief quality problem. AI generates confidently. But if it's generating into a vacuum — no design system context, no component inventory, no documented interaction patterns — it produces something that looks polished and passes a visual check. It doesn't match what your product actually is. The revision rounds are the tax you pay to close that gap.

The diagnostic question that actually matters isn't "does AI save time?" It's "does AI save time end-to-end, per task type?" Measure the generation step, sure. But also measure the verification step and the correction step. For tasks where design context is well-documented and machine-readable, the end-to-end time is probably faster. For tasks where the context lives in someone's head or in a Notion doc agents can't parse, the data is showing it often isn't.

The investment that moves that revision count isn't buying more AI credits. It's making your design system readable. DESIGN.md, Specs, constraint documents, component documentation with explicit usage rules — that's the work. It's unglamorous and it doesn't have a flashy product launch. But it's the difference between AI that generates what you need and AI that generates something you spend two weeks correcting.

Figma knows this. It's why they're shipping Specs, why they care deeply about design system context in agent workflows, why they published this data. The honest conversation is: generation speed is real, but it's not the bottleneck anymore. Context quality is.

---

## Short punchy take

27% of developers told Figma that AI tools made their launch time longer, not shorter.

Figma published it. The same company that bills you per AI credit.

The honest read: the generation step is fast. The verification and correction steps are not. And the gap between them is exactly the size of your design system's illegibility — how much of your design context your agents can't read.

That number has a fix. It's just not the one that generates a headline.
