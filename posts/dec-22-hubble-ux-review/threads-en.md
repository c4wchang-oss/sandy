# Topic 1: Hubble AI UX Review — AI Heuristic Evaluation Agent
# Platform: Threads
# Language: English
# Date: Dec 22, 2026

---

## THREADS POST

**Long-form personal reflection:**

Heuristic evaluation has always been one of those things I know I should do more consistently and rarely do. Not because it isn't useful — anyone who's run a proper expert review knows how many obvious patterns it surfaces. But because carving out focused time between everything else that's already on fire is genuinely hard.

Hubble shipped AI UX Review on December 20th. You paste a URL. An agent navigates your site in a real browser — not static screenshots. It returns up to 10 findings: the page, a severity rating, an explanation of the usability problem, a screenshot, and a suggested fix. It supports a review guide for directing attention, login credentials for authenticated flows, and both UI/UX and QA evaluation modes.

The interesting frame isn't "AI does heuristic evaluation now." It's the economic threshold shift. GPT-6.1 Terra in October made computer use routinely defensible at API prices. Hubble is building a research product on exactly that inflection. This was always theoretically possible. Now it's cheap enough to ship on a free plan.

The honest read on what this is and isn't: AI heuristic review catches systematic pattern failures. Navigation ambiguity, missing feedback, inconsistent affordances, accessibility issues that look wrong in isolation. What it cannot do is replicate the motivational context of a real person. The anxiety someone feels on a data consent screen. The distracted rushed navigation at 11pm on mobile. The specific way a person with low vision reads an error message in context.

Hubble is careful about this in their announcement. The frame they use: AI catches the problems worth forming hypotheses about. Human testing tells you which hypotheses are real, and why. That's the correct use case split.

The brief quality ceiling applies here too. Review guide quality = output quality. A vague guide ("evaluate the whole site") gets generic findings. A specific guide ("evaluate the checkout flow for a first-time buyer who arrives from a paid ad") gets findings you can actually act on.

The reframe: AI UX Review doesn't replace the research you were doing. It does the heuristic evaluation you were skipping.

---

**Short punchy take:**

AI turned heuristic evaluation into something you can run before every sprint.
The research you weren't doing is now within reach.
The research that asks "why" still needs you.

---
