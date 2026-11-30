---
name: x-thread-builder
description: Turn one idea, article, transcript, or result into a 5–9 post X/Twitter thread with a strong hook and the link placed outside post 1. Use when the user asks for a thread, "tweetstorm", or to turn content into X posts.
---

# X Thread Builder

Builds threads people finish: one idea, one post per step, link kept out of the first post.

## When to use
- The user gives a source (notes, blog post, video transcript, case study) and wants an X thread.
- The user has a single post that needs expanding.
- Not for a single standalone post (use `x-hook-writer`).

## Inputs
1. **Source** — text, notes, or a summary (required).
2. **Goal** — followers, clicks to a link, replies, or saves. Default: saves.
3. **Link** (optional) — where the CTA points.
4. **Length** — default 7 posts; allowed 5–9.

## Steps
1. Write a one-sentence **thesis**: what the reader will be able to do or know after the thread. If the source supports more than one thesis, pick the strongest and list the others as future threads.
2. Outline: hook → context (why it matters) → 3–6 steps/points → recap → CTA. One idea per post.
3. Post 1: run the `x-hook-writer` rubric (or apply it inline) and use the top hook. Post 1 must make sense alone, with no link and no "🧵 1/".
4. Body posts: each ≤ 280 characters, starts with the point, uses a concrete example from the source. Use numbering like "1." inside the text only if the steps are sequential.
5. Link placement: put the link in **post 2** when the goal is clicks (first reply position), otherwise in the **last post**. Never in post 1.
6. Last post: a recap line + one CTA (follow, reply with X, or the link). Only one ask.
7. Check every post: ≤ 280 chars, no claim missing from the source, no repeated opener words across posts.

## Output format
```
THESIS: <one sentence>
GOAL: <goal> · LINK POSITION: post <n>

1/ <hook>
2/ <text>
...
n/ <recap + CTA>

CHECKS: lengths ok | claims sourced | link not in post 1 | one CTA
```

## Example output (illustrative)
Source: notes on "52-week savings challenge, start small, reverse order option, free sheet".
```
THESIS: You can do the 52-week challenge without the brutal December by reversing the order.
GOAL: clicks · LINK POSITION: post 2

1/ The 52-week savings challenge fails in week 40, not week 1. Here's the order that fixes it.
2/ Free tracker I use (no email needed): <LINK>
3/ The classic version: save $1 in week 1, $2 in week 2 ... $52 in week 52. Total $1,378.
4/ The problem: the biggest weeks land in November and December, when money is tightest.
5/ Reverse it. Start at $52 while motivation is high, finish at $1 in the holidays.
6/ Same total. Same 52 weeks. The hard part moves to the month you actually care.
7/ Recap: same $1,378, just reversed. Want the sinking-funds version next? Reply "funds".

CHECKS: lengths ok | claims sourced (1+2+...+52 = 1,378) | link not in post 1 | one CTA
```

## Rules
- Do not add facts, statistics, or quotes that are not in the source. Arithmetic is fine; show it.
- No hashtags. Emoji only if the user's voice profile uses them.
- If the source is too thin for 5 posts, say so and offer a single post instead.
