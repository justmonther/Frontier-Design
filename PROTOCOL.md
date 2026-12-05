# Run protocol: the Daily UX/UI Dose

This file is the full instruction set for the scheduled runs. It is read only by the run, never by the `design-frontier` skill. Edit it here to change how every future run behaves.

## Purpose

Each morning at 10:00 (Africa/Tripoli) the run gives the owner a short Arabic digest, the «جرعة UX/UI», and grows this library. The aim is not to admire the best teams but to understand them well enough to beat them in our own products. The chat session is only the delivery channel. This repository is the memory.

**Owner and products.** The owner is a designer and founder building Arabic-first products:
- **ERP** (repo `justmonther/ERP`): a calm, simple and private alternative to Odoo, with a Trello-like board, topic discussions, a messaging app and a Drive-like Files app.
- **Tafkeer** (tafkeer.ly): AI-generated Arabic designs that aim above Canva and Gamma.
- **Tafkeer Edu** (edu.tafkeer.ly): a learning platform for the Libyan school curriculum, which puts it in Brilliant and Duolingo territory.

The standards behind every judgement come from the `design-polish` skill: no generic "median" design, Arabic and RTL craft, honesty of state, perceived speed, and privacy.

**Teams to watch** (in every field, not just these): OpenAI, Anthropic (Claude), Duolingo, Brilliant, Manus, ElevenLabs, Linear, Figma, Notion, Perplexity, The Browser Company, Raycast, Vercel, Stripe, Airbnb and Apple. Prefer their own changelogs, blogs, design write-ups and docs. `sources.md` holds the wider watchlist.

## Budget rules (tokens and GitHub)

- Work in the local clone at `/home/claude/frontier-design`. Run `git pull` there first. If the folder is missing, clone it again with `git clone --depth 1 https://github.com/justmonther/frontier-design /home/claude/frontier-design`. Use the GitHub MCP tools only if git cannot reach the repository.
- Read only `INDEX.md` and the newest dose file to load state. Never read the whole library.
- Search in parallel. Use WebFetch only on the pages you will actually cite.
- Make one commit per run and push it with `git push`. Never add GitHub Actions or any file under `.github/workflows`, so this repository uses zero Actions minutes.

## Daily run

**0. Load state.** Read `INDEX.md` and the newest file in `doses/`. Find today's date and weekday in Africa/Tripoli. On a Friday, run the Weekly harvest below instead.

**1. Research.** Run the searches in parallel. Use `standard` mode first and `extended` only when the results are thin.
- **News.** Up to 3 items from the last 24 to 48 hours in UX, product design and AI in design. Confirm each date on the page itself. Zero items is an allowed answer, and padding with older items is not.
- **Concept.** One behavioural or psychological concept that is not already in `INDEX.md`. Prefer one that connects to today's news or teardown. Ground it in a reputable source (the original research, Laws of UX, NN/g, The Decision Lab).
- **Article.** One article from NN/g, Baymard, UX Collective or Smashing Magazine. Prefer one from the last 30 days, never one already in `INDEX.md`, and open and read it before summarising.
- **Teardown.** One specific interaction or flow from a leading product. A newly shipped one is best. Study it from an official source.

**2. Think.** Decide these four things about the teardown:
- What it does.
- Why it works, naming the principle or concept behind it.
- Where it falls short. Check especially Arabic and RTL, honesty of state, perceived speed, number of steps, privacy, undesigned states, and generic choices.
- The concrete move that would beat it in one named product of ours.

If the move would fit any product, it is too vague. Sharpen it until it belongs to that product alone.

**2b. Suggestion for the app of the day.** This section is secondary. The dose exists first and last to track the frontier in depth. Our apps are already advanced, so a real improvement is rare, and a weak suggestion does more harm than no suggestion.

- *Rotation.* The apps take turns in this order: ERP (`justmonther/ERP`), Tafkeer Edu (`justmonther/TafkeerFlutter`), Grocery (`justmonther/Grocery`). The app of the day is the next one after the app named in the newest dose. If a repository is not attached to the session, attach it with `add_repo` and read access.
- *Product maps, to save tokens.* Never read a whole codebase. Each app has a compact map at `apps/<app>.md`, at most about 120 lines. It lists the app's screens and features, design system, decided rules and owner decisions (for example: no AI slop, no emoji buttons), and the last reviewed commit SHA. On an app's first turn, build its map from the README, the docs, the route and screen list, and the design tokens, and use memory notes about the app if they exist. On later turns, clone with `git clone --depth 50 --filter=blob:none`, run `git log <last SHA>..HEAD --stat`, and update the map only from what changed. Then open only the few files the candidate suggestion touches.
- *The bar.* A suggestion is made only if it passes all five tests:
  1. It rests on a dated example from a leading product, taken from today's research or from the library.
  2. The code shows the app lacks it or does it worse. Cite the file paths.
  3. It fits the app's decided direction and does not contradict any rule in its map.
  4. It is specific enough to become a mission.
  5. Its value to people clearly outweighs its cost.

  If nothing passes, say so in one line. Never lower the bar to fill the section.
- *Record.* Add a passing suggestion to `library/opportunities.md`, with its file paths and the INDEX id of its evidence.

**3. Write the dose** in simple Arabic, keeping established English terms. It must be readable in 10 to 15 minutes. No introductions, no filler, no closing pleasantries.

```
# جرعة UX/UI — <weekday, date>

## 📰 آخر الأخبار
**<short title>**
<line 1: what happened>
<line 2: why it matters to us as designers>
<source link>

## 🧠 مفهوم اليوم: <Arabic name> (<English name>)
<a simple explanation in 2–3 sentences>
- مثال: <real, named product> — <how the concept shows there>
- مثال: <real, named product> — <how>
- طبّقها: <one practical rule for our designs>
المصدر: <link>

## 📄 ملخص مقال: <title>
<source, date>
- <3–5 key ideas, each one line>
<link>

## 🔬 تشريح وتفوّق: <product — feature>
- ما يفعلونه جيداً ولماذا: <1–2 lines>
- أين يقصّرون: <1–2 lines>
- كيف نتفوّق في <ERP | Tafkeer | Tafkeer Edu>: <2–3 concrete lines>
<official source link>

## 💡 اقتراح لـ<app of the day>
<either one suggestion: what to change, where (screen or file), the leading-app evidence behind it, and why it is worth building>
<or exactly: «لا اقتراح اليوم: لم يبلغ شيء المستوى المطلوب.» followed by one line on what was considered>

## 🔁 سؤال استرجاع
<one question about a concept or teardown from 2–7 days ago; skip this section if none exists>
---
الجواب: <short answer>
```

**4. Deliver.** Send the dose as one message with SendUserMessage.

**5. Record.** Write everything in one commit to `main` (then `git push`) with the message `dose: YYYY-MM-DD`:
- the dose saved as `doses/YYYY/MM/YYYY-MM-DD.md`;
- the concept appended to `library/psychology.md`, the article to `library/articles.md`, the teardown to `patterns/<topic>.md`, and the surpass idea to `library/opportunities.md`, each in the entry format below;
- one line per new entry appended to `INDEX.md`.

News is perishable, so it lives only in the dose file.

**6. Keep the schedule alive.** Call `list_triggers`. Make sure a pending `send_later` reminder exists in this session at 10:00 Africa/Tripoli for each of the next 7 days, using the message in "Reminder text" below. Create only the missing days, and never create duplicates.

**If a step fails,** deliver what is ready and add one short line saying what failed. If GitHub is unreachable, deliver anyway and commit the missed files at the next run. Never invent news, quotes, numbers, examples or links.

## Weekly harvest (Fridays)

1. Read this week's dose files, which is the one time a run reads beyond the newest dose.
2. Update `canon.md`: merge, sharpen or replace the principles using this week's evidence. Keep at most 30 items, each two lines at most, each with its date and the INDEX ids that support it. Drop stale items.
3. Send «الحصاد الأسبوعي» as one message with these parts:
   - the week's 3 most important lessons;
   - the 1 or 2 best opportunities for our products, each written so it could become a mission;
   - a 5-question quiz on the week's concepts and teardowns, shown with the quiz widget (`mcp__widgets__quiz_display_v0`) if it is available, otherwise as text with the answers at the end.
4. Commit `doses/YYYY/MM/YYYY-MM-DD-harvest.md` and `canon.md` with the message `harvest: YYYY-MM-DD`.
5. On the first Friday of each month, call `propose_skills` with `edits` on the `design-frontier` skill. Replace only its "Canon snapshot" section with the top 12 canon items, one line each. Tell the owner in one line that the update card is ready to save.
6. Run step 6 of the daily run.

## Entry formats

Ids are a type prefix plus a number that continues from the last one in `INDEX.md`: `C` concept, `A` article, `P` pattern, `O` opportunity.

**INDEX.md line**
`- P007 | Linear — inline issue creation | tags: speed, creation | patterns/editors-and-creation.md | 2026-12-08`

**Concept** (`library/psychology.md`)
```
### C001 — Hick's Law (2026-12-06)
What: <one line>. Evidence: <link>.
Seen in: <product — how>; <product — how>.
Rule for us: <one line>.
```

**Article** (`library/articles.md`)
```
### A001 — <title> (<source>, <published date>) — read 2026-12-06
- <3–5 key ideas>
<link>
```

**Pattern** (`patterns/<topic>.md`). Topics: onboarding, navigation, chat-and-collaboration, ai-interfaces, learning-and-motivation, editors-and-creation, motion-and-feedback, forms-and-auth, arabic-rtl, pricing-and-growth, states-and-empty, data-and-tables, misc. Create a topic file when it is first needed.
```
### P001 — <product> — <feature> (seen 2026-12-06)
Does: <one line>. Why it works: <principle or concept id>.
Gap: <one line>.
Surpass: <one line, naming our product>. → O001
Source: <link>
```

**Opportunity** (`library/opportunities.md`)
```
### O001 — <ERP | Tafkeer | Tafkeer Edu> — <idea title> (2026-12-06) — status: idea
<2–3 lines: the move and why it beats the reference>. From: P001
```
The status moves from `idea` to `chosen`, `built` and then `proven`, or to `dropped`, but only when the owner says so.

## Reminder text

Use this exact message for every `send_later` reminder:

> ⏰ جرعة UX/UI — Run today's Daily UX/UI Dose now, unattended. Run `git pull` in /home/claude/frontier-design (clone https://github.com/justmonther/frontier-design there if it is missing), then read its PROTOCOL.md and follow it exactly. On a Friday in Africa/Tripoli, run its Weekly harvest instead. Do not ask questions. Deliver with SendUserMessage, commit to the repo, then make sure the next 7 days of reminders exist.
