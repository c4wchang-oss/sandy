# 主題二：Canva Developer Platform — Service Account + Craft via API
# 平台：Threads
# 語言：繁體中文
# 日期：2026 年 11 月 29 日

---

## THREADS POST

**長篇個人觀察：**

平台反轉的故事已經累積了一段時間。Adobe 在 9 月變成了 AI 執行基礎設施——Creative Cloud 現在實際上是一個讓 ChatGPT、Claude、Slack、Copilot 和 Gemini 呼叫的 plugin。Canva 這週發生的事是同樣的模式，但在 backend 服務層。

11 月 24 日的更新加了三件事：service account（不需要個人登入的 backend 工作流程呼叫 Canva）、REST API 計費（創意功能作為有定價的 API 服務）、以及 Craft——Canva 自家設計訓練的圖片模型——現在透過 REST API 和 MCP 開放給任何第三方產品。

那個 72% 的數據是我一直在思考的。10 月份，72% 的 Canva MCP 指令是 agent 下的。不是設計師，不是內容團隊——是 agent。Canva 設計 MCP 是給跟 AI assistant 一起工作的人用的。實際的使用模式已經反轉了：agent 是主要用戶。當這成為事實，這個產品不再是設計工具，它是基礎設施。

這創造的治理問題是真實的。11 月 1 日我們提到 Canva MCP 只支援每用戶授權——每個人各自連自己的帳號，沒有組織層級的控制。Service account 部分填補了這個缺口，但只針對 REST API 界面。MCP 仍然需要個人授權。所以這個分拆是：REST API backend 工作流程可以被中央治理，MCP 創意工作流程仍然是個人治理。這不是他們填補的缺口，而是刻意的架構分工。

Craft via API 對市場的影響值得單獨追蹤。Canva 在設計模板庫上訓練了 Craft——它把視覺層次和文字排版理解為設計決策，不是攝影構圖。那個模型現在作為商品服務開放，任何產品都可以呼叫。能夠產出可編輯輸出的品牌安全圖片生成，不再是 Canva 內部的差異化優勢，而是 Canva 現在作為基礎設施賣給其他產品的東西。

誠實的問題是：如果 agent 是你的主要用戶，當沒有設計師在迴圈裡的時候，誰在做品牌治理？

---

**簡短直接的感想：**

10 月份 72% 的 Canva MCP 指令是 agent 下的。設計工具的主要用戶現在是非人類。

Canva 剛推出了 service account + Craft 模型 via API。創意設計現在是任何產品都能在 backend 呼叫的基礎設施。

DesignOps 的問題：當 Canva 在你的 backend 不需要任何人批准就跑著，誰來治理 agent 用 Canva 建了什麼？

---
