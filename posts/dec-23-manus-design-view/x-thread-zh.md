# Topic 2: Manus Design View — Mark Tool + 視覺指向 Pattern（第七個實例）
# Platform: X (Twitter) Thread
# Language: Traditional Chinese
# Date: Dec 23, 2026
# Source: Manus Design View blog post, Dec 22, 2026 (manus.im/blog)

---

## X THREAD

**[推文 1 — Hook]**
「指著它改」這個 pattern 剛落地到 AI 圖片編輯上了。

七個工具。同一個答案。

🧵

---

**[推文 2]**
Manus 這週推出了 Design View。

標題：Nano Banana Pro 驅動的 AI 圖片編輯器。

真正的故事：Mark Tool。在 AI 生成的圖片上選取一個區域 → 描述要改什麼 → 只有那個區域更新。地板不動、窗戶不動，你指到的那塊抱枕被換成鼠尾草綠了。

---

**[推文 3]**
這個 pattern 我追蹤好幾個月了。

MagicPath：在 ChatGPT canvas 上指著元素設定 context。
Skisso：選取 live UI → 給 coding agent 的 CSS diff。
Ilse：點擊 dev app 元件 → agent 拿到確切的檔案位置。
Onlook：本機版，同樣原則。
Hexby：mobile UI 層。
Tencent Miora：多模態創作裡的圈選＋描述。

Manus：AI 圖片編輯層。第七個。

---

**[推文 4]**
這個 pattern 為什麼一直收斂到同一個答案：

用文字描述「左上角那個」很容易有歧義。
直接選取就沒有。

當你在編輯一個已經存在的東西，視覺選取在正確的層面上消除歧義。

文字 prompt 用於創作新東西。視覺選取用於編輯既有的東西。

---

**[推文 5]**
Batch editing 的機制值得注意。

標記多個區域，各自加指令，一次送出。

不只是速度的問題。這是把你的判斷集中在一個決策步驟，而不是針對每個改動分別反應。

這是本質上不同的工作流 pattern。

---

**[推文 6]**
整合的角度很重要。

Manus 本來就是 agent 工具。Design View 在 agentic 工作流裡加了視覺操作層。

第一步：生成素材。
第二步：用 Mark Tool 修特定區域。
第三步：透過 text edit mode 加文字到 poster 上。

Agent 在步驟之間不打斷你。

---

**[推文 7]**
Mobile 是真正新的面向。

長按標記區域，語音輸入指令，在 mobile 上 batch 操作。

在任何地方拿手機做 AI 圖片編輯，用語音指令。那是跟坐在桌前的設計師完全不同的情境，也是跟「Figma 使用者」不同的族群。

---

**[推文 8 — 結尾/重新定框]**
Pattern 確認了。現在已經是 table stakes。

文字 prompt：創作新東西。
視覺選取：編輯已有的東西。

任何還要求你用文字描述區域的 AI 編輯工具，都已經落後了。

Manus Design View：manus.im · 所有用戶 · 現在就可用。

---
