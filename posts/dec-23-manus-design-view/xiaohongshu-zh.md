# Topic 2: Manus Design View — Mark Tool + 視覺指向 Pattern（第七個實例）
# Platform: 小紅書 (Xiaohongshu)
# Language: Traditional Chinese
# Date: Dec 23, 2026
# Format: 教學 / Pattern 整理

---

## 小紅書貼文

**標題：** 所有認真在做的 AI 圖片編輯器，現在都有「指著它改」這個機制——這是為什麼

---

Manus 在 12 月 22 日推出了 Design View。由 Google Nano Banana Pro 驅動，在 Manus 的 agent 工作流裡加入了手術式圖片編輯。核心功能：Mark Tool，讓你在 AI 圖片上選取一個區域並描述要改什麼——只有那個區域更新，其他地方完全不動。

這是我追蹤到的第七次這個相同 pattern 獨立落地了。完整紀錄在這裡：

**7 個工具的視覺指向 pattern：**

① MagicPath（2026年10月）
在 ChatGPT canvas 上指著一個元素 → 它成為你下一條訊息的 context。
表面：AI canvas

② Skisso（2026年10月）
在 live 網站上選取任何元素 → 生成精準的 CSS diff 給 coding agent。
表面：Live production UI

③ Ilse（2026年10月）
點擊跑起來的 dev app 裡的 React 元件 → agent 拿到確切的檔案路徑＋行號。
表面：跑起來的 dev app

④ Onlook（2026年11月）
跟 Ilse 一樣，用於 local-first 的生產 app。
表面：本機 app

⑤ Hexby v0.4（2026年11月）
Mobile UI 層——長按在跑起來的 React Native app 上選取。
表面：Mobile app

⑥ Tencent Miora（2026年12月）
多模態創作裡的圈選＋描述。
表面：多模態創作

⑦ Manus Design View（2026年12月）
Mark Tool——在 AI 圖片上選取區域 → 只有那個區域改變。
表面：AI 圖片編輯 ← 新

**為什麼這個 pattern 一直收斂到同一個答案：**

① 文字描述 = 模糊。「改左上角的那個抱枕」AI 和你理解的不一定一樣。
② 視覺選取 = 精準。那個區域就是 brief。沒有翻譯層。
③ 這個 pattern 在 canvas、live CSS、dev app、mobile、多模態創作、現在 AI 圖片編輯上，都成立。

**Manus 的新東西：**

Batch editing：一次標記多個區域，各自加指令，一次送出。把你的判斷集中在一個決策步驟，而不是每個改動來回一次。

Mobile：長按標記，語音輸入指令。在手機上，在任何地方做 AI 圖片編輯。

**誠實的 caveats：**

→ Mark Tool 品質取決於模型隔離選取區域的能力——邊界清楚 = 很好；複雜交疊元素 = 記得確認
→ Design View 整合在 Manus agent 工作流裡，不是獨立工具
→ Nano Banana Pro 驅動——同樣的 caveat 也適用（邊界清楚的區域好用，複雜構圖記得確認）

**重新定框：**
文字 prompt = 創作新東西。
視覺選取 = 編輯已有的東西。

這個區別現在已經是架構層級了。如果你的 AI 編輯工具還做不到這個，它已經落後了。

#ManusAI #AI圖片編輯 #AI設計工具 #UX設計師 #設計工作流 #SeniorDesigner #AI工具 #Nano Banana

---
