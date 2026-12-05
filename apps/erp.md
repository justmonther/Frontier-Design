# ERP — product map

Repo: `justmonther/ERP` · Live: erp.tafkeer.ly (own VPS) · Files domain: erpfiles.tafkeer.ly
Last reviewed commit: **none yet**. Built 2026-12-05 from the owner's recorded decisions only; the repository was not granted to the scheduled run. On the next turn with repo access: clone, read README/docs/routes/tokens, verify every line below, record the SHA.

## What it is
A calm, simple, private alternative to Odoo, built app by app for the Tafkeer team first (trial running since Dec 2026). Privacy is the reason it exists: self-hosted, no outside storage for live files.

## Stack and identity
- Django, PostgreSQL, Inertia + React, Tailwind (same approach as Grocery). One project, each app a unit with clear borders.
- Arabic-only UI to start. Thmanyah typeface (font choice planned in settings).
- Colours: primary #6b495a, background #f3f2f4, card border #dfe0e4; shades derived as in Grocery. Dark mode: icon-button tiles a step lighter.
- Logo: solid leaf mark (owner's drawing), one colour, always whole; loader made from it, shown on first load only; skeletons inside pages.
- PWA with phone notifications; icon is primary colour with the mark in a light colour.

## Model
- Workspace = project (no projects inside a workspace). Roles: owner, admin, editor, viewer. No outside guests. Viewer only reads discussions.
- Sign-in: moving to email OTP with no password. Invitation link proves the address.
- One name per person across workspaces. Trash keeps items until an owner/admin empties it.

## Shell
- Collapsed icon rail (Microsoft-style app rail on the right): home, notifications, apps (coming apps — mail, meetings, calendar, automation — shown disabled), settings above the avatar. No account-level search.
- Each page title in the navbar (back arrow on inner pages), filter chips next, actions at the far end; search is an icon that turns the bar into a field.
- Phone: bottom bar with 5 larger icons, light labels, ending with the avatar.
- Home: projects in one place with a filter, not sections. Settings grouped, help behind «؟».
- Toasts stay top centre. A darker scrim behind every side panel or popup.

## Apps
- **اللوحة (Board):** Trello-like lists of topic cards, full page width, pans in every direction, long-press drag with fluid motion, side arrows + fade on overflow. Adding via dashed cards (empty board: one clear "create a list" action).
- **Topic:** opens as a side panel or popup (no full page). The discussion («النقاش») is the core; details, tasks, branches (one level) and files surface from «…» — no tabs. Read receipts ("seen by"), start at first unread, reactions from the icon library (not emoji), reply, delete, grouped consecutive messages and images.
- **التواصل (Messaging):** direct and group conversations, like Google Chat / work mail. Groups always named. Messages from strangers arrive as ordinary messages, not requests.
- **الملفات (Files):** a full Drive app on the user's account (in the rail); topic files live inside it; workspace files from the configuration menu; Office previews only for now. A deep "beyond Google Drive" mission is planned.
- **Import:** drop-zone import (Trello first, JSON/CSV), importer becomes owner, source users added with roles and optional invites, nothing lost.

## Decided rules (a suggestion must not break these)
- No "AI slop": no thick primary focus borders, no coloured one-side borders on open cards, no «» quotes around names, no emoji buttons or reactions.
- Thin light-grey borders; filter chips match icon-button height; labels centred in chips; no two stacked headings; empty states modern, consistent, one short line.
- List rows: title alone where possible, one line of description, row end is an icon or a number, never a word.
- Avatars: a letter exactly centred; own messages keep full name and avatar (never «أنت»); online dot in primary, not green.
- Arabic copy written natively and gender-neutral without asking gender; Latin values placed smartly (email as row title sits with the Arabic layout; email in a form field reads LTR).
- Every action instant with no reload; motion at Linear's level.
- Privacy first: self-reliant hosting; no outside services for user content.

## Status
- Dec 2026: development paused for the team trial; notes will become one combined mission. Then: far-reaching motion polish, Files beyond Drive, more apps.
