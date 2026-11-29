# 主題一：Hexby v0.4 — 行動裝置進入 Production 程式碼畫布
# 平台：小紅書
# 語言：繁體中文
# 日期：2026 年 11 月 29 日

---

## 小紅書貼文

**Hexby v0.4 支援 React Native + Expo — Mobile UX 的 feedback 迴圈改變了**

Mobile 一直是「畫布 = production codebase」模式的最後一個主要缺口。Hexby v0.4（11 月 27 日）填補了它。這裡是新功能的詳細拆解，以及對 Mobile UX 工作流程實際意味著什麼。

---

**Hexby 是什麼（快速說明）**

Hexby 是一個 production 程式碼畫布——一個桌面應用程式（Mac）在你真實的 codebase 上跑，然後在上面加一層設計和 AI 編輯介面。在 Hexby 裡做的改動是真正寫進 git 的程式碼改動，不是 mockup，不是 Figma 檔案。

舊版本支援 Web 框架（React、Next.js、Angular、Vue、Nuxt、HTML/CSS）。v0.4 加入了 mobile 支援。

---

**v0.4 的新功能：**

1. **React Native + Expo 支援** — 在 Hexby 裡預覽、編輯、review 你的 Mobile UI，跟 Web 工作流程完全一樣。Design mode（視覺操作）+ AI chat + branch review 現在也支援 Mobile 螢幕。

2. **從零開始** — 選擇框架（Next.js、React、Angular、Vue、HTML/CSS 或 React Native），描述你的想法，跟 AI assistant 一起 build。畫布現在也是起點，不只是編輯界面。

3. **Feedback 釘在畫布上** — Review 留言直接以 pin 的形式釘在你正在運行的 app 設計上。透過 chat、annotation 或 Design mode 做改動。做完就 resolve 掉那個 pin。

---

**為什麼 feedback pin 是這裡最實用的功能**

Hexby 之前的 Mobile UX feedback 迴圈通常是這樣：
→ Figma frame → dev 實作 → 在模擬器或裝置測試 → 截圖 + 在 Figma 或 Jira 留言 → dev 修正 → 重複

用 Hexby v0.4：
→ 畫布上的 running app → 在特定 UI 元件上釘留言 → 在同一個地方改（Design mode 或 AI chat）→ resolve pin → 下一個

Feedback 的載體就住在編輯發生的地方。沒有情境切換，沒有「開 Figma 找到對的 frame 留言再 tag 工程師等回覆」。

---

**Design mode 怎麼用（以及何時用它 vs AI）**

Design mode 是一個 Figma 式的操作面板，讓你在不 prompt AI 的情況下視覺化地編輯你的 app，改動立即存回程式碼。

**適合用 Design mode 的情況：**
- 調整顏色、padding、圓角、字體大小
- 重新排列現有的元素
- 修正整個佈局的 spacing

**適合用 AI Agent 的情況：**
- 新增一個區塊或螢幕
- 新增互動行為或資料載入
- 在多個螢幕上套用改動
- 任何需要理解更大組件結構的事

這個兩模式的區分避免了「叫 AI 改一個 padding 值」的問題——那會浪費 token 也容易弄壞不相關的東西。

---

**BYOA 模式：在實際工作中意味著什麼**

Hexby 是畫布，你帶自己的 AI agent 來（Claude、GitHub Copilot 等），agent 用你自己的訂閱。

這意味著：
- 輸出品質 = 畫布品質 × agent 品質 × codebase 結構品質
- 如果你的 codebase 組件命名不一致，agent 會反映那種混亂
- 你可以手動把設計指引傳給 agent，但維護那個情境是你的責任
- 畫布讓設計系統的缺口比平時更快浮現

---

**誠實的前提：**

- 僅支援 Mac，Linux 用戶完全排除在外
- Design mode 支援的編輯範圍明確——複雜的結構性改動還是要靠 AI
- 「從零開始」只 bootstrap 專案，你的設計系統還是要在 codebase 裡才能被找到
- v0.4 很新——React Native 支援是全新功能，可能有需要磨合的地方
- 非免費：Hexby 是有定價的團隊產品

---

**現在對誰最有價值：**

在現有 React Native 或 Expo codebase 上積極迭代 Mobile UI 的團隊，想要縮短設計-建構-review 迴圈的人。尤其是當瓶頸在設計和工程之間的 feedback 來回次數的時候。

#Hexby #ReactNative #MobileUX #行動裝置設計 #AI設計工具 #UX設計 #設計工作流 #產品設計 #AITools #前端設計

---
