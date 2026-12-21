# Topic 1: Figma December 2026 Agent Updates — 預設異步
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 21, 2026

---

## THREADS POST

**Long-form personal reflection:**

Comment thread 以前是 feedback 結束的地方。你讀它、解讀它、做判斷，然後 brief agent。

Figma 剛把這個序列壓縮了。

@Figma in comments 代表 comment thread 現在就是 brief。Agent 讀完整段討論，判斷什麼需要改，做修改，把連結貼回來。12 月 16 日 Figma agent 進了 Slack，這個迴路現在在你的團隊實際在說話的地方關上——不只是你的 design file 開著的地方。

這才是 Figma 十二月更新的重點。不是九個 feature 的清單。Model picker 和 memory 和 video context 都很好，但結構性的改變是：Figma 正在變成一個你在對話上下文裡 brief 的異步 agent，不管對話在哪裡發生。

Memory（目前是 file-scoped）代表你不用再重複自己。第二個 session 從第一個 session 停下來的地方繼續。對任何人在大型多頁 file 上工作數天或數週來說，這不是便利性更新——這是「會忘掉一切的 AI 工具」和「你可以在整個 project 裡建立實際工作關係的工具」之間的差異。

Model picker 值得當成 governance 決策來想。當你可以為批量操作選 fast + low effort，為多 screen DS compliance check 選 high capability + high effort——那是 compute budget 的選擇。它會映射到 AI credit 消耗。對任何有 AI credit 限制的方案的團隊來說，這是 DesignOps 設計決策：誰決定什麼任務類型適合什麼 effort level？

Video context 關掉了 motion brief 的 gap。過去 18 個月一直有個問題：你怎麼向 AI 描述某個東西應該怎麼動？你根本沒辦法，真的。現在你 attach 影片。Agent 解析 frame 和 audio，在 Motion 裡重建動畫。Show don't describe——但應用到了動態上。

誠實的 caveats：memory 是 file-scoped（不是跨 file），@Figma in comments 和 model picker 都在逐步推出，Figma in Slack 不能用 connectors 或 custom skills，所有 queue 的 prompts 是序列執行不是 parallel。所有 Figma AI 現在正式離開 beta——Make 對 Starter 以上的所有人開放。

我一直想回到的問題：當 brief 在 comment thread 裡，當 brief 在 Slack message 裡，當 agent 在你做別的事的時候異步跑——設計過程感覺更像在指揮一個團隊，還是更像在設定自動化？這個區別重要嗎？

---

**Short punchy take:**

@Figma in comments。@Figma in Slack。Queue prompts 然後去做別的事。

Figma 剛把 feedback loop 變成了 design loop。Comment thread 現在就是 brief。你的團隊在哪裡說話，設計工作就在哪裡開始。

---

