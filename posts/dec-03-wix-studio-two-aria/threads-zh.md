# Topic 1: Wix Studio Two + Aria 2.0
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 3, 2026

---

## THREADS POST

**長文反思：**

我一直在追蹤 constraint document 架構是怎麼一層一層關閉 AI 設計工具的每個環節的。程式設計 agent 有 AGENTS.md。設計 context 有 DESIGN.md。Figma agent 有 Library Guidelines。Claude 有 CLAUDE.md。Framer、Webflow、Notion 都有 Skills。

每一次關閉都發生在生產堆疊的不同層。12月1日，關閉了 professional agency 網站生產層。

Wix Studio Two 帶著 Aria 2.0 和一個叫做「Aria Skills」的功能上線了。Skills 是儲存的指令檔案——你的 agency 設計標準、版面規則、accessibility 要求、品牌規範——Aria 在每個專案都讀取它們。Constraint document 架構現在是 agency 網站工作的一個正式產品功能，不是一個可選的工作流紀律了。

比功能本身更有意思的，是 Wix 如何在生成前處理 brief 品質。

Plan Mode 不是直接生成網站。它問問題。它填補 brief 的缺口。然後生成三個首頁方向，共用同樣的視覺語言，讓你的客戶選擇方向，而不是對著一個單一草稿反應。在生成之前的 brief 品質關卡——不是一個建議，是一個模式。

品牌 brief 的組合方式也遵循了在所有高品質 AI 設計工具中確認的「reference 優於 description」原則：Aria 在生成任何東西之前，先讀取你的 logo、照片、URL 參考、deck 和問卷。先有具體參考，才生成。

Wix 烤進架構裡值得記錄的一個 constraint：每次請求只能用一個 Skill。你不能在一個 prompt 堆疊多個 Skills。相關規則需要合併進一個 Skill。這個設計決定強迫你的 constraint documents 要寫得好、要有組織。Skills 管理不好 = 輸出沒有好的 constraint——而且你不會明顯看出為什麼，因為 Skills 不是在明顯失敗，它們只是沒有完整生效。

開放架構的部分是真實的：標準 React 程式碼輸出、跨工具 import/export、可以 deploy 到任何地方。Canvas 不是 agent。Aria 是可替換的。這是 BYOA 模式套用到 web agency 生產層。

說實話：Wix 自己的文件說 Aria 可能產生意外或不準確的結果，並明確建議在 publish 前建立 review 步驟。Approval gate 是內建的，不是自動 publish。人工 review 步驟是關鍵環節，不是可選的。

Brief 品質一直都是 AI 輔助工作的上限。Aria Skills 讓這個上限變得具體、可以處理。有組織、高品質 constraint documents 的團隊會產出更好的結果——不是因為他們有更好的模型，而是因為他們給了它更好的 constraint。

---

**短句：**

Wix Studio Two 的「Aria Skills」是 constraint document 架構抵達 professional agency 網站生產層的時刻。生成前的 brief 品質關卡，一個 brief 三個方向，每次請求一個 skill。有組織 constraint docs 的團隊，會超過靠感覺生成的那些。

---
