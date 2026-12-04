# Topic 1: Figma Design in ChatGPT — 平台反轉完成
# Platform: X (Twitter) Thread
# Language: Traditional Chinese
# Date: Dec 4, 2026
# Source: Figma Release Notes Dec 3, 2026 + Figma Help Center + Figma Blog Dec 2, 2026

---

## X THREAD

**[Tweet 1 — Hook]**
過去兩年，問題一直是：怎麼把 AI 帶進設計工具？

Figma 答案：MCP、Figma agent、Make、Specs、Code Layers。

12 月 3 日，Figma 推了一個完全不同方向的東西。

Figma canvas 活進了 ChatGPT 裡。

問題反轉了。🧵

---

**[Tweet 2]**
實際上線的是什麼：

一個即時多人 Figma canvas，嵌進 ChatGPT 裡。

你的團隊在 Figma 實時編輯。ChatGPT 在旁邊看著。Figma agent 在對話上下文裡跑。你可以 select 任何元素，直接給 ChatGPT 具體的設計上下文。

AI 是 host。Figma 是 panel。

---

**[Tweet 3]**
Adobe 在九月先走過這條路。

Creative Cloud 變成 ChatGPT、Claude、Slack、Copilot、Gemini 的 plugin。五個 AI assistant。CC 從創意平台變成 AI 的 execution infrastructure。

Figma 現在走同樣的 arc。

---

**[Tweet 4]**
這改變了什麼：

以前 → 你在 Figma 工作。要用 Claude 時再開另一個分頁。

現在 → 你在 ChatGPT 工作。Figma canvas 是同一個視窗裡的面板。隊友從同一個對話加入。

你工作發生的地方改變了。

---

**[Tweet 5]**
OpenAI DevDay 2026（9 月 30 日）說得很清楚：context assembly 才是真正的瓶頸，不是模型品質。

當時 Figma 的答案是從設計工具內部來解——MCP、agent in conversation、Make。

這次是從另一側解。AI 對話負責組裝 context。Figma 是 execution surface。

---

**[Tweet 6]**
兩個方向解同一個問題：

→ Figma 在 ChatGPT 裡：AI 對話是 context assembly layer，Figma 是 editor
→ Figma MCP：coding agent（Claude、Cursor）從 terminal 呼叫 Figma operations

兩個都對。不同的工作流入口。同一個方向：Figma 是服務，不是目的地。

---

**[Tweet 7]**
誠實的 caveats：

→ Code layers 還是要用 native Figma 介面
→ File access settings 還在 Figma 裡
→ Figma AI credits 在 ChatGPT 裡用 Figma agent 一樣消耗——不只是 OpenAI usage
→ 每個 user 有獨立 sandbox per file（Figma 安全性 blog 12/2）
→ 移動的是 collaboration + AI prompting layer，不是全功能對等

---

**[Tweet 8]**
重新框架：

Figma 曾經是設計發生的地方。
Figma agent + MCP 把它變成 AI 可以呼叫的服務。
現在 Figma 直接嵌進 AI 工具本身裡。

重力中心移動了。

設計工具 → AI execution surface。
不是反過來。
