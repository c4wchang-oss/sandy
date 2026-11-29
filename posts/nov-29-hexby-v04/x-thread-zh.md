# 主題一：Hexby v0.4 — 行動裝置進入 Production 程式碼畫布
# 平台：X（Twitter）Thread
# 語言：繁體中文
# 日期：2026 年 11 月 29 日
# 來源：hexby.ai/releases — 2026 年 11 月 27 日

---

## X THREAD

**[Tweet 1 — Hook]**
Hexby 這週推出了 React Native + Expo 支援。

行動裝置剛進入了 production 程式碼畫布的世界。

現在這個模式橫跨了 Web、Mobile、還有從零開始的新專案——全都在真實運行的 codebase 上，不是 mockup。

🧵

---

**[Tweet 2]**
先快速說清楚 Hexby 是什麼。

它是一個 production 程式碼畫布——跟 Dessn（雲端）和 Onlook（本機/Mac）的終極目標一樣。畫布就是真實運行的 app。你的 AI assistant 編輯真實的檔案，改動是真正寫進 git 的。

v0.3（11 月 10 日）：Design mode（在 live canvas 上直接用 Figma 式操作）、review board、Angular/Vue/Nuxt 支援。
v0.4（11 月 27 日）：React Native、Expo、從零開始、在 app 上釘 feedback。

---

**[Tweet 3]**
v0.4 具體新增了什麼：

**React Native + Expo：** 在 Hexby 裡預覽、編輯、review 你的 Mobile UI——跟 Web 工作流程完全一致。Design mode 視覺編輯 + AI chat + branch review，現在也支援 Mobile 螢幕。

**從零開始：** 選擇 Next.js、React、Angular、Vue、HTML/CSS 或 React Native → 描述你的想法 → 跟 AI assistant 一起建。畫布現在也是起點，不只是編輯界面。

**Feedback 釘在畫布上：** Review 留言直接釘在你正在運行的 app 設計上。透過 chat、annotation 或 Design mode 做改動。做完就 resolve 掉那個 pin。

---

**[Tweet 4]**
為什麼 Mobile 加入這個模式很重要。

「畫布 = production codebase」這個模式至少從七月開始就一直在累積。

Dessn（11 月 22 日）——雲端，任何框架，MCP-native。
Onlook（11 月 19 日）——本機優先，Mac，React。
Ilse（10 月 30 日）——React dev app，視覺指點工具列。
Wonder（10 月 27 日）——BYOA 畫布，Web。
Hexby v0.3——Web app。

Hexby v0.4 把這個模式延伸到 Mobile。React Native 填補了這個類別最後一個主要平台缺口。

---

**[Tweet 5]**
「Feedback 釘在畫布上」這個功能值得從 Mobile 的故事裡單獨拿出來說。

以前：設計 feedback 住在 Figma 留言或 Jira 裡。Feedback 的載體跟你在編輯的東西是脫節的，你要不停在不同情境之間切換。

Hexby v0.4：留言直接釘在運行中的 app 螢幕上。從同一個界面做改動。在同一個地方 resolve。

這是 Inflight（10 月 21 日：prototype feedback → MCP → coding agent）的模式，但在 native production 畫布層面直接發生，沒有 MCP 翻譯這一步。

---

**[Tweet 6]**
v0.3 的 Design mode 在這個脈絡下值得特別提一下。

你可以直接在畫布上調整 spacing、顏色、字體排印、佈局，不需要 prompt AI。支援的編輯會立即存回真實程式碼。

Hexby 在文件裡劃的那條線：
→ 調整顏色、padding、圓角？→ Design mode。
→ 新增一個區塊、互動行為、資料？→ AI Agent。

這是在互動層做漸進式揭露（progressive disclosure）。精準操作靠直接操作；複雜的事靠 AI。跟 Adobe Claude plugin（9 月 26 日）的兩種模式原則一樣。

---

**[Tweet 7]**
誠實的前提：

→ Hexby 只支援 Mac。Linux 用戶被排在外；承諾採用前先查 roadmap。
→ Design mode 支援的編輯範圍明確（spacing、顏色、字體排印、填充、佈局）。需要 git/檔案系統的改動還是要靠 AI。
→「從零開始」只是幫你 bootstrap 專案——你的設計系統還是要在 codebase 裡，畫布才能找到它。如果沒有，要靠手動給 agent 指引。
→ BYOA 模式：Hexby 是畫布，Claude、Copilot 或其他 agent 才是 AI。畫布的品質天花板 = agent 品質 + codebase 結構品質。

---

**[Tweet 8]**
重新框架：

Production 程式碼畫布現在是 Mobile-native 了。對 Mobile UX 工作來說，這把原本的流程：

Figma frame → handoff → dev 實作 → 在裝置上測試 → 在 Figma/Jira feedback → dev 修正 → 重複

壓縮成：

畫布上的 running app → 直接編輯或靠 agent → 在真實螢幕上釘 feedback → 就地 resolve → git diff。

畫布不是你設計的地方。它是你工作的地方。

[Hexby v0.4 · hexby.ai/releases · 2026 年 11 月 27 日]

---
