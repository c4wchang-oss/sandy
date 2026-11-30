# 主題一：Krea Motion — 程式碼驅動的動態圖形，不是 Diffusion
# 平台：X（Twitter）Thread
# 語言：繁體中文
# 日期：2026 年 11 月 30 日
# 來源：krea.ai/motion + krea.ai/docs/changelog — 2026 年 11 月 26 日

---

## X THREAD

**[Tweet 1 — Hook]**
Krea Motion 這週上線了。

它是一個動態圖形編輯器，底層用的是程式碼推理模型（Fable 5.2）。

不是 diffusion 影片模型。

這不是個小細節——這就是整個架構決策的核心。

🧵

---

**[Tweet 2]**
在功能列表前，先釐清一個根本差異。

AI 動態工作分成兩種截然不同的類型：

**影片生成：** 素材、B-roll、敘事片段。Diffusion 模型（Kling、Seedance、Veo 3）在這裡很擅長。

**動態圖形：** 動畫標題、kinetic text、UI demo、數據圖表。這些是結構化、幾何精確、文字依賴性強的圖層。

Diffusion 模型在第二類上很差——時間漂移和幾何扭曲會破壞你最需要的精確度。

Krea Motion 是為第二類建的。

---

**[Tweet 3]**
架構決策：底層用 Fable 5.2（程式碼推理模型），而不是 diffusion。

用程式碼寫動畫：
→ 沒有時間漂移（每一幀是計算出來的，不是近似值）
→ 沒有幾何扭曲（形狀保持形狀）
→ 文字正確渲染（字面的，不是合成的）

這就是它能做好動畫標題、callout、UI mockup 動畫和數據圖表的原因。這些圖層需要程式碼的精確度，而不是 diffusion 的近似。

---

**[Tweet 4]**
它推出了什麼：

- 動畫標題 preset（社群貼文、發表、公告用 kinetic typography）
- UI 風格動畫 preset（介面 mockup 動畫、demo flow）
- 動畫圖表 preset（動態數據視覺化）
- MP4 和 keyframe 匯出
- 模板搭配「在 Claude 中編輯」
- MCP 腳本化：透過 Krea MCP 一次最多跑 5 個 Motion 匯出

Preset 不只是速度捷徑。它們為常見動態圖形類型編碼了結構化的工作流程——跟 Layoza（71 個動態機制）一樣的 constraint-first 原則，但專門應用在結構化輸出的圖層上。

---

**[Tweet 5]**
MCP 腳本化值得單獨提出來說。

透過 Krea MCP 一次最多 5 個 Motion 匯出，可以從 Claude Code 或 Cursor 腳本化。

這讓動態圖形成為 agent 工作流程中的一個步驟，而不只是面向人類的編輯器。

你可以寫：「為這 5 個產品畫面，各生成一個動畫標題和數據圖表開場，使用 launch preset → 匯出 MP4。」

那個迴圈在結構化動態圖層上就閉合了。Diffusion 影片做不到這個——每次跑漂移太多。

---

**[Tweet 6]**
Krea Motion 在動態工具演進軌跡中的位置：

Jitter AI Opus 5.5（10/3）：高能力動畫與可編輯圖層
Figma Motion custom styles（10/6）：Library 層級的動態 token
Layoza（10/19）：71 個情境感知機制，Web 設計動態的結構化限制
Krea Motion（11/26）：為影片 AI 難以處理的圖層設計的程式碼驅動結構化動態圖形

每個填補了不同的圖層。Krea Motion 明確針對：「我需要社群貼文的動畫標題和 UI demo 動畫。」不是「我需要影片素材。」

---

**[Tweet 7]**
誠實的說明：

→ 可以免費試用，但：商業授權需要付費方案（Basic = $9/月）。免費方案的商業授權立場官方未明確說明。
→ 每次生成的費用：Krea 沒有說明 Motion 是否從你的 compute unit 配額扣除，或以什麼費率計算。「免費試用」≠ 不知道計量方式就能日常使用。
→ 推出時文件有限。匯出規格、時長限制、長寬比：未公布。
→ 不是完整的動態設計工具。複雜的動態設計、角色動畫、合成：仍然是 After Effects 或 Jitter 的領域。
→ Krea MCP 匯出：一次最多 5 個。平行化是核心價值，不是無限擴展。

---

**[Tweet 8]**
重新框架：

AI 動態工具的問題不是「它能製作影片嗎？」

而是：你的動態工作中，哪些圖層需要時間精確度，哪些需要創意生成？

素材 → Diffusion 影片模型。
結構化動態（標題、UI demo、圖表、kinetic text）→ 程式碼驅動生成。

Krea Motion 是迄今為止最清楚展示這個區別的工具——而不是試圖兩者都做。

[Krea Motion · krea.ai/motion · 2026 年 11 月 26 日]

---
