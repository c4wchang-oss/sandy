# X Thread — Origami Studio：開源 + MCP 預設開啟
# Dec 24, 2026 | Accent: Rose #F43F5E

---

1/ Meta 把 Origami Studio 開源了。

但最值得注意的不是授權條款。
而是哪個功能預設就開啟了。

---

2/ Origami Studio 是 Meta 內部用了超過 10 年的原型工具。
Facebook、Instagram、Messenger、WhatsApp 的互動設計，都在這裡做的。

現在在 GitHub 上，Apache 2.0。
790,000 行程式碼，一個 commit，沒有歷史紀錄。

---

3/ 他們在 11 月加入了 MCP 支援（v233）。
現在原始碼也公開了。

MCP server：預設開啟。
測試用的 sample client：Claude Code。

---

4/ Agent 可以對 Origami 做什麼？

→ 讀取 patch graph（互動邏輯圖）
→ 導航到特定的 patch 和 layer
→ 編輯（新增、刪除、改名、重新連線）
→ 讀取原型的 live 數值 + Viewer 截圖
→ 重啟原型

每次 agent 的編輯 = 一個 undo step。⌘Z 完全有效。

---

5/ Origami 的互動不是用程式碼寫的。
是用視覺化的 patch graph 接線的。
狀態、手勢、時序、邏輯——全部在圖上。

Agent 讀它、解釋它、修改它。
互動規格和原型是同一份文件。

---

6/ 這翻轉了一般 AI 原型工具的問題。

大部分 AI 工具幫你從零生成原型。
Origami MCP 讓 agent 理解和修改已存在的互動邏輯。

「這個手勢怎麼運作的？」→ patch graph → 解釋 + 修改。

---

7/ 老實說的 caveat：

OSS build 裡有幾個渲染功能是 stand-in——
background blur、layer effects、AR、keyframes animation 全都只是佔位符。

缺的是樣式層。互動邏輯層是完整的。
單一 commit = 沒有 git 歷史可以讀。

---

8/ 大框架：

大部分工具是在封閉 codebase 上做 agent interface。
Meta 是開源 + MCP 預設開啟，同時做。

不是「這是我們的工具，歡迎人類使用。」
「這是 agent 的介面，歡迎一起貢獻。」

origami.design | Apache 2.0 | facebookincubator/origami-oss
