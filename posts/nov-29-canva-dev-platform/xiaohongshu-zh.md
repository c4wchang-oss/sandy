# 主題二：Canva Developer Platform — Service Account + Craft via API
# 平台：小紅書
# 語言：繁體中文
# 日期：2026 年 11 月 29 日

---

## 小紅書貼文

**Canva 剛把開發者架構分成兩條路——這對品牌治理意味著什麼**

10 月份 72% 的 Canva MCP 指令是 agent 下的，不是人下的。那個數據告訴你 Canva 現在實際上是什麼。而他們 11 月 24 日的平台更新把這件事正式化了。

---

**剛宣布的內容：**

1. **Service account** — Backend 工作流程現在可以用 client credentials（OAuth 2.0 client_credentials flow）呼叫 Canva。不需要個人 Canva 登入，你的平台以 app 的身份授權，不是以人的身份。

2. **REST API 計費** — API credits 現在可以購買。Backend 產品現在可以嵌入 Canva 的創意功能（圖片生成、去背、設計自動填充），有可預測的 API 計費。

3. **Craft 模型 via REST API 和 MCP** — Canva 自家的圖片生成模型現在作為任何產品都可以建立在上面的基礎設施開放了。以前只能在 Canva 自己的產品裡用。

---

**兩條開發者架構路線：**

**MCP = 每用戶創意工作流程**
- 每個用戶連接自己的 Canva 帳號
- AI 工具（Claude、Cursor、ChatGPT）代表那個人觸發 Canva
- 他們在自己的設計、素材、模板上工作
- 組織層級沒有中央品牌治理

**REST API + Service account = 平台層級的創意 backend**
- 你的 backend 以 app 的身份授權一次
- 代表平台（不是個人用戶）呼叫 Canva
- 中央計費，中央存取控制
- 用戶不需要 Canva 帳號

相同的能力，不同的授權模式，不同的治理界面。

---

**Craft via API 意味著什麼：**

Canva Craft 不是一般的圖片模型：
- 在 Canva 設計模板庫上訓練（不是在照片上）
- 把視覺層次、文字排版、佈局結構理解為設計決策
- 兩階段架構：（1）規劃模型解讀 prompt → 寫出構圖計畫 → （2）渲染模型執行
- 輸出：有 Magic Layers 的 2K 可編輯設計（不是平面 PNG）

以前：只能在 Canva 產品內部使用。
之後：任何第三方產品都可以透過 REST API 或 MCP 呼叫它。電商平台、DAM 系統、品牌管理軟體可以嵌入具備設計感的圖片生成，不用建自己的模型。

這是 Canva 把他們的設計模型當作商品服務來賣。

---

**重要的治理分拆：**

**Service account 解決了什麼：**
- Backend 工作流程有單一平台身份（不綁定任何員工帳號）
- API 計費集中到團隊帳號
- 員工離職後自動化工作流程不會中斷

**Service account 沒解決的：**
- MCP 仍然需要個人用戶授權。Claude/Cursor/ChatGPT 工作流程 = 沒有 service account 路徑。
- 每個團隊限一個 service account（僅限 Business、Teams、Nonprofit 方案）
- Craft via API 意味著你的品牌治理現在也涵蓋生成參數，不只是人們用什麼模板

**仍然存在的缺口：**
如果你的品牌團隊用 Claude + Canva MCP 做創意工作，那仍然是每人各自授權。中央治理 = 只能靠 REST API。你無法跑中央治理的 MCP 創意工作流程。

---

**現在對誰最有價值：**

**Service account + REST API 計費：**
適合：在自己軟體裡嵌入 Canva 功能的產品團隊。電商平台、內容管理工具、品牌自動化軟體。Canva 變成你呼叫的一個創意 API，不是你用戶打開的產品。

**Craft via API：**
適合：任何需要具備設計感（不只是照片真實感）的圖片生成、且要可編輯輸出的產品。社群媒體排程工具、簡報軟體、行銷自動化平台。

**現有 Canva MCP 用戶：**
MCP 沒有改變——仍然是每用戶授權。10 月提到的治理缺口在 MCP 工作流程上仍然存在。

---

**誠實的前提：**

- Service account 只限 REST API，不適用 MCP
- 每個團隊限一個 service account，僅限 Business/Teams/Nonprofit 方案
- 規模化的 API credit 成本 = 推出 backend 工作流程前先算清楚
- 基於 URL 的品牌套件草稿讀的是已部署狀態（繼承品牌偏移，不是設計意圖）
- Craft via REST API = 同樣的 brief 品質天花板問題；模糊的 prompt → 可編輯但通用的輸出

---

**那個 72% 值得更多關注**

10 月份 72% 的 Canva MCP 指令是 agent 下的。這不是個小注，這意味著：
1. 這個產品事實上的主要用戶是非人類
2. 為人類美學優化的 UI 決策現在也需要處理機器可解析性
3. 當 agent 在沒有人審查每個輸出的情況下跑工作流程，品牌治理就變成結構性的（架構），不是社會性的（好好請人遵守）

這正是為什麼 service account + API 計費 + Craft via API 同時出現。Canva 在為一個 agent 是主要創意執行者的世界建立基礎設施。

#CanvaMCP #CanvaAPI #ServiceAccount #CraftAPI #設計基礎設施 #AI設計工具 #品牌治理 #DesignOps #AI工作流 #平台設計

---
