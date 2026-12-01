# Topic 1: Framer Agent Design Controls — Properties Panel 搬進 Chat 了
# Platform: X (Twitter) Thread
# Language: Traditional Chinese
# Date: Dec 1, 2026
# Source: framer.com/updates/agents-design-controls — Nov 30, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
Framer 昨天做了一個小更動，洩漏了所有 AI 設計工具要去的方向。

Properties Panel 現在在 chat 裡了。

這不只是一個方便功能。這是第三個工具在三個月內，獨立得出同樣答案，針對同一個 interaction 問題。

🧵

---

**[Tweet 2]**
每個 AI 設計工具的 chat 工作流都有這個尷尬循環：

Agent 生成了東西。你喜歡 80%。需要把 spacing 調整4px。

所以你離開 chat → 切換到 Style tab → 改完 → 回到 chat。

這個四步循環每次工作可能跑30次以上。切換的隱形成本持續存在。

---

**[Tweet 3]**
11月30日。Framer Agent Design Controls。

你跟 Agent 請求視覺改動，互動控件就出現在聊天框裡。

Spacing、顏色、字型、陰影、動態。

就是你熟悉的 Properties panel 控件——在對話裡。

你也可以請 Agent 製作 custom controls，一次調整頁面上的多個 layer，保持元素一致性。

---

**[Tweet 4]**
重點不是功能本身，是收斂。

三個工具在三個月內，獨立收斂到同樣的 interaction pattern：

**Adobe Claude plugin（9月26日）：** 用 chat 描述 → 直接在原地手動編輯，不用切換模式

**Hexby（11月29日）：** Design mode + AI Agent 在同一個 canvas 上並存——兩種模式，一個介面

**Framer Agent（11月30日）：** 精調控件出現在 chat 本身裡

---

**[Tweet 5]**
為什麼它們都收斂到這裡？

自然語言很擅長傳達意圖。
「讓 hero 更有空間感。」→ AI 理解，AI 執行。

自然語言不擅長精確數值。
「14px 間距，不是16px，14px。」→ 你需要 slider，Agent 可能會偏移。

舊答案：兩個模式在兩個不同地方。
新答案：在需要精確的時候，視覺控件在對話層出現。

---

**[Tweet 6]**
這個 UX pattern 有個名字：
Progressive disclosure 在 interaction layer 的應用。

不是應用到 panel 裡的功能。
是應用到整個編輯典範本身。

描述 → Agent 執行 → 精調控件在原地出現 → 微調 → 繼續對話。

「chat 模式」和「edit 模式」之間的切換，發生在同一個對話流裡，不需要換 tab。

---

**[Tweet 7]**
說實話。

→ 不是完整的 Properties panel。控件面取決於 Framer 決定露出什麼。
→ Custom controls 需要你知道怎麼描述——需要先用過這工具才知道。
→ 複雜的多屬性編輯還是會把你拉回 Style tab。
→ 在 chat 裡微調 ≠ 直接操作，還是有一層文字轉動作的翻譯。

這是好的 interaction model 方向。不是完整解法。

---

**[Tweet 8]**
重新框架。

如果這個 pattern 在更多工具裡成立——三個獨立數據點暗示它會——下一代的 Properties panel 就不會是 panel。

它會是一個在你需要精確調整時出現、在你正在工作的那一層、用完就消失的 contextual UI。

設計師的問題：你有在從 AI 工具設計師現在解決 trust 和 control 問題的方式裡學習嗎？

[Framer Agent Design Controls · framer.com · Nov 30, 2026]

---
