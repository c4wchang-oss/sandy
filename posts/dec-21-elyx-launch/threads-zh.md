# Topic 2: Elyx 1.0 — 設計檔案成為程式碼公民
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 21, 2026

---

## THREADS POST

**Long-form personal reflection:**

九月的時候我在 Elyx 還在 beta 期間就寫過它了。當時的 frame 是：設計檔案格式作為 AI 整合的設計決策。每一個 MCP bridge、每一個 DESIGN.md、每一個 constraint document，都是針對「設計檔案不是為 agent 讀寫而設計的」這個事實的 workaround。

Elyx 在 12 月 17 日推出了 1.0。而這個賭注正是我想的那樣。

他們的 launch post 說得很直接：「Agent 擠過一條窄小的、有速率限制的 MCP straw，把設計寫進一個 cloud silo。然後另一個 agent 再通過同一根 straw 把它吸出來實作。」他們不是在討論哪個設計工具有更好的 AI 功能。他們在論證設計活在的那個媒介是錯的。

他們的答案：.elyx 檔案。純文字。人類可讀。可以在 Git 裡 diff。住在你的 source code 同一個 repo 裡。免費的 CLI 意味著任何 agent——Claude Code、Codex、任何東西——都可以直接讀寫設計，不需要 MCP server、不需要速率限制、沒有 vendor lock-in。Design drift 變成一個 git diff。設計 review 發生在和程式碼 review 同一個 pull request 裡。

Jets 功能（Pro 方案）才是真正的頭條，如果你在思考多 agent 工作流程的話。多個 agent 同時在同一個 canvas 上工作，每個有自己的任務。一個探索 layout。一個處理一個 screen。一個精煉一個 component。Sub-jets 更進一步——一個協調 jet 把工作委派給專門 jet 然後整合回來。

這是 coordinator-worker 架構直接內建在設計工具裡。不是透過某個外部 orchestration 層貼上去的。

誠實的 caveats：macOS 需要 Apple Silicon 和 macOS Tahoe 26，不是每個人都有。即時協作和排程（Pro 路線圖承諾的東西）還沒上線。免費版是單一 agent。而且設計生態系統還是 Figma 形狀的——.elyx 是一個還沒發生的典範轉移的賭注，不是現在大多數團隊的實際遷移路徑。

它引發的更深層問題：我們花了 18 個月在 cloud 設計工具上面建立 agent 存取。MCP servers、constraint documents、skills、agent harnesses——全都是在連接 agent 和一個不是為它們建的檔案格式的翻譯層。Elyx 在論證翻譯層就是問題，不是解決方案。

我不知道這個論點會不會贏。但這是我見過的最連貫的替代論點，對抗其他所有東西都在建的 cloud-tool-plus-MCP 模型。

Sketch 的共同創辦人建了第一個讓設計檔案感覺像真正的軟體 artifact 的工具。這是對同一個直覺的第二次嘗試。

---

**Short punchy take:**

Elyx 1.0 是 .elyx 檔案格式的正式版。純文字，可以 Git diff，住在你的 repo 裡，任何 agent 都可以用的免費 CLI。

這個論點：每一個 MCP bridge 和 constraint doc 都是針對錯誤媒介的 workaround。把設計放進檔案系統。和程式碼同一個地方。

---

