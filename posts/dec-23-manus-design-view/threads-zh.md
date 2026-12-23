# Topic 2: Manus Design View — Mark Tool + 視覺指向 Pattern（第七個實例）
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 23, 2026

---

## THREADS POST

**Long-form personal reflection (長文個人觀點):**

七個工具。同一個答案。

我追這個 pattern 好幾個月了：每個在「編輯」這件事上認真做的 AI 設計或圖片工具——不只是生成——最後都會落地到同一個解法。不要用文字描述你想改哪個區域。指著它。

這週 Manus 推出了 Design View，核心是 Mark Tool。在 AI 生成的圖片上選取一個區域，描述你想改什麼，只有那個區域更新。地板不動、窗戶不動，你指到的那塊抱枕——現在換成鼠尾草綠了。

之前的案例：MagicPath 讓你在 ChatGPT 的 canvas 上指著元素設定 context。Skisso 讓你選取 live UI 元素生成精準的 CSS diff 給 coding agent。Ilse 在你跑起來的 React app 裡點擊元件，直接給 agent 確切的檔案位置。Onlook 在本機做同樣的事。Hexby 把這個帶到了 mobile。Tencent Miora 在多模態創作裡加入了圈起來＋描述。

Manus 是第七個。它把這個 arc 在 AI 圖片編輯這個表面上關閉了。

Pattern 現在完全確認了：選取是 AI 工具的編輯介面。文字 prompt 是拿來創作新東西的。要修改——特別是「其他地方完全不動，只改這個」那種手術式修改——在每個表面上，選取都是答案。

Manus 的實作裡有個更細節的地方值得說：batch editing。標記多個區域，各自加指令，一次送出。這不只是速度問題，是把你的判斷集中在一個決策步驟——我一次把所有的選擇都做完，而不是針對每個改動分別反應。這是本質上不同的工作流 pattern。

Mobile 的角度也是新的。長按標記，語音指令，在 mobile 上 batch。在任何地方拿手機做 AI 圖片編輯，用語音。那是跟坐在桌前的設計師完全不同的情境，也是值得觀察的新使用場景。

誠實的 caveat：Mark Tool 的品質取決於模型隔離選取區域的能力。邊界清楚的簡單區域——很好用。複雜、彼此交疊的元素——記得仔細確認結果。

「指著它」這個 pattern 現在已經是 table stakes 了。任何還要求你用文字描述區域的 AI 編輯工具，都已經落後了。

---

**Short punchy take (短句有力收尾):**

七個 AI 工具。同一個答案。編輯的時候選取優於描述。

文字 prompt 用於創作。視覺指向用於修改。

這個區別現在已經是架構層級的東西了。

---
