# Threads — Polymet .fig 檔案上傳（中文）
# Dec 26, 2026

---

**長文貼文：**

Elyx 在 12/17 發布，論點很清楚：.fig 是錯誤的抽象。建立一個新格式（.elyx）——純文字、Git 可追蹤差異、從一開始就能被 AI 原生讀取。限制文件堆疊（DESIGN.md、MCP、skills）是在錯誤的格式上建橋。在上游修它。

一週後，Polymet 發布了相反的答案。

把 .fig 檔案拖進 prompt。不需要 Figma 連線，不需要 MCP server，不需要限制文件。Agent 直接從檔案讀取你的顏色、字體、變數和版面結構。設計系統跟著檔案走。

---

兩者對問題的診斷都是正確的。他們對解法做了相反的押注。

Elyx 說：.fig 格式不是為機器可讀性設計的，所以每個下游工具（MCP server、DESIGN.md、限制文件）都是在錯誤的河流上建橋。在上游修。

Polymet 說：.fig 包含足夠的結構化資料，讓一個有能力的 agent 能提取它需要的東西。建橋，現在出貨，不要等待格式匯聚。

實用答案是 Polymet。架構上嚴謹的答案是 Elyx。

---

Polymet 的 .fig 讀取實際上做什麼：

Agent 找到檔案裡的 frame 並讀取它們的版面、字體和變數。你可以命名特定的 frame 或在把檔案放進對話後貼上 Figma 連結。不需要設定連線，不需要匯出步驟。檔案就是設計 brief。

這是「reference 勝過 description」原則在設計檔案傳輸層的應用。和 Claude Design 的 /design-sync 是同樣邏輯。和 Dessn 在 file:line 讀取你實際 component 是同樣邏輯。

---

可攜性角度對小型團隊很重要：

你可以在不需要有效的 Figma 訂閱、配置好的 MCP server 或寫好的限制文件的情況下，把設計系統 brief 給 agent。設計系統 context 現在就是一個檔案附件。

對於跨多個使用不同工具堆疊的客戶工作的設計公司，這真的很有用。

---

沒有人在寫的誠實限制：

.fig 檔案編碼的是設計師實際放進去的東西，不是設計系統規格說的東西。如果生產漂移發生了——component 使用不一致、token 只部分套用、命名慣例被放棄——AI 會把那個漂移讀成設計意圖。

這和每個基於掃描的工具（Onefold、Open Inspector、Skisso）相同的鑑識學警告。檔案捕獲部署狀態，不是記錄的設計意圖。

如果你的設計檔案乾淨整齊，.fig 作為 brief 是有效的。如果你的檔案是有積累負債的生產素材，它就是一個令人困惑的 brief。

---

現在競爭的四種格式：

.fig 檔案 → Polymet（12/25，不需要 Figma 連線）
.elyx 檔案 → CLI agent（12/17，純文字、Git 可差異比較）
Figma canvas 即時 → ChatGPT / Claude（12/15，即時連線）
執行中的 app 程式碼 → Dessn / Onlook（11月–12月，生產原始碼）

同一個問題：設計系統 context 要怎麼傳達給 agent？
四個不同的押注，押注哪種格式會贏。

---

重新框架：

Elyx 是對於使用乾淨習慣建立新專案的團隊在架構上正確的答案。

Polymet 是對於有現有檔案且沒有時間重新格式化的團隊在實用上有用的答案。

在兩個情況下，Brief 品質仍然是天花板。

---

**簡短銳評：**

Elyx 認為 .fig 是錯誤的抽象。
Polymet 說 .fig 已經夠好了。

兩者在同一週發布。
AI 原生設計 context 的格式戰爭現在正式開打。

---
