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
