# Topic 1: Framer Agent Design Controls
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 1, 2026

---

## THREADS POST

**長文反思：**

三個 AI 設計工具在三個月內，獨立得出了同樣的 UX 答案。我認為這值得記錄。

9月26日：Adobe Claude plugin 上線「interactive editing」——你透過 chat 描述要做什麼，然後直接在原地手動編輯，不用切換模式。

11月29日：Hexby 在同一個 canvas 上推出 Design mode + AI Agent——兩種互動模式並存，各用在最適合的場景。

11月30日：Framer Agent Design Controls——你請 Agent 做視覺改動，Properties Panel 控件就出現在 chat 視窗裡。同一個對話。不需要切換 tab。

這個 pattern 在解決 AI 設計工具裡一個被低估的根本張力。

自然語言很擅長傳達意圖。「讓 hero 更有空間感。」「這個 card 太重了。」「這個 section 需要更多呼吸空間。」Agent 理解這些，執行，生成結果。

自然語言不擅長精確數值。「14px，不是16px，14px。」你可以用文字說。Agent 也許能精確到，也許會到14.4px，也許為了對齊 spacing 重新生成了整個版面，順手改掉了其他東西。

舊的解法：兩種互動模式在兩個不同的地方。Chat 用來指定意圖，Style panel 用來調精確值。兩者之間的切換是不可見的，但持續存在。這就是為什麼 AI 設計工具的 chat 工作流有那種走走停停的節奏。

三個工具正在獨立發現的新答案：把視覺調整控件放到對話流本身裡。描述改動，Agent 執行，精調控件在原地出現讓你微調，調完繼續對話。

這是 progressive disclosure 應用到 interaction paradigm 本身。不是應用到 UI 裡的功能。是應用到「什麼時候需要精確編輯 vs 什麼時候對話是正確模式」這個問題。

說實話：每個實作都還有限制。控件面不是完整的 Properties Panel。Custom controls 需要你知道怎麼請求。Edge cases 還是需要模式切換。

但三個獨立工具在三個月內得出同樣答案，不是巧合。是在平行工作的設計師，找到了同樣的正確解法，針對同一個真實問題。

注意這個 pattern。如果它成熟，properties panel 就不再是一個 panel。

---

**短句：**

AI 設計工具正在收斂到同一個答案：把視覺控件放到對話流裡。不是模式切換，不是分頁。同一個介面，兩種互動方式，各用在最適合的場景。

---
