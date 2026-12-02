# Topic 1: Storybook 11 — 你的 Component 文件現在直接決定 Agent 的輸出品質
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 2, 2026

---

## THREADS POST

**Long-form personal reflection:**

Storybook 11 昨天發布，定位是「agent experience」：官方 skills 支援 Claude Code 跟 Codex、UI review page、比 v10 小 29%、context delivery 快 19 倍。

表述是準確的。但它沒說清楚更根本的結構性重點。

Agent 需要關於你的 component 的 context 才能建構出好的 UI——包含 props、使用範例、stories、你的團隊記錄的 edge case。沒有這些，它就自己發明。那個「看起來差不多」但 disabled state 完全不對的 button。那個跟你設計系統毫無關係但看起來能用的 card。

Storybook 11 skills 讓 agent 在動任何檔案之前，先存取這些 context。每個 prompt 提升 4% 的 component 復用率，在完整的 10-prompt session 中累積成 1.5 倍的改善。我今年一直在追蹤 brief quality = quality ceiling 這個問題。這就是同一個問題，現在出現在 component workshop 層。

那個數字揭示的關鍵：「看起來像你的設計系統」跟「實際上是你的設計系統」的差距，現在直接正比於你的 Storybook 文件有多好。沒有涵蓋 edge case 的 stories → agent 輸出也不涵蓋 edge case。`/component-docs` skill 只有在你的 stories 夠準確時才有用。

如果你一直把 Storybook stories 當作「有空再補」——現在值得重新評估這個優先順序。

`/ui-review` 是我最關注的信任架構細節。不是 AI review 你的工作，是你 review AI 改了什麼——而且是在 agent 已透過測試自我驗證之後。Build → agent 測試 → 人類審查視覺影響。人類判斷在 ceiling，不是在 floor。

還有一個誠實的技術重點：比 v10 快 19 倍的 context delivery，部分原因是 context window 有成本。如果你有 400 個命名混亂、文件不完整的 variant，那 400 個 token 在每次 agent session 中都是雜訊。整理 component 文件現在也是在降低你的 AI 帳單。

Constraint doc stack 現在每一層都完整了：AGENTS.md 管 agent code 行為、CLAUDE.md 管 agent 本身的行為、design.md 管視覺/token 約束、Library guidelines.md 管 Figma 裡的設計系統元件、Storybook AGENTS.md 管 component workshop。你的 AI 輸出品質 floor，由這個 stack 中最弱的一層決定。

floor 一直都在。Storybook 11 關上了最後那扇窗。

---

**Short punchy take:**

「為什麼 agent 一直自己發明 component？」這個問題現在有答案了。答案是：你的 Storybook stories 還不夠好。這是你可以去修的事。

---
