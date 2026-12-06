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
