# Threads — Stylus (ZH)
# Dec 25, 2026

---

**Long-form post:**

Stylus 在聖誕夜上線了，外界稱它為「設計師的 Cursor」。

這個定位方向上是對的。但更有意思的不是這個產品本身——而是它提出的論點：為什麼在它之前的所有方案都走錯了。

---

過去 18 個月，AI 設計工具的架構堆疊走向了同一個 workaround：

拿一個現有設計工具（Figma、Sketch、Illustrator）。寫一份描述它的 constraint 文件（DESIGN.md、Library Guidelines）。建一個 MCP server 讓 agent 可以讀取和編輯。寫 skills 告訴 agent 怎麼正確使用這個工具。

這個方法有用。我追蹤了很久，它確實有用。但每個步驟都是一次翻譯，而每次翻譯都會掉資訊。

設計檔案是一種格式。Constraint 文件是另一種格式。MCP server 在它們之間詮釋。Agent 是在對一個詮釋的詮釋上工作。

---

Stylus（還有 12/17 上線的 Elyx）提出的是另一個論點：

修格式本身。

XSVG 是 SVG 的 XML 擴展格式。文字保持為文字物件。形狀保持為形狀。特效保持活躍。所有東西都是可以定址的。MCP server 暴露完整的 document tree 和空間索引——agent 操作的是真實的物件，不是對物件的描述。

Elyx 用 `.elyx` 格式做同樣的事——純文字、可以 git diff、和你的 source code 放在同一個 repo。

兩個獨立團隊。同一週。同樣的賭注。

---

Stylus 的作者追蹤機制值得單獨講。

每一次編輯都標記是誰做的——是你還是 agent。Branch history 保留了你探索過的每個方向。Agent 的實驗 A 和你的方向 B 都活在 commit graph 裡，誰也不覆蓋誰。

這是你把編輯權限分享給 agent 之後，讓這件事可信的架構設計。

「AI 覆蓋掉我的工作」這個問題本質上是個檔案格式問題。如果格式追蹤了作者，它就不可能發生。

---

誠實的注意事項，因為確實有：

Stylus 是 v1.0.9，12/24 才上線。設定需要登入、安裝本地圖片模型（FLUX.2 Klein）、透過 CLI 工具連接你的 agent。每個步驟都可以跳過，但第一次上手的摩擦是真實的。

「設計師的 Cursor」是 Cursor 花了好幾年才贏得的稱號。Stylus 方向正確，但現在確實是非常早期的軟體。

XSVG 格式才是最值得關注的東西。Editor 只是載體。

---

真正的重新框架：

我們花了 18 個月在錯誤的河流上建更好的橋。

Elyx 和 Stylus 在問：我們是不是應該移動這條河？

這是個更難贏的賭注。但它的論點在結構上更乾淨。

stylus.dev——免費桌面應用程式。

---

**Short punchy take:**

整個 constraint doc stack（DESIGN.md → MCP → skills）是在補一個格式問題的洞。

這週上線的兩個工具都說：從上游修。

他們可能是對的。
