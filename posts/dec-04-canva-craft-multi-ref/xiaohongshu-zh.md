# Topic 2: Canva Craft 多 Reference 圖像生成
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 4, 2026
# Format: 教學 / 分析

---

## XIAOHONGSHU POST

**Title:** Canva Craft 新功能：12 張 reference 讓 AI 生成圖變成可以規劃的版面合成

---

Canva Craft 剛剛上線多 reference 圖像生成。來說清楚它的架構實際上做了什麼，以及這對你的品牌設計工作流程意味著什麼。

**它實際上做了什麼（不是新聞稿說的那種）：**

大多數 AI 圖像工具對你的 reference 做「重新套樣式」——它們看 reference 的美感，然後在輸出裡近似它。

Craft 做的不同：它在生成之前，先對你的 reference 進行規劃。

它讀取每張圖，將其拆解成元素（產品、logo、文字、背景、圖案），給每個元素命名和定位，然後決定保留、修改還是移除什麼。新元素被規劃進同一個版面。然後才渲染。

Craft 先規劃，再生成。

**12 張 reference 實際上能做什麼：**

① 從圖 1 取產品，從圖 2 取道具，從圖 3 取材質——合成成一個場景

② 只改變一個元素（換背景、換顏色），其他所有東西完全保持原樣

③ 同時用草圖做版面 reference，用照片做視覺 reference

④ 品牌 kit 作為 reference 集合：logo + 產品照 + 色板 + 靈感圖全部在一個 prompt 裡

⑤ 精準廣告素材調整：一張圖已 approve，只修改某個區塊給不同市場用

**「先規劃再渲染」的架構為什麼重要：**

以前的模式：reference → 模型近似整體美感 → 一個輸出
新的模式：12 張 reference → 模型分配角色和位置 → 版面規劃 → 渲染輸出

模型知道瓶子來自 ref 3，杯子來自 ref 7，新標題不在任何 reference 裡。這是在版面規劃層面進行的 IA 分析。

**同時改變的：Magic Layers + API 開放**

Magic Layers 把輸出變成 Canva 裡可以個別編輯的元素（移動、改文字、調整 layer）。不是 flat JPEG。

多 reference 現在透過公開 API 開放——品牌團隊可以搭建自動化廣告素材生產 pipeline。

**誠實的 caveats：**

→ Brief 品質 = 素材整理品質：12 張模糊、不一致的 reference = 12 個雜訊輸入——你的攝影品質設定了上限
→ 2K 解析度輸出——不是可編輯的設計結構（結構化品牌素材用 Linearity Vector 1.0）
→ Magic Layers = 在 Canva 裡可以編輯，但沒有 Figma variable token binding
→ 規劃模型理解角色和位置——複雜的元素重疊 reference 還是可能出錯

**誠實的重新框架：**

以前：「給你一張 reference 圖，讓你理解感覺。」
現在：「給你 12 張 reference 圖——每張在版面裡扮演一個有名字的具體角色。」

Brief 不是你打的字。是你整理和上傳的素材。

#CanvaCraft #AI設計 #AI圖像 #UX設計 #品牌設計 #設計工作流程 #AIDesign #產品設計

---
