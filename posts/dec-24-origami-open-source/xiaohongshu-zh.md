# 小紅書 Post — Origami Studio：開源 + MCP 預設開啟
# Dec 24, 2026

---

**標題：** Meta 把自己用了 10 年的原型工具開源了，而且 MCP 預設就開啟

---

Meta 內部用了超過 10 年的原型工具。
Facebook、Instagram、Messenger、WhatsApp。
現在開源了。
而且最值得注意的功能，預設就開著。

**━━━━**

**他們釋出了什麼**

- GitHub：`facebookincubator/origami-oss`
- 授權：Apache 2.0
- 大小：790,000 行（Obj-C++、C++、Swift）
- 包含：macOS editor、iOS Viewer、C++ engine——還有 MCP server

**━━━━**

**MCP SERVER：預設開啟**

Meta 在 11 月加入了 MCP 支援（v233）。
原始碼現在也公開了。
MCP server = 預設開啟。
測試 sample client = Claude Code。

**Agent 可以做什麼：**
1. 讀取 patch graph（互動邏輯圖）
2. 用名稱導航到 patch 和 layer
3. 編輯（新增、刪除、改名、重新連線）
4. 讀取原型的 live 數值 + Viewer 截圖
5. 重啟原型

每次 agent 編輯 = 一個 undo step，⌘Z 完全有效。

**━━━━**

**為什麼 Patch Graph 很重要**

Origami 的互動不是用程式碼寫的。
是用視覺化的 node graph 接線的。
狀態、手勢、時序、邏輯——全部在圖上。

Agent 讀 graph → 解釋某個手勢怎麼運作
Agent 編輯 graph → 行為立即改變
互動規格和原型 = 同一份文件。

**━━━━**

**老實說的 caveat**

OSS build 的幾個渲染功能是 stand-in：
❌ Background blur → 當作普通 layer
❌ Layer effects → 不套用
❌ Keyframes animation → 不渲染
❌ AR tracking → no-op

這些都是樣式層的功能，不是互動邏輯。
如果你用 Origami 做互動建模——核心是完整的。
單一 commit = 沒有 git 歷史。

**━━━━**

**大框架**

大部分工具：在封閉 codebase 上做 agent interface。
Origami：開源 + MCP 預設開啟，同時做。

不是「這是我們的工具，歡迎人類使用。」
「這是 agent 的介面，歡迎一起貢獻。」

origami.design | Apache 2.0 | facebookincubator/origami-oss

---

#AIUX #Origami #Meta #原型工具 #AIAgent #開源 #UX設計 #AI工具
