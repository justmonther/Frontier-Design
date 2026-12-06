# Tafkeer Edu — product map

Repo: `justmonther/TafkeerFlutter` (Flutter: Android, iOS, web at /app/) · Backend: `justmonther/TafkeerDjango` · Live: edu.tafkeer.ly (own VPS)
Last reviewed commit: **none yet**. Built 2026-12-06 from the owner's recorded decisions only; the repository was not granted to the scheduled run. On the next turn with repo access: clone, read README/docs/routes/tokens, verify every line below, record the SHA.

## What it is
A learning platform for the Libyan school curriculum: final text lessons, quizzes and final exams per grade (node) and subject. Slogan «علّم نفسك بنفسك» — never reworded. Published on Google Play (phones and tablets); iPad version wanted (Dec 2026).

## Content model
- A subject can be linked to several nodes; a lesson component (lessonPart, lessonQuiz, video…) can be linked to several lessons with one default; a final exam linkable to several subjects.
- Lesson thumbnails 800×600 landscape, Vox-style collage, coloured backgrounds, IBM Plex Sans Arabic.
- Web build loader: a dot "seed" loader (rotating phrases under it removed).

## Social
- Classes (الفصول): mostly student study groups; hidden for now behind a settings switch.
- Class chats: no direct 1:1 messages (for now); voice notes off from the dashboard; AI moderation with the admin's default model; a new member never sees messages from before joining — a white card says earlier messages existed.

## Business (decided or tentative)
- Fully free for now (is_all_free) as an open-ended trial. When paid: roughly the first lesson of each unit free; welcome period and free final exams are admin settings.
- Subscriptions per grade and per subject; paid features may be add-ons; tentative plans 1 / 3 / 6 months. A paid AI study chat (separate screen, after studying Brilliant) planned, no day-based free trial.
- Payments: Tafkeer prepaid cards today; bank card and Libyana balance next. Store in-app-payment policy set aside unless a rejection happens.

## Sheets (Django, /sheets/)
- Printable exams/quizzes from the question bank — considered near-excellent. Lesson studio (A4-only, Notion-style insertion, Napkin-level visuals) paused for deeper rethinking.

## Decided rules (a suggestion must not break these)
- Latin numerals only, even in Arabic (forms like 11.5K fine).
- In-app guidance copy: short, smart points; never long or wordy.
- No AI slop: authentic, human-crafted ideas and effects.
- Not wanted now in Sheets: teacher-written questions, QR codes, automatic paper grading, sheet sharing, AI.
