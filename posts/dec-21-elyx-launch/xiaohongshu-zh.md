# Topic 2: Elyx 1.0 — 設計檔案成為程式碼公民
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 21, 2026
# Format: Review / Analysis

---

## XIAOHONGSHU POST

**Title:** Elyx 1.0：Sketch 創辦人對 AI 設計架構的不同賭注

---

Elyx 在 12 月 17 日推出了 1.0。來自 Sketch 的共同創辦人（Pieter Omvlee 和 Emanuel Sá）。免費可以開始用。而且它在提出一個和今年所有其他 AI 設計工具完全不同的論點。

這個論點：問題不是 AI 品質。是設計活在哪個媒介裡。

**Elyx 是什麼：**

① .elyx 檔案格式——純文字，人類可讀，以 files、imports、components、tokens 和 overrides 為結構。可以在 Git 裡 diff。住在你的 source code 旁邊，同一個 repo 裡。

② 視覺編輯器——可在 macOS（需要 Apple Silicon，macOS Tahoe 26）、Windows 和 Linux 上使用。可以匯入真正的 React components，讓設計和實作保持錨定在同一個事實上。

③ 免費 CLI——任何 agent（Claude Code、Codex、任何 harness）都可以讀、寫、lint、inspect 和 render .elyx 檔案，不需要 MCP、沒有速率限制、沒有 vendor lock-in。

**為什麼這在結構上是不同的：**

今年每個設計工具的 AI 整合都用同一個模式：MCP server 把 agent 連接到一個 cloud hosted 的檔案。有速率限制。每次 session 的 tools 是有限的。Agent 通過 bridge 讀寫。

Elyx 跳過了 bridge。.elyx 檔案是你檔案系統裡的純文字。和程式碼同一個地方。Agent 讀設計的方式和它讀程式碼一樣——直接讀。

**Jets（Pro 方案）：多 agent 並行設計工作：**

多個 agent（「jets」）同時在同一個 canvas 上工作，每個有自己的任務。他們的游標顯示每個在哪裡工作。如果你給他們不同的 layers 或 files，不會有衝突。Sub-jets：一個協調 jet 可以把任務委派給專門 sub-jets（每個 screen 一個、每個 component 一個），然後把結果整合在一起。

**實際工作流程：**

→ 在 canvas 上選取 layers → Command-J → 語音或打字 prompt → jet 從你指的地方開始
→ 同時在不同 screens 上跑探索 jets
→ Agent 可以在同一個 session 裡讀設計上下文（.elyx 檔案）和寫程式碼

**誠實的 caveats：**

→ macOS：需要 Apple Silicon + macOS Tahoe 26——不是每個設計師的機器都符合
→ 即時協作（live multiplayer）= 快來 Pro，現在還沒有
→ 排程（讓 jets 在夜間跑）= 路線圖上，現在還沒有
→ 設計生態系統還是 Figma 形狀的。.elyx 是個典範轉移賭注，不是現在大多數團隊的實際遷移路徑
→ 免費版 = 一次只有一個 agent；jets 需要 Pro 訂閱

**現在這適合誰：**

每天都在跟程式碼一起工作的設計師。設計和工程已經在同一個 repo 的團隊。任何對 MCP 速率限制感到沮喪、想要 agents 在夜間做設計探索的人。

**它引發的問題：**

我們花了 18 個月建立基礎設施讓 agents 存取 cloud 設計工具。Elyx 在問：如果那個基礎設施本身就是問題呢？

#Elyx #AI設計 #設計工具 #UX設計 #設計系統 #AI工作流程 #設計工程 #AgentNative設計

---

