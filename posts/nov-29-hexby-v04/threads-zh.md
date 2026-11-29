# 主題一：Hexby v0.4 — 行動裝置進入 Production 程式碼畫布
# 平台：Threads
# 語言：繁體中文
# 日期：2026 年 11 月 29 日

---

## THREADS POST

**長篇個人觀察：**

Mobile UX 工作一直比 Web 有更重的 handoff 代價。Web 的 mockup 在 Figma，Web 的 build 在瀏覽器，你至少可以在同一個螢幕上看到兩者。Mobile 的 mockup 在 Figma，build 在模擬器或實體裝置，整個 feedback 迴圈——設計 → 實作 → 測試 → 修改——每一步都是完整的情境切換。

Hexby v0.4（11 月 27 日）推出了 React Native 和 Expo 支援。它是一群現在正在往同一個終點收斂的工具之一：畫布就是正在運行的 production codebase，不是它的 mockup。Dessn 是雲端版本，Onlook 是本機優先且免費的，Hexby 則介於中間——是一個團隊產品，桌面應用程式，僅支援 Mac，有視覺編輯層、branch review，現在加上 mobile。

Hexby v0.4 重要的不只是平台延伸。是 feedback 的模式。Review 留言直接釘在運行中的 app 螢幕上。你從同一個界面做改動——chat、annotation、Design mode。在同一個地方 resolve。沒有繞回 Figma 的彎路，沒有開 Jira ticket。Feedback 的載體就住在編輯發生的地方。

這在結構上跟 Inflight（10 月 21 日）的洞察一樣——把 prototype feedback 透過 MCP 傳給 coding agent。但 Hexby 跳過了 MCP 那一層——feedback 和編輯在同一個畫布上。

整個這類工具我還在校準的一件事：BYOA 模式。你帶自己的 agent 來，Hexby 是畫布，不是智能。你輸出的品質取決於你用哪個 agent、你給了它什麼系統指引、你的 codebase 是否有足夠的結構讓它導航。畫布讓缺口更快浮現，但它不能修復一個定義不清的設計系統。它放大你原來就有的品質。

這是 v0.4，還很早期。「從零開始」對於想在真實 stack 裡做 prototype 而不是在 vibe-coded sandbox 的團隊是真的很令人興奮的新功能。但 production codebase 畫布模式對已有結構的現有 app 能發揮最大價值。

---

**簡短直接的感想：**

Production 程式碼畫布現在是 Mobile-native 了。Hexby v0.4 推出 React Native + Expo。Feedback 直接釘在真實運行的螢幕上，不用繞回 Figma，不用開 Jira。

對 Mobile UX 工作來說，feedback 迴圈剛少掉了一次完整的情境切換。

---
