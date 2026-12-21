# Topic 2: Elyx 1.0 — 設計檔案成為程式碼公民
# Platform: X (Twitter) Thread
# Language: Traditional Chinese
# Date: Dec 21, 2026
# Source: Elyx launch post Dec 17, 2026 + Elyx docs + 9to5Mac Dec 17, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Sketch 共同創辦人剛推出了一個新設計工具。

它不是要取代 Figma。

它在提出一個不同的論點：問題不是 AI 品質。問題是設計活在哪個媒介裡。🧵

---

**[Tweet 2]**
Elyx 的核心論點，直接引用他們的 launch post：

「Agent 擠過一條窄小的、有速率限制的 MCP straw，把設計寫進一個 cloud silo。然後另一個 agent 再通過同一根 straw 把它吸出來實作。」

他們在說整個 cloud-silo-plus-MCP 架構就是個瓶頸。

---

**[Tweet 3]**
他們的答案：.elyx 檔案。

純文字。人類可讀。在 Git 裡 diff 清楚。住在你的 source code 旁邊，同一個 repo 裡。

設計不再是個 cloud document。它是個版本控制的文字檔案。Code review 包含設計。Design drift 是一個 git diff。

---

**[Tweet 4]**
任何 agent 都可以用的免費 CLI。沒有 MCP。沒有速率限制。沒有 vendor lock-in。

Claude Code、Codex、任何 harness——都可以直接讀寫 .elyx 檔案。沒有 tunnel。每次 session 沒有有限的 tool calls。

「每小時 12 個 MCP calls」的限制在這裡不存在。

---

**[Tweet 5]**
Jets。這是他們對 Pro 方案多 agent 模式的稱呼。

多個 agent 同時在同一個 canvas 上。每個有自己的任務。他們的游標顯示每個在 canvas 上工作的位置。

一個 jet 探索 layout。一個處理 watch screen。一個精煉 typography。沒有衝突。

---

**[Tweet 6]**
Sub-jets 更進一步。

一個 jet 可以把一個大工作的部分委派給自己的 sub-jets——每個 screen 一個、每個 component 一個——然後在它們回報的時候把工作整合在一起。

這是 coordinator-worker 架構直接內建在設計工具裡，不是貼上去的。

---

**[Tweet 7]**
我在 9 月就從概念層面討論過 Elyx——那時候還在 beta，還沒 launch。

當時的 frame 是：設計檔案格式作為 AI 整合的設計決策。每一個 MCP bridge、每一個 DESIGN.md、每一個 constraint doc，都是針對一個不是為 agent 設計的檔案格式的 workaround。

.elyx 認為修復應該在上游。

---

**[Tweet 8]**
誠實的 caveats：

→ macOS 需要 Apple Silicon + macOS Tahoe 26——不是每個設計師的機器都符合
→ 即時協作和排程功能快來了（Pro 路線圖）——現在還沒
→ React component import 可以用；完整的 code-design sync 雙向還很早期
→ 免費版 = 單一 agent；jets 需要 Pro
→ 設計生態系統還是 Figma 形狀的。.elyx 是個典範轉移的賭注，不是今天的遷移路徑

---

**[Tweet 9]**
這個在更大的 arc 裡的位置：

Canvas as context：Dessn（11 月）→ Onlook（11 月）→ Wonder（10 月）→ Hexby（11 月）→ 全都在賭 canvas 作為 production context。

Elyx 的賭注不同：跳過 canvas-as-service 層。把設計放進檔案系統。和程式碼同一個地方。不需要翻譯層。

---

**[Tweet 10 — CTA]**
Sketch 共同創辦人在做 Elyx 不是巧合。

他們建了第一個讓設計檔案感覺像真正的軟體 artifact 的工具。.elyx 是從不同角度對同一個問題的第二次嘗試。

未來是有 agent 存取的 design-in-the-cloud，還是跟程式碼並排的 design-in-the-repo？

兩艘船都已經啟航。值得看哪艘先靠岸。

