# Topic 1: Claude Design — 現在原生內建於 Claude
# Platform: Threads
# Language: Traditional Chinese
# Date: Dec 23, 2026

---

## THREADS POST

**Long-form personal reflection (長文個人觀點):**

做了十幾年設計，我還記得第一批 AI 設計工具發佈時大家的表情——表面禮貌地說「很厲害」，心裡其實沒被說服。

這週不一樣了。

Anthropic 在 12 月 14 日關閉了 claude.ai/design，把設計功能整個移進 Claude 本體。這不是功能更新，這是類別上的轉變。設計不再是你另外打開的一個模式——它現在是一種 artifact 格式，就像 code block 是 first-class 輸出、就像文件是 first-class 輸出一樣。任何一個 Claude 對話，現在都可以產出一個設計輸出。

我一直在想的是 /design-sync 這個指令。在 Claude Code 裡跑一次，它就把你真正的 design system 帶進 Claude——顏色、字體、元件全部到位。設定一次，之後每個對話在你開口之前就已經對上你的品牌了。

對 senior designer 來說，這代表你最有價值的工作又往上游移了一步。不再是設計的 iteration，而是餵進每個對話的 system 文件。如果你的 token 不一致、元件命名模糊、品牌規範還放在一份沒人在更新的 PDF 裡——AI 只會放大這些問題，現在是在每個對話裡放大。

誠實的 caveat：「第一次生成是起點，不是完成品。」這是真的。Claude Design 很快、結構上很紮實。在 brief 層面的判斷還是需要人。工具變了，brief quality 的問題沒有。

但 pipeline 現在很乾淨了。在對話裡寫 brief → 在 canvas 看第一版 → 直接在上面修 → 交給 Claude Code 繼續。不用切換工具，不用 export 來 export 去。

獨立站從來都只是一塊 band-aid，蓋住了真正的洞見：設計是一種推理，而推理本來就應該在對話裡發生。

---

**Short punchy take (短句有力收尾):**

設計現在是 Claude 的預設 artifact 類型了。
不是 plugin，不是獨立站，是標準輸出。

你的 design system 文件剛剛變成你的團隊每個 AI 對話的品質天花板了。

---
