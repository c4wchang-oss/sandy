# Topic 1: Figma December 2026 Agent Updates — 預設異步
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 21, 2026
# Format: Tutorial / Analysis

---

## XIAOHONGSHU POST

**Title:** Figma 12 月 9 個更新——真正重要的那個結構性改變

---

Figma 12 月 15 日推了 9 個 agent 更新：memory、model picker、video context、從 frame 生成 prototype、glass effects、prompt queuing、@Figma in comments、skill discovery、以及從第三方 agent 匯入 skills。

Feature 清單很好看。但有一個結構性轉變值得拆開來講。

**Brief 現在在 feedback 存在的任何地方。**

① @Figma in comments
在 comment thread 裡打這個 → agent 讀整段討論 → 做修改 → 把連結貼回來。不需要新的 panel。Comment thread 現在就是 brief。Comment thread 的角色從「feedback 結束的地方」變成了「設計工作開始的地方」。

② Figma agent 進 Slack（12 月 16 日）
在頻道或 thread 裡 @Figma → agent 讀對話然後把 feedback apply 到 linked design file。從討論的想法建立 prototype。把 thread 整理成 FigJam board。Design file 不需要開著，工作就會發生在上面。

③ Prompt queuing
Agent 工作的時候 queue 多個 prompts。回來看多個任務的進度。這是異步設計工作：你設定方向，agent 跑，你回來 review。

④ Memory（file-scoped）
不用再在每次 session 開頭重複你的偏好、grid system、component conventions、產品背景。Agent 在同一個 file 的 chats 之間攜帶這些資訊。

⑤ Model picker + effort controls
批量操作（改 layer 名稱、換字型）→ 快的 model + 低 effort。
複雜 DS compliance check → 高能力 model + 高 effort。
你現在在做 compute budget 的決策——這會映射到你的團隊的 AI credit governance。

**Video context 是 motion brief 問題的正確答案：**
Attach 一段影片 → agent 解析 frame 和 audio → 在 Figma Motion 裡重建動畫。「怎麼 brief AI 說明動態」這個問題困擾了 18 個月，答案是：讓它看影片。

**誠實的 caveats：**
→ Memory 目前是 file-scoped（不是跨 file——不能在不相關的 file 之間攜帶偏好）
→ @Figma in comments 和 model picker 還在逐步推出中
→ Figma in Slack：Slack 上下文裡沒有 connectors、custom skills 或 generative plugins
→ Prompt queue 是序列執行，不是 parallel（parallel agent 工作是完全不同的工具）
→ 所有 Figma AI 正式離開 beta——Make 現在對包括 Starter 在內的所有方案開放

**一句話總結這個轉變：**
Figma 正在變成一個你在對話上下文裡 brief 的異步 agent，不管對話在哪裡發生——不是一個你必須開著才能讓工作開始的工具。

#Figma #FigmaAI #AI設計 #UX設計 #設計工具 #AI工作流程 #設計系統 #產品設計 #FigmaAgent

---

