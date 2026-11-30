---
name: content-calendar
description: Build a 1–4 week social content calendar from content pillars, posting cadence and goals, as a Markdown table plus CSV. Use when the user asks for a content plan, posting schedule, calendar, "what should I post this week", or weekly plan.
---

# Content Calendar

Turns "I should post more" into a dated plan with a reason for every slot.

## When to use
- The user wants a weekly or monthly posting plan for one or more platforms.
- The user has pillars/topics but no schedule, or a schedule but no ideas.

## Inputs
1. **Platforms + cadence** — e.g. "X 2/day, Instagram 3/week". If unknown, suggest a cadence the user can sustain and ask to confirm.
2. **Pillars** — 3–5 recurring themes. If missing, derive them from the user's product/offer and ask to confirm.
3. **Goal per platform** — reach, followers, clicks, sales.
4. **Start date + timezone + weeks** (default: next Monday, 2 weeks).
5. **Fixed dates** — launches, holidays, events.
6. **Assets** — what already exists (articles, videos, screenshots) to reuse.

## Steps
1. Confirm cadence fits capacity: total posts/week ≤ what the user said they can make. Flag if not.
2. Assign pillars in rotation so no pillar runs twice in a row on the same platform, and each pillar appears at least once a week.
3. Mix formats per platform (e.g. X: single post, thread, image post; IG: carousel, Reel, story).
4. Anchor fixed dates first; place promo posts at most 1 in 4 slots (the rest give value).
5. For each slot write: date, time (user's timezone), platform, pillar, format, working title/hook idea, CTA, asset needed, status = `idea`.
6. Output the Markdown table, then the same rows as CSV (header below) in a code block so it can be pasted into Sheets, Notion, or a Buffer import.
7. End with 3 lines: total posts, promo ratio, assets to create first.

## Output format
CSV header (fixed):
```
date,time,timezone,platform,pillar,format,title,cta,asset,status
```

## Example output (illustrative, 3 of 14 rows)
| Date | Time | Platform | Pillar | Format | Title / hook idea | CTA | Asset | Status |
|---|---|---|---|---|---|---|---|---|
| 2026-12-07 | 08:30 | X | Money basics | Image post | "Divide every yearly bill by 12" | Reply "funds" | sinking-funds screenshot | idea |
| 2026-12-07 | 22:30 | X | Build in public | Single post | What I shipped this week | Follow | none | idea |
| 2026-12-08 | 12:00 | Instagram | Templates | Carousel | 5 tabs every budget needs | Save | 6 slides | idea |

```
date,time,timezone,platform,pillar,format,title,cta,asset,status
2026-12-07,08:30,Asia/Seoul,X,Money basics,Image post,"Divide every yearly bill by 12","Reply ""funds""",sinking-funds screenshot,idea
```
Totals: 14 posts · promo 3/14 · create first: sinking-funds screenshot, 6-slide carousel.

## Rules
- Never schedule more than the user can produce; a smaller plan that ships beats a big one that doesn't.
- Use the user's timezone for every time and write the zone in the CSV.
- No invented "best time to post" statistics; if the user has analytics, use `performance-review` to pick times, otherwise say times are a starting guess.
