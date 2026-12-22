# Topic 1: Hubble AI UX Review — AI Heuristic Evaluation Agent
# Platform: 小紅書 (Xiaohongshu)
# Language: English
# Date: Dec 22, 2026
# Format: Tutorial / Opinion

---

## XIAOHONGSHU POST

**Title:** AI just did the UX audit I never had time for

---

Hubble shipped AI UX Review on Dec 20. It's what I've been waiting for — not because AI can replace user research, but because getting consistent heuristic evaluations done has always been the time bottleneck.

Here's how it works:

① Paste any URL
Agent navigates your real site in a real browser (not screenshots). Logs exactly where it went.

② Add a review guide (optional but critical)
"Evaluate the checkout flow for a first-time buyer from a paid ad."
Specific guide = specific, actionable findings.
Vague guide = vague output. Same brief quality rule as everything else AI.

③ Receive up to 10 severity-rated findings
Each comes with: page location · severity rating · explanation · screenshot · suggested fix

④ Export as PDF for stakeholders
Findings you can share with PM, engineering, leadership — no sticky-note translation needed.

⑤ Customize for authenticated flows
Provide login credentials → agent gets past the login screen to review your onboarded experience.

**What AI can and can't do in research:**

AI catches systematic pattern failures:
→ Navigation ambiguity
→ Missing feedback / affordance issues
→ Accessibility patterns that look broken in isolation

AI cannot replicate:
→ The emotional state of a real user (anxious, distracted, rushed)
→ Motivation — why someone chose this path vs another
→ Lived accessibility experience (not just "is this WCAG compliant?")

**The correct use case split:**

AI heuristic eval = cheap floor detection.
Run it before every sprint.

Human usability testing = motivational + emotional context.
Save it for the hard questions.

These are complementary, not alternatives.

**Honest caveats:**
→ Max 10 findings — not exhaustive
→ Review guide quality is literally your output ceiling
→ Agent flags patterns that look wrong. Some may not be problems in real context.
→ Beta — expect rough edges
→ All Hubble plans including free

**The reframe:**
Before: Heuristic evaluation happened once per quarter, if that.
After: 5-minute setup. Before every sprint.

The research you weren't doing is now within reach.

#UXDesign #UXResearch #AI #HeuristicEvaluation #UserResearch #DesignTools #Hubble #AIAgent #ProductDesign #DesignOps

---
