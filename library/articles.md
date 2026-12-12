# Article notes

Entries follow the "Article" format in `PROTOCOL.md`.

### A001 — Can AI Generate Good Designs from Raw User Data? (NN/g, 2026-11-20) — read 2026-12-05
- Same prompt and design system; only research context varied: ~100 raw comments vs researcher-checked synthesized findings.
- Synthesized context met 77.9% of criteria vs 69.5% raw (+8.4 pts, p < 0.001); gap larger on the less familiar task (+11.4).
- Raw comments describe problems but rarely solutions; AI cannot weigh feedback against business and technical constraints alone.
- Research artifacts now have two audiences: teammates and the AI tools used in design.
- Practise "UX-context design": curate and maintain the knowledge fed to generation.
https://www.nngroup.com/articles/raw-data-vs-synthesized-data/


### A002 — Research-In-The-Loop: How UXR Adapts to Development at AI Speed (NN/g, Tony Alicea, 2026-11-13) — read 2026-12-06
- Researchers define what each release must capture; coding agents build the instrumentation with the feature; results feed the next requirements.
- Add a research section to every feature spec: expected outcomes, signs of success, signs of harm, what to track, when to talk to people (example groups metrics by department, not person).
- Balance evaluation (did the predicted happen?), investigation (why?) and discovery (what did we not anticipate?); instrumentation speeds the first two, never replaces the third.
- Keep qualitative research on a cadence (e.g. weekly) and on triggers, especially before hard-to-reverse decisions like pricing or sensitive-data handling.
- Metrics are not a full evaluation: define comparison groups, sample sizes, observation periods, and check the metric measures the intended outcome.
https://www.nngroup.com/articles/research-in-the-loop/

### A003 — Design Systems 101 (NN/g, Therese Fessenden, 2026-12-04) — read 2026-12-07
- A design system is "a living collection of assets and standards intended to manage design at scale", more than a component library: styles, tokens, guidelines and mandatory standards (accessibility crosses every layer).
- Tokens are named values that store visual decisions; limiting choices reduces inconsistency.
- AI speeds output, so inconsistency spreads faster; without a system AI output is generic, and AI can use a system only if its knowledge is written down (purpose-based names, distinct component descriptions, documented guidelines).
- A system is as effective as the team that runs it: governance, support, and adoption measured by usage, adherence and trust.
- Most teams adapt an existing system; heavy modification erodes the savings; not worth it for short-lived prototypes.
https://www.nngroup.com/articles/design-systems-101/

### A004 — Should You Actually Add AI To That? A Four-Question Audit For Product Teams (Smashing Magazine, Victor Yocco, 2026-11-12) — read 2026-12-08
- An AI feature must clear a break-even line: return more than users pay to adjust, via effort removed, errors caught or consistency; time saved can be spent re-checking output.
- Q1 total effort including checking (pre-fill can relocate effort to verification); Q2 does it beat the user's current method, workarounds included.
- Q3 can the user catch the errors — low-visibility, high-consequence features ship with provenance and verification prompts or not at all; meeting summaries need linked timestamps behind action items.
- Q4 after a year, can the user still tell when the AI is wrong — Dratsch et al. 2023: with wrong AI suggestions, experienced radiologists fell 82.3%→45.5%, least experienced 79.7%→19.8%.
- Run it in 60 minutes with someone who does the work; write conditions into the brief as scope proposals, not reasons to kill the feature.
https://www.smashingmagazine.com/2026/11/should-you-add-ai-audit-product-teams/

### A005 — AI Sped Up The Build: How Can Accessibility Testing Keep Up? (Smashing Magazine, Andrew Chung of Level Access, 2026-11-17) — read 2026-12-09
- Level Access 2026 report (2,500+ pros): AI sped up planning 58%, design 61%, development 51%, but QA/testing only 30%.
- WebAIM Million: automatically detected errors rose 10.1% in a year (51 → 56.1 per page); AI-assisted coding a possible factor.
- Improvers differ by training, communication and culture, not AI use (correlational); mature programs ~6× likelier to say AI helps prioritise.
- Three human checkpoints: find early (handoffs, PR gates, a named owner per check), fix while context is fresh (re-test AI drafts), prove it (regression tests, PR notes with the assistive tech used).
- Automated passes miss keyboard-trapped submenus; "everyone owns it" becomes "nobody did it". (Author's company sells accessibility tooling.)
https://www.smashingmagazine.com/2026/11/ai-sped-up-build-how-can-accessibility-testing-keep-up/

### A006 — How To Make Your Design System Documentation AI-Ready (Smashing Magazine, 2026-12-08) — read 2026-12-10
- The failure is in the writing, not the plumbing: in zeroheight's survey (123 practitioners) 48% run an MCP server but 17% rate their docs "very AI-ready"; agents read only what is on the page, literally.
- Put the API on the page as data: props, types, defaults and token values generated from code as text (Custom Elements Manifest, Design Tokens format); 3 of 4 pilot systems failed a props question though the info existed in non-text form.
- State rule strength (must / must-not / should / should-not); write down invalid combinations; name the keys instead of "keyboard accessible".
- Self-audit: page with JavaScript off, copy props as text, ask an agent the same question five times (long answers shared only 28–61% of words).
- Author is Lead Design Advocate at zeroheight, which built the DS ARC audit tool used; one run per system, 40-page sample.
https://www.smashingmagazine.com/2026/12/how-make-design-system-documentation-ai-ready/

### A007 — Food Delivery & Takeout Quantitative UX: 3 High-Level Takeaways from 40+ Charts (Baymard, 2026-11-25) — read 2026-12-12
- Survey of 1,113 US shoppers: 55% placed their last order within 15 minutes of deciding, 15% in under 5 — easy order edits, fewer customization pages, simpler time picker, buy-again.
- 1 in 2 selected add-ons, 1 in 3 customized (remove/add/substitute), 22% call some add-ons impulsive.
- Customization inline (no subpages), familiar checkboxes and radio buttons, editable from the cart, prices always shown.
- 54% say unexpected fees would likely stop the order; service 48%, customization 38%, delivery 37%, small-order 32%, taxes 17% — show fees before checkout and explain what service fees fund.
- Author: Richard Lam (Baymard). Directly relevant to Grocery.
https://baymard.com/research-articles/food-delivery-and-takeout-quantitative-ux-insights-2026
