# Topic 1: Storybook 11
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 2, 2026
# Format: Opinion/Tutorial

---

## XIAOHONGSHU POST

**標題：** Storybook 11：為什麼你的 component 文件現在直接決定 AI 輸出品質

---

你有沒有遇過這個問題：叫 AI coding agent 建 UI，但它一直發明自己的 component 而不用你的？

Storybook 11（12/1 發布）就是在解決這個問題。而解法揭示了 AI 設計品質到底從何而來。

**更新了什麼：**

Storybook 11 完全聚焦在「agent experience」——讓你的 coding agent（Claude Code、Codex 等）在寫任何 code 之前，先連接到你的真實 component library。

關鍵 skills：
① `/component-docs` — agent 先讀取你的 component props、使用範例、stories
② `/write-stories` — 捕捉所有狀態包含互動行為
③ `/test-stories` — 在真實瀏覽器跑 + 內建 a11y 檢查
④ `/ui-review` — 在 agent 自我驗證後，你來審查它視覺上改了什麼

**最重要的數字：**

每個 prompt 提升 4% 的 component 復用率，在完整 session 中累積成 1.5 倍改善。

這個數字的意思是：「看起來像你的設計系統」跟「實際上是你的設計系統」的差距。

**Brief quality 核心洞見：**

Storybook skills 只有在你的 stories 夠好時才有用。如果你的 component 文件沒涵蓋 edge case，agent 的輸出也不會涵蓋。

那個你說「有空再補」的 component 文件？現在是你 AI 的主要品質輸入。

**正確的信任架構：**

`/ui-review` 不是 AI 幫你 review 你的工作。
是你 review AI 改了什麼，而且是在它已經自我測試之後。

Build → Agent 驗證 → 人類審查視覺影響。
人類判斷在 ceiling，不是在 floor。

**誠實的注意事項：**
→ Skills 只有在你的文件品質夠好時才有用
→ 400 個命名混亂的 variant = 400 個 token 的雜訊。好文件 = 更低的 compute 成本
→ 對已有成熟 Storybook 設定的專案效果最明顯——全新專案需要先安裝設定

**更大的格局：**

塑造你 AI 輸出品質的 constraint doc stack，現在在你的 design-to-code pipeline 每一層都完整了。最弱的文件層決定你的 floor。

如果你的 Storybook stories 有 18 個月沒更新過，現在你知道為什麼這很重要——不只是 DX 的問題了。

#Storybook #設計系統 #AI設計 #UIDesign #前端開發 #AIWorkflow #UXDesign #ComponentDocs

---
