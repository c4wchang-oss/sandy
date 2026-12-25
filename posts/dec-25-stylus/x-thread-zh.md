# X Thread — Stylus (ZH)
# Dec 25, 2026

---

**Tweet 1 (hook)**
同一週，兩個工具提出了同一個激進論點。

Elyx（12/17）和 Stylus（12/24）不是在設計工具裡加 AI。

他們在重新定義 AI 能直接操作的檔案格式本身。

---

**Tweet 2**
現在的 AI 設計工具流程長這樣：

Figma → DESIGN.md → MCP → agent → 產出 → 貼回 Figma

每一層都是翻譯。每次翻譯都會掉資訊。

Elyx 和 Stylus 的論點一樣：解決源頭的格式問題，不要一直補 bridge。

---

**Tweet 3**
Stylus 用的是 XSVG——SVG 的 XML 擴展格式。

形狀、文字、漸層、特效全都保持為可編輯物件。
不壓平。不轉像素。

MCP server 把完整的 document tree + 空間索引暴露出來。
Agent 可以精確 render、量測、直接修改。

沒有翻譯層。

---

**Tweet 4**
最讓我注意到的是作者追蹤機制。

每一次編輯都是 commit graph 裡的一個節點，標記是誰做的。
Agent 的編輯和你的編輯在歷史記錄裡是分開的。

你能看出是 Codex 改了 icon 還是你自己調了字距。
這不只是 UX 細節，這是整個信任架構的設計。

---

**Tweet 5**
Branch history 讓探索不用付出「失去版本」的代價。

Agent 試方向 A。你探索方向 B。
兩個都存在 graph 裡。誰也不覆蓋誰。

這是「AI 嘗試了某個方向然後我的東西不見了」問題的正確答案。
Wonder（10月）用 auditable memory 解決這個問題。Stylus 在檔案層就解決了。

---

**Tweet 6**
Visual pointing 是內建的。

你標記一個區域 → agent 只改那個區域。
不是文字描述。是空間選取器。

這是我從 10 月開始追蹤的第 8 個同類案例：
MagicPath → Skisso → Ilse → Onlook → Hexby → Miora → Manus → Stylus

畫布 / 在線 CSS / dev app / 手機 / 多模態 / AI 圖片 / 向量圖形。

---

**Tweet 7**
誠實的注意事項：

這是 v1.0.9，12/24 才剛上線。設定需要登入、裝本地模型、透過 CLI 連接 agent——每個步驟都可以跳過，但都是真實的摩擦。

「Cursor for graphic design」是個方向性的說法。Cursor 花了好幾年才贏得這個稱號。

值得關注。今天不值得押上客戶專案。

---

**Tweet 8 (CTA)**
真正的訊號不是 Stylus 本身。

是兩個獨立工具在同一週做出了同樣的賭注：

那一整套 constraint doc stack（DESIGN.md → MCP → skills）是在錯誤格式上面補的 workaround。

他們對不對，對接下來 2–3 年的設計工具版圖影響很大。

stylus.dev 免費。裝起來理解這個論點本身就值得。
