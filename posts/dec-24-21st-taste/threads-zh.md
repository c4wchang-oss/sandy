# Threads Post — 21st：品味作為設計約束
# Dec 24, 2026

---

做了十年設計，我還是每個新專案都要花時間整理參考資料。截圖、Figma frame、一堆之後不會再看的 moodboard。不是因為沒有直覺——而是我需要先把自己想要什麼外化，才能設計。

21st 昨天正式推出（YC W2026），他們想把這個過程正式化給 coding agent 用。瀏覽畫面。存下你喜歡的。寫下為什麼。你的 agent 在設計之前，先讀這份清單。他們叫它 Taste。

他們產品裡最重要的設計決定：Bookmark 和 Taste 是不同的東西。Bookmark 是私人的——agent 看不到。Taste 是 agent 可以讀取的，但前提是你存那張畫面時有寫理由。"One card per row on phones" 不是 Taste。"One card per row on phones — reads better on mobile, matches our density standard" 才是 Taste。

解釋「為什麼」的那句話，才是設計約束的單位。不是截圖本身。

這把我追蹤了一整年的原則往前推了一步：reference beats description（參考勝過描述）。不要告訴 agent 你想要什麼，而是展示給它看。21st 再往前一步：展示，並且標注要保留什麼、為什麼。那個標注就是 brief。

Design Bug Bot 也值得一提。跑你最後一個 commit 的 UI 檢查，在 GitHub 留下 before/after 截圖。merge 前的自動化底線。一樣的兩層架構——bot 負責抓得到的，你做需要判斷的。

老實說的 caveat：Taste 只跟你整理的東西一樣好。如果你存的參考是六個月前的，或者跨產品線不一致，或者沒有寫理由——agent 只是把那些問題放大執行。這跟我十月時對 Lovart 2.0 memory profile 提出的風險一樣。記憶品質 = 輸出品質的上限，跟模型沒關係。

大框架：style guide 告訴 agent 什麼是允許的。Brand kit 告訴 agent 你有什麼。Taste 告訴 agent 你喜歡什麼——以及為什麼。不同的輸入層。第一次被正式化為 agent 的設計約束基礎原語。

21st.dev | YC W2026
