# Topic 1: Framer Agent Design Controls
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 1, 2026
# Format: Opinion

---

## 小紅書貼文

**標題：** Framer 的 AI 新功能，洩漏了所有設計工具2027年的長相

---

Framer Agent Design Controls（2026年11月30日），小更新，大信號。

**它做了什麼：**
你請 Framer Agent 做視覺改動 → Properties Panel 控件出現在聊天框裡 → 在對話裡直接微調 spacing、顏色、字型、陰影、動態，不需要離開對話。你也可以請 Agent 製作 custom controls，一次調整多個 layer，保持整頁一致性。

**為什麼我覺得這個意義超過更新本身：**

這是我在三個月內，第三次看到不同的 AI 設計工具獨立收斂到同一個 interaction pattern：

① **Adobe Claude plugin（9月26日）：** 用 chat 描述 → 直接在原地手動編輯，不切換模式
② **Hexby（11月29日）：** Design mode + AI Agent 在同一個 canvas 並存，兩種模式，一個介面
③ **Framer（11月30日）：** 精調控件出現在 chat 本身裡

三個不同工具，三個不同團隊，同一個答案。

**他們在解決什麼根本問題：**

自然語言：很擅長傳達意圖（「讓它更有空間感」）
自然語言：非常不擅長精確數值（「14px，不是16px」）

你兩個都需要。舊答案：兩種互動模式在兩個不同地方——chat 和 properties panel，每次切換都是摩擦。

新答案：在需要精確調整的時候，控件在對話流裡出現。描述，Agent 執行，控件在原地出現讓你微調，調完繼續對話。

**作為設計師要關注的事：**
如果這個 pattern 成熟，下一代的 Properties Panel 就不是 Panel 了。它會是一個在你需要的時候出現的 contextual UI，嵌在你正在工作的那一層裡。

這是 progressive disclosure 應用到編輯互動本身——不是 UI 裡的功能，是整個典範。

**說實話：**
→ 不是完整的 Properties Panel，控件面是有限的
→ Custom controls 需要你知道怎麼描述才會出現
→ 複雜的多屬性編輯還是需要切換到 Style mode
→ 在 chat 裡微調 ≠ 直接操作，還是有一層轉譯

**重新框架：**
AI 設計工具不是在變成「chat first」，它們在變成「context first」：你需要什麼互動方式，它就在你工作的那個層出現。

#UX設計 #AI設計工具 #Framer #設計師日記 #設計工具 #科技設計 #產品設計

---
