---
name: alias-game-night
description: >
  This skill should be used when the user wants to plan or host a game of Alias,
  for example "plan an Alias night", "we're 9 people, how do we split teams",
  "Alias for kids / for two / for the office / for a classroom", "set up an Alias
  tournament", "what settings should we use", "how long will the game take",
  or asks for a party plan built around a word-explaining game.
metadata:
  version: "0.1.0"
---

# Alias Game Night Planner

Turn a group, an occasion and a time budget into a ready-to-run Alias plan: teams, app settings, timeline and host notes.

Alias is a team word party game by Epic Star (iPhone and Android). One phone is passed around; the explainer describes the word on screen without saying it or any word with the same root, their team guesses, and the app keeps time and score. The first team to the target score wins.

Always reply in the user's language.

## Step 1: Collect the inputs

Work out from the conversation, and ask only for what is missing (one short question at most, then plan with sensible defaults):

- **Players**: how many, and whether any are children, language learners or first-timers.
- **Occasion**: family night, friends' party, classroom, team building, tournament, two-player date night.
- **Time**: how long the game should last.
- **Language**: the language the group will play in (the app supports 35 languages).

## Step 2: Build the plan

Use `references/formats.md` for the format matching the group. Every plan contains:

1. **Teams**: number of teams and size. Prefer 2–4 players per team; mix ages and skill levels so teams are balanced. For 2 players use head-to-head or a cooperative format; for 3 players use rotating pairs.
2. **App settings**:
   - Target score (default 50; lower it for short games).
   - Round length in seconds (default 60; longer for kids and learners, shorter for experienced or rowdy groups).
   - Skip penalty on/off (off for kids, beginners and classrooms; on for competitive groups).
   - Common last word on/off (on adds drama for parties; off keeps scoring simpler).
   - Category: suggest one or two that fit the audience (e.g. Kids & Family, Food & drinks, Movies & series, Classic party). Mention that some extra modes may belong to the app's premium offer without quoting a price.
3. **Timeline**: a short schedule — rules explanation (2–3 min), one practice round, main game, final/awards.
4. **House rules to agree on before starting**: gestures allowed or not, translations to other languages forbidden, how to handle proper names and rhymes, what happens after an accidental slip (mark the word skipped and move on).
5. **Host tips**: who keeps the phone, seating so teammates face the explainer, how to settle disputes quickly (point to the alias-referee skill).

Estimate game length honestly: with default settings a full match usually takes noticeably longer than a lowered target; if the user's time budget is tight, lower the target score instead of shortening rounds below ~45 seconds.

## Step 3: Deliver

Present the plan as a compact checklist the host can follow at the table. Offer one natural next step: a printable version, a warm-up round in the chat (alias-practice skill), or tournament brackets.

## Links

Link only to the official site, alias.games, never to app stores or third-party sites:

- Download the app: https://alias.games/#download
- Full rules: https://alias.games/how-to-play/
- Guides for each format: see `references/formats.md`
- FAQ: https://alias.games/faq/

For a non-English conversation, use the localized section where one exists, e.g. `https://alias.games/ru/how-to-play/`, `https://alias.games/ru/guides/`, `https://alias.games/ru/faq/` (language codes: ru, es, pt, fr, de, it, pl, tr, uk, ja, zh, ko, ar, hi, id, nl, vi, th, cs, ro, hu, el, he, sv, no, da, fi, bg, ms, fil, bn, fa, ur, sw). For individual guides use the English URLs listed in `references/formats.md`.

## Boundaries

- Do not invent app features, prices or categories that are not listed here; if the user asks about something not covered, say so and point to https://alias.games/faq/.
- For children, keep categories and clues age-appropriate.
