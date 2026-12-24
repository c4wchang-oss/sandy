# Threads Post — Origami Studio：開源 + MCP 預設開啟
# Dec 24, 2026

---

Origami Studio 決定了一整個世代的觸控互動設計方式。Facebook 的手勢導覽、Instagram 的 scroll 物理效果、Messenger 的輸入指示——全部都在 Meta 自己用的這個工具裡做的，絕大多數人根本沒用過它。

上週，Meta 把它開源了。Apache 2.0，全部包含在內。

預期的新聞標題會聚焦在授權和大小（790,000 行，單一 commit）。但我一直在思考的細節是隨之附帶的東西：一個 MCP server，預設開啟，測試檔案裡的 sample client 是 Claude Code。

Origami 以視覺化 patch graph 的形式運作。手勢、狀態、邏輯、動畫——全部以節點的形式接線，可以檢視和修改。本質上是一個互動行為的視覺化程式設計環境。MCP 介面給了 agent 直接存取這個 graph 的能力：詢問某個手勢的運作方式、導航到處理特定狀態的 patch、做修改、重啟原型驗證。

每次 agent 的編輯是一個 undo step。這個架構細節值得多想一下——agent 的編輯和人的編輯在同一個 undo 鍊裡，沒有獨立的不透明「AI 層」，沒有岔開的狀態。在 agent 旁邊工作的人可以看到、驗證、撤銷一切。

這跟那些從 prompt 生成原型的工具不一樣。這個 MCP 介面是為了理解和修改已存在的互動邏輯而建的。那才是真實的原型工作流程：不是「從零建立」，而是「幫我理解為什麼這個轉場狀態不一致，然後修正它。」

老實說的 caveat：OSS build 裡有幾個渲染功能是 stand-in。Background blur 當作普通 layer 渲染。Layer effects 不套用。Keyframes animation layer 不渲染。AR 全都是 no-op。這些全都是樣式層的功能，不是互動邏輯。如果你用 Origami 做高保真視覺，你會注意到。如果你做的是互動建模和行為規格，核心是完整的。

沒有 git 歷史，單一 commit。機構知識活在 patch 裡。

大框架：大部分工具是在封閉 codebase 上做 agent interface。Meta 是開源 + MCP 預設開啟，同時做。那是不同的賭注：不是「控制對工具的存取才有價值」，而是「讓互動建模層對任何在你旁邊工作的 agent 都可以檢視和編輯，才有價值。」

origami.design | Apache 2.0 | facebookincubator/origami-oss
