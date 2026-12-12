# Psychology and behaviour concepts

Entries follow the "Concept" format in `PROTOCOL.md`. A concept is never repeated.

### C001 — Automation Bias (2026-12-05)
What: we accept and favour answers from automated systems even against contradicting information (Mosier & Skitka 1999: 59% vs 97% accuracy). Evidence: https://thedecisionlab.com/biases/automation-bias.
Seen in: GitHub Copilot cloud agent — agent PRs stay draft, must be human-reviewed, and the requester cannot approve them; Linear — automation dry runs show effects before real changes.
Rule for us: every AI change is shown as a visible diff with its cause, never applied silently to data someone else owns.


### C002 — Gulf of Execution & Gulf of Evaluation (2026-12-06)
What: Norman's two gaps — execution: turning a goal into an action the system accepts; evaluation: understanding the system's state after acting (successful execution usually depends on correct evaluation). Evidence: https://www.nngroup.com/articles/two-ux-gulfs-evaluation-execution/.
Seen in: Google Labs Pillowfort — pause the live game and circle, sketch or pin comments on screen instead of describing the location in chat; Framer Agent — asking for a visual change brings the Properties-panel controls (spacing, colour, type, shadow, timing) into the chat.
Rule for us: every AI edit request offers pointing and an exact control alongside text, and shows the system's reading of the request before applying it.

### C003 — Generation Effect (2026-12-07)
What: people remember information better when they produce it themselves than when they read it ready-made (Slamecka & Graf 1978); a meta-analysis of 310 experiments found mean recall .581 generated vs .478 read, with larger effects after retention intervals over one day. Evidence: https://link.springer.com/content/pdf/10.3758/s13423-020-01762-3.pdf.
Seen in: Brilliant Koji — "asks instead of tells… never, ever just hands you the answer", and steps back during knowledge checks (2026-05-29); Khan Academy Khanmigo — students mostly stopped using it when it withheld answers, so Khan moved it into the exercise, made it appear after a wrong answer and plans to credit assisted redos (KQED/Hechinger, 2026-09-21).
Rule for us: in any learning moment, never fill in what the learner can generate; give the smallest start that lets them finish, at the right moment, and reward finishing.

### C004 — Cognitive Offloading (2026-12-08)
What: "the use of physical action to alter the information processing requirements of a task in order to reduce cognitive demand" (Risko & Gilbert 2016); driven by load and by low confidence in one's memory, often used even when it brings no gain (~40% writing-down at a two-item load already at ceiling); costs: saving shifts memory to where, not what; GPS impaired spatial memory; automation linked to complacency and skill decay. Evidence: https://discovery-pp.ucl.ac.uk/id/eprint/1508770/1/gilbert_TiCS_OFFLOADING_RPS.pdf (PubMed 27542527).
Seen in: Notion Notetaker — "everyone on your team has their own notetaker" turning meetings into summaries and action items (2026-12-01); internet search (Google) — the review reports searching online makes people overestimate what they know in their heads.
Rule for us: whatever we store for the user links back to its source in one tap, and what must stay in their head (the decision and who owns it) they confirm themselves, never written for them silently.

### C005 — Loss Aversion (2026-12-09)
What: losses weigh more than equal gains (Kahneman & Tversky, Prospect Theory, 1979; original estimate ~2.25×); a 2024 meta-analysis (Walasek, Mullett & Stewart) found a mean of 1.31 in risky choice — real but smaller than often claimed. Evidence: https://thedecisionlab.com/biases/loss-aversion.
Seen in: Google Nano Banana 3 — "change one piece at a time, instead of starting over", so regenerating no longer risks losing what the user liked (2026-12-08); Duolingo — the streak, where losing accumulated days hurts more than gaining one, and Streak Freeze sells protection from that loss.
Rule for us: never put a user's finished work at risk — every regeneration arrives as a variant beside the original, anything liked can be locked in one tap; never weaponise loss (fake countdowns).

### C006 — Default Effect (2026-12-10)
What: people mostly keep the pre-set option they get by doing nothing (effort, status quo bias, linked to loss aversion C005); BIT made payroll giving the default at Home Retail Group and participation rose from about 10% to 49%. Evidence: https://thedecisionlab.com/reference-guide/psychology/defaults.
Seen in: QuickBooks in Claude — "By default, nothing is saved until you approve it", and the user loosens when Claude asks; Apple App Tracking Transparency — no cross-company tracking unless the user taps Allow.
Rule for us: set each default by the cost of error — irreversible actions ask by default, reversible ones apply at once with visible undo; never default people into exposing data or paying.

### C007 — Direct Manipulation (2026-12-12)
What: acting on visible objects with "physical, incremental, and reversible" actions whose effects are "immediately visible on the screen" (Shneiderman; NN/g); recognition over recall, easy to spot and undo errors; slow for many actions on many objects. DirectGPT (CHI '24, n=12) added selection and drag-to-prompt to ChatGPT: 56s vs 1min 57s per trial, 1.90 vs 3.67 prompts, 5.83 vs 19.98 words per prompt. Evidence: https://www.nngroup.com/articles/direct-manipulation/ · https://arxiv.org/pdf/2310.03691.
Seen in: Adobe in Claude — "Describe the changes you want in your own words or step in to make the adjustments yourself" (2026-12-10); YouTube — reorder playlist videos by dragging (NN/g example).
Rule for us: every AI edit leaves the object visible and adjustable by hand afterwards — words to start, hands to finish; bulk changes stay with words and commands.
