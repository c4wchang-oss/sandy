# Topic A: OpenPencil v0.19.0 — 小红书（繁體中文）

---

**標題：** 這個免費開源設計工具，剛解決了 Figma 還沒解決的 3 個問題

**內文：**

OpenPencil v0.19.0 這週更新了，它正在做一些有資金支持的設計工具還沒推出的事。作為設計師，以下是真正重要的新功能：

**1. Lottie 動畫變成可編輯的 keyframe**

你可以實際編輯的 AI 動態輸出——不是重新生成。動畫在 Timeline 上以 keyframe 形式存在，你可以調整時間、修改特定影格、匯出回 Lottie 或 dotLottie，動畫在 canvas 上即時播放不影響周邊工作。

這填補了整年一直在收尾的一條脈絡的最後缺口：圖片、向量圖、品牌設計、實體設計——AI 輸出現在都可以編輯。動態是最後一塊拼圖。

**2. 和設計文件即時同步的 DESIGN.md**

這個功能改變你工作流程的程度，比你想像的還大。

大多數 DESIGN.md 工具是法醫鑑定的邏輯：掃描部署的產品，擷取 tokens，寫成文件。它在生成那一刻是準確的——然後每次 Design System 更新，它就開始漂移。

OpenPencil 翻轉這個邏輯：DESIGN.md 直接從你的文件的 variables 和 text styles 衍生出來。更新 semantic color token → spec 自動更新。Agent 讀到的 constraint 文件，由設計檔案本身維護，不需要你記得跑一個額外的流程。

這消除了整個「AI 根據過時 constraints 生成」的問題類別。

**3. 規劃模式：Agent 先提案，才開始建構**

AI 在 canvas 的 spec 裡先規劃，你審閱、調整，它才開始執行。這是在現有檔案裡工作的 agent 的正確信任架構——不是自動補全，是真正的協作。

**誠實評估：**
- MIT 授權，完全免費
- 本機開啟 .fig 檔案，不需要 Figma 帳號
- GitHub 10K+ stars（openpencil.dev）
- 即時協作：即將推出（現在還沒有）
- v0.19.0 — 持續成熟中，尚未適合企業規模

如果你關心的是 AI 設計工具走向什麼方向——不是什麼有資金，而是什麼方向正確——這個值得你花時間研究。

---

#AI設計 #UX設計 #開源工具 #設計工具 #設計系統 #AIWorkflow #OpenPencil #資深設計師 #DESIGN_md #Figma替代
