# X Thread — Polymet .fig 檔案上傳（中文）
# Dec 26, 2026

---

**Tweet 1（hook）**
Polymet 在 12/25 發布了一個聽起來很小的功能，但它實際上關閉了一個重要的缺口。

把 .fig 檔案拖進 prompt。不需要 Figma 連線，不需要訂閱，Agent 直接從檔案讀取你的設計系統。

---

**Tweet 2**
它從 .fig 讀取什麼：

- 顏色和變數
- 字體排版
- 版面結構
- 元件名稱和層級

不需要 Figma 方案，不需要配置 MCP server，不需要匯出任何東西。

檔案就是 brief。

---

**Tweet 3**
這是「reference 勝過 description」模式在設計檔案層的應用。

之前：在限制文件裡描述你的設計系統
之後：直接把你實際的設計系統檔案交給 AI

和 Claude Design 的 /design-sync 是同樣原則。
和 Dessn 在 file:line 讀取你的 component 是同樣原則。

Reference 取代了 description。

---

**Tweet 4**
這裡和一週前發布（12/17）的 Elyx 之間有個真正有趣的張力。

Elyx 的論點：.fig 是錯誤的抽象。建立一個新格式（.elyx）——純文字、Git 可追蹤差異、從一開始就能被 AI 原生讀取。

Polymet 的論點：.fig 作為 agent context 已經夠好了。直接讀取，跳過新格式。

兩個獨立的團隊。同一週。相反的答案。

---

**Tweet 5**
可攜性這個角度對小型團隊最有實用價值。

你可以在不需要下列條件的情況下把設計系統 brief 給 agent：
- 有效的 Figma 訂閱
- 配置好的 MCP server
- 寫好的限制文件

設計系統可攜性：你的 DS 跟著 .fig 檔案走。

---

**Tweet 6**
.fig 作為 brief 方式的誠實限制：

.fig 檔案編碼的是設計師實際放進去的東西，不是設計系統規格說的東西。

如果生產漂移發生了——token 只實作了一半、component 使用不一致——AI 會把那個漂移讀成設計意圖。

和每個基於掃描的工具相同的鑑識學警告。

---

**Tweet 7**
四個對同一個問題的不同答案在 90 天內都出貨了：

.fig 檔案 → Polymet agent（12/25）
.elyx 檔案 → CLI agent（12/17）
Figma canvas 即時 → ChatGPT / Claude agent（12/15）
執行中的 app 程式碼 → Dessn / Onlook agent（11月–12月）

同一個問題：設計系統 context 要怎麼傳達給 agent？
四個不同的押注，押注哪種格式會贏。

---

**Tweet 8**
Brief 品質天花板沒有移動。

.fig 檔案的好壞取決於你的團隊實際放進去什麼。
變數有正確命名嗎？Token 有正確套用嗎？Component 使用是否一致？

格式可攜性解決了存取問題。
Brief 品質仍然是天花板。

---
