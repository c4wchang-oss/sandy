# Topic 1: Wix Studio Two + Aria 2.0
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 3, 2026
# Format: Opinion + Practical

---

## 小紅書貼文

**標題：** Wix 的新 AI 功能，暴露了大多數設計團隊不知道自己有的問題

---

Wix Studio Two 在12月1日上線了。核心是 Aria 2.0，一個網站生產 AI agent。有意思的不是 AI——是這個架構對你有什麼要求。

**「Aria Skills」實際上做什麼：**

Skills 是你為 Aria 寫的儲存指令檔案——你的 agency 設計標準、版面規則、品牌限制、accessibility 要求。Aria 在每個專案都讀取它們。這跟在 Figma、Framer、Webflow、Notion 裡出現的 constraint document 架構完全一樣。現在它來到了 agency 的網站生產 canvas 上。

**Brief 品質關卡：Plan Mode**

① 為新客戶專案開啟 Plan Mode
② Aria 問問題，填補 brief 的缺口
③ Aria 生成 3 個首頁方向，共用同樣的視覺語言
④ 客戶選擇方向
⑤ 從那裡開始建

這顛覆了預設模式。大多數 AI 工具：生成 → 反應 → 迭代 → 修正。Wix Plan Mode：brief → 選項 → 選擇 → 生成。順序很重要。

**品牌 brief 應該包含什麼：**
→ Logo 檔案（Aria 直接讀取）
→ 產品照片、生活風格照片
→ 你喜歡其外觀的網站 URL（視覺參考，不是要複製的內容）
→ 填寫好的問卷或品牌 deck
→ 任何書面品牌規範

**你需要知道的一個限制：**

每次請求只能用一個 Skill。你不能在一個 prompt 堆疊多個 Skills。如果你把版面規則、品牌顏色規則、accessibility 規則分成三個 Skills，每個 prompt 只會套用一個。

實際解法：把相關規則整合進一個全面的 Skill。這需要前期投資。但這也意味著懶散或分散的 Skills 文件 = 懶散的 AI 輸出——而且你不會看到失敗訊息，只會看到平庸的結果。

**「開放架構」在實際上意味著什麼：**
→ 輸出標準 React 程式碼——不是 Wix 專有格式
→ 從其他工具 import 專案；export 出去
→ 在 Wix 基礎設施上 deploy，或把程式碼帶到其他地方
→ 連接你已經在用的任何 AI 工具

**說實話：**
→ Aria 可能產生意外或不準確的結果（Wix 自己說的）
→ 在 publish 前一定要建立 review 步驟
→ Skills 是帳號層級，不是專案層級——團隊 governance 需要設計
→ 每次請求一個 Skill 對複雜多規則的 brief 是真實的限制

**給 agency 設計師的重新框架：**

你的 Aria 輸出品質 = 你的 Skills 品質。Skills 品質 = 你把你的 agency 設計標準記錄得有多好。如果你從來沒有正式寫下來過，Aria 會按它自己的預設生成。第一步不是學習 Aria，而是寫 constraint documents。

#UX設計 #AI設計工具 #Wix #設計師日記 #Agency設計 #設計工具 #科技設計

---
