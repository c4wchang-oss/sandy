# Topic 1: Framer Agent Design Controls
# Platform: Threads
# Language: English
# Date: Dec 1, 2026

---

## THREADS POST

**Long-form personal reflection:**

Three AI design tools in three months independently arrived at the same UX answer. I think that's worth documenting.

September 26: Adobe's Claude plugin ships "interactive editing" — describe what you want via chat, then step in and edit directly in place without switching modes.

November 29: Hexby ships Design mode alongside AI Agent on the same canvas — two interaction modes that coexist, each doing what it's suited for.

November 30: Framer Agent Design Controls — when you ask the Agent for a visual change, Properties Panel controls appear inside the chat window itself. Same conversation. No tab switching.

This pattern is solving one specific, underappreciated tension in AI design tools.

Natural language is great for directing intent. "Make the hero feel more spacious." "The card feels too heavy." "This section needs more breathing room." The agent understands this, executes, produces something.

Natural language is bad for exact values. "14px. Not 16px. 14px." You can say it in text. The agent might get it right, might drift to 14.4px, might regenerate the whole layout to fix the spacing and change something else along the way.

The original solution was two separate interaction modes in two separate places. Chat for intent, Style panel for precision. The context switch between them was invisible but constant. It's why AI design chat sessions have that stop-start rhythm.

The new answer being discovered independently across three tools: contextual visual controls in the conversation layer itself. Describe the change, agent executes, precision controls appear in-place for fine-tuning, adjust without leaving the conversation.

This is progressive disclosure applied to the interaction paradigm itself. Not to features inside a UI. To the question of when precision editing is needed versus when conversation is the right mode.

My honest read: each implementation is still limited. The control surface isn't the full Properties panel. Custom controls require knowing what to ask for. Edge cases still require mode-switching.

But three independent tools arriving at the same answer in three months is not coincidence. That's the same team, working in parallel, finding the same correct resolution to the same real problem.

Watch this pattern. If it holds, the properties panel won't be a panel.

---

**Short punchy take:**

AI design tools are converging on the same answer: contextual visual controls inside the conversation flow. Not modes. Not tabs. One surface, two interaction styles, each used for what it does best.

---
