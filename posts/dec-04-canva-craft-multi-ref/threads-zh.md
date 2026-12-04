# Topic 2: Canva Craft 多 Reference 圖像生成
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 4, 2026

---

## THREADS POST

**Long-form personal reflection:**

Canva Craft 推出了多 reference 圖像生成，它的架構值得你仔細理解。

以前：一張 reference 圖。風格參考。模型解讀那張圖的美感並應用到你的 prompt。

現在：最多 12 張 reference 圖。每張都被分析。每張都被拆解成元素——產品、logo、文字、背景、圖案。每個元素被命名和定位。模型決定保留什麼、修改什麼、移除什麼。新增的東西被規劃進同一個空間版面。然後，只有在這之後，渲染才發生。

Craft 先規劃，再生成。

這句話很重要，因為它描述的是一個和「重新套 reference 樣式」根本不同的架構。Craft 在生成任何一個像素之前，先對你的 reference 集合進行版面 IA 分析。它知道瓶子來自第 3 張圖。杯子來自第 7 張。圖案來自第 11 張。標題是新的。當你要求換背景時，它確切知道「保留」是什麼意思，什麼可以改。

我從九月開始追蹤的 reference beats description 模式剛剛升了一個量級。這個 arc 是：一張 reference 圖 → 比對風格的文字描述更好。現在是：12 張 reference 圖 × 版面規劃步驟 = reference 就是規格，不是提示。

可編輯輸出的部分收尾了。Magic Layers 把生成的圖像轉換成 Canva 裡可以個別編輯的元素。結果是一個可以繼續工作的設計，不是一張 flat JPEG。

誠實的 caveat：Brief 品質現在就是素材整理品質。12 張模糊、光線不一致的產品照 = 12 個雜訊輸入。模型的規劃步驟從你上傳的東西開始。如果你的品牌攝影不夠一致，版面合成就從不一致的基礎出發。和 LoRA fine-tuning（Krea 3，10 月 29 日）同樣的模式：brief 就是訓練資料，這裡的 brief 就是 reference 集合。

另外：這還是 2K 像素輸出加 Magic Layers 可編輯性。如果你需要設計結構層——文字是可編輯的文字物件、品牌顏色是變數、路徑是向量——那是 Linearity Vector 1.0 的層次。這兩個工具是互補的，服務不同的生產階段。

---

**Short punchy take:**

Canva Craft now takes 12 reference images, analyzes and names each one, plans the composition before generating, and outputs editable Magic Layers. Reference isn't a style hint anymore — it's a composition specification. Brief quality = curation quality.

---
