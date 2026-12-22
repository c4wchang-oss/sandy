# Topic 2: Webflow Source — Agentic 行銷平台 + AEO
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 22, 2026

---

## THREADS 貼文

**長篇個人反思：**

Webflow 這週（12 月 21 日）開放了 Source 的私人測試版，我想聚焦在一個不是大家在討論的功能。

建站 agent 很有趣——它從你的元件、品牌資產和 CMS 內容建立頁面，不是通用設計。跟今年所有其他工具出現的 constraint-first 模式完全一樣：brief 品質 = 輸出天花板。這裡的 brief 是你的品牌系統。如果你的 component library 不一致、品牌沒有文件記錄，agent 就會在行銷平台規模上輸出看起來不一致、沒有文件記錄的頁面。這個基礎建設警告在 web builder 層適用，就像它在其他所有地方一樣適用。

但我覺得更意外的功能是 AEO 追蹤。

AEO：Answer Engine Optimization，答案引擎優化。不是 SEO——不是搜尋排名。是答案引擎能見度。你的品牌在 ChatGPT、Claude、Perplexity、Gemini 實際給出的答案裡出現的頻率。Source 追蹤這件事，並提供一個 AEO agent 來建議應該採取什麼行動。

這是我第一次看到一個 web 建站平台把答案引擎的品牌能見度直接內建到 builder 本身。它引出了一個微妙但真實的問題：誰決定你的品牌應該在 AI 答案裡持有哪些 prompt？AEO 追蹤浮現機會。但你的品牌在 AI 媒介的發現中應該回答哪些問題，這是品牌定位決定——需要內容策略一直需要的那種人的編輯判斷。AEO agent 浮現正在發生的事，它不決定應該發生什麼。

畫布留言 → agent 任務功能在畫布層關閉了回饋迴路。在畫布上留一條筆記：「把這個 CTA 按鈕更新成新的品牌顏色。」Agent 接手，草擬變更，在任何東西上線前標記等待審核。這是 10 月 Inflight 的模式——反饋釘到 live UI 元素，路由到 agent——現在原生內建到 web builder 裡。不需要外部 MCP 步驟。

誠實提醒：私人 beta，2027 年初 GA，1 月起逐步開放新用戶。AEO 建議是 agent 提出的建議，不是執行層。Workspace 內的 skills 治理還是需要團隊自己設計——沒有內建的層級結構來防止不同團隊成員的 skills 衝突。而且 Source 是 BYOA：React 輸出可以去任何地方，這代表它不是有現有 stack 的團隊的一鍵式生產環境。

重新框架：AEO 追蹤讓品牌在 AI 答案引擎裡的能見度成了內容設計師應該參與的問題，不只是行銷的事。你的內容是否結構化到足以讓答案引擎推理？這不是給 SEO 顧問的問題。這是內容架構問題。它屬於設計決策的桌子上。

---

**短句收尾：**

Webflow thinks AEO is a builder feature.
We should think AEO is a design decision.
Brand visibility in AI answers is content architecture — not a metric.

---
