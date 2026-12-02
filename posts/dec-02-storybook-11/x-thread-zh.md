# Topic 1: Storybook 11 — 你的 Component 文件現在直接決定 Agent 的輸出品質
# Platform: X (Twitter) Thread
# Language: Traditional Chinese
# Date: Dec 2, 2026
# Source: storybook.js.org/blog/storybook-11 — Dec 1, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Storybook 11 昨天發布。
他們說這是「agent experience」。

實際上的故事是：你的 component 文件現在是你的 agent 的 quality ceiling。

🧵

---

**[Tweet 2]**
Storybook skills 讓 agent 在動任何 code 之前，先存取你的 component library：

- `/component-docs` — props、使用範例、stories
- `/write-stories` — 捕捉所有狀態包含互動
- `/test-stories` — 在真實瀏覽器跑 + a11y 檢查
- `/ui-review` — 你來 review 視覺改變

順序很重要。人類在最後。

---

**[Tweet 3]**
每個 prompt 提升 4% 的 component 復用率。

聽起來很小。

但在 10 個 prompt 的 session 中，累積成 1.5 倍的改善。

「看起來像你的設計系統」跟「實際上是你的設計系統」的差距，現在取決於你的 Storybook stories 有多好。

---

**[Tweet 4]**
這是沒人說清楚的 brief quality 重點：

Storybook skills 只有在你的 component 文件夠好時才有用。

沒有涵蓋 edge case 的 stories → agent 輸出也不涵蓋 edge case。

你說過「有空再補 stories」。
那個工作現在是你 agent 輸出品質的直接輸入。

---

**[Tweet 5]**
`/ui-review` 是 component 層正確的信任架構。

不是「AI 幫你做 review」。
是在 agent 已自我驗證之後，你來 review AI 改了什麼。

Build → 測試（agent）→ Review（人類）。
人類在 ceiling，不是在 floor。

---

**[Tweet 6]**
Constraint doc stack 現在每一層都有了：

AGENTS.md → agent code 行為
CLAUDE.md → agent 本身的行為
design.md → token / 視覺約束
Library guidelines.md → 設計系統元件
Storybook AGENTS.md → component workshop 層

你的 AI 輸出品質 floor = 這個 stack 中最弱的一層。

---

**[Tweet 7]**
誠實的技術重點：

比 v10 快 19 倍的 context delivery，因為 context window 有成本。

你有 400 個命名混亂的 variant？
那就是 400 個 token 的雜訊。

整理 Storybook stories 現在是在降低你的 AI 帳單，不只是改善 DX。

---

**[Tweet 8]**
結論：

Storybook 11 押注「agent 生成通用 UI」的答案不是更聰明的模型。

是更好的設計系統文件，在正確的時間以正確的格式提供。

今年每次這個押注都是對的。

[Storybook 11 · storybook.js.org · Dec 1, 2026]

---
