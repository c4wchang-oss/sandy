# Topic 2: Linearity Curve/Move 7.2 — AI 讀取你的圖片，不再需要你分類
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 2, 2026

---

## THREADS POST

**Long-form personal reflection:**

Linearity Curve 7.2 昨天發布。標題功能是 AI Auto Trace Automatic 模式。底層的故事是關於 AI 工具智慧正在往哪個方向發展——而這不是大多數 AI 設計工具報導聚焦的方向。

舊的 Auto Trace 在描繪之前有一個配置步驟：選擇圖片類型。草圖、照片、插圖、基本形狀。然後調整複雜度和對比滑桿。這要求你對來源素材進行分類，並相應調整描繪行為。

Automatic 模式移除了那個配置層。AI 讀取圖片、判斷是哪種圖片，然後生成乾淨的可編輯向量路徑，不問你任何問題。即使是小尺寸或模糊的來源，曲線也是平滑的，角是銳利的。

這是「reference beats description」應用於工具輸入，而非工具輸出。這個模式今年一直出現在輸出端：context 裡的 reference 圖片比同樣內容的文字描述產生更好的 AI 生成結果。這裡同樣的邏輯應用於輸入端：AI 讀取圖片裡實際有什麼，比你自己標記圖片類型產生更好的分類結果。Brief 就是圖片本身。不需要 metadata 層。

7.2 也加入了原位圖片編輯：選取 canvas 上的圖片，點「Edit with AI」，描述變更，AI 在原位編輯。不需要匯出，不需要其他工具，不需要重新匯入。編輯在你的設計檔案內部發生。

兩個月前，Linearity Vector 1.0 建立了輸出方向：prompt → 可編輯設計結構（live text、品牌變數顏色、向量路徑）。昨天的更新建立了輸入方向：現有圖片 → AI 讀取並處理 → 仍可編輯。一個工具現在涵蓋兩個方向。

誠實的注意事項：AI Automatic 模式需要雲端連線。原位圖片編輯是像素層級的編輯——結果不是可編輯向量。手動模式在你想自己控制描繪行為時仍然可用。

更大的重點：Linearity 正在建構一個工作空間，讓 AI 理解你從頭生成的內容和你從檔案庫帶入的內容。這與「在向量編輯器上加 AI 功能」是不同的架構押注。給實務工作者的問題：什麼時候在 Linearity 裡處理品牌資產比透過網頁優先的 AI 工具更合理？

---

**Short punchy take:**

Linearity 的 AI 在兩個月內從「從 prompt 生成新的設計結構」（10 月）進展到「理解並編輯你的現有圖片」（12 月）。兩個方向。現在的工作流問題是：你的品牌資產 pipeline 有沒有一個點，在那裡這件事很重要？

---
