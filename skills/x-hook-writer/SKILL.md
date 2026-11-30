---
name: x-hook-writer
description: Write, score and rank opening lines (hooks) for an X/Twitter post. Use when the user wants a post to stop the scroll, asks for "hooks", "first line", "opening", or gives a topic/draft and wants better X openers.
---

# X Hook Writer

The first line decides whether anyone reads the rest. This skill writes 10 candidate hooks, scores each against a fixed rubric, and returns the best 3 with the reason they won.

## When to use
- The user has a topic, a draft, a link, or a result and wants an X post opener.
- The user says a post "flopped" and wants a stronger first line.
- Not for replies (use `reply-targeting`) or full threads (use `x-thread-builder`; it calls this skill for post 1).

## Inputs
Ask only for what is missing:
1. **Topic or draft** (required).
2. **Audience** — who should stop scrolling (e.g. "solo founders", "new investors").
3. **Proof available** — real numbers, screenshots, personal experience. Never invent proof.
4. **Voice** — if a `brand-voice` profile exists, follow it.

## Steps
1. Extract the single most specific, surprising, or useful claim from the input. If there is no concrete claim, say so and ask for one.
2. Write 10 hooks, 2 from each pattern:
   - **Specific result** — a concrete outcome the author actually has ("I paid off $8,200 with one spreadsheet tab").
   - **Contrarian** — a common belief, then the turn ("Budgeting apps aren't why you're broke.").
   - **Curiosity gap** — names the payoff, withholds the method.
   - **List promise** — a number + a benefit ("5 settings that cut my screen time in half" only if true).
   - **Direct callout** — names the reader ("If you freelance and don't have a tax account, read this.").
3. Score every hook 0–2 on each check (max 12):
   | Check | 2 | 1 | 0 |
   |---|---|---|---|
   | Length | ≤ 110 chars | 111–180 | > 180 |
   | Specific | number, name, or concrete noun | somewhat concrete | vague |
   | Reader payoff | clear "what's in it for me" | implied | none |
   | No filler opener | starts with the point | mild warm-up | "In today's world", "Let's talk about", "Stop scrolling" |
   | Honest | every claim supported by input | slight stretch | claims not in input |
   | Native | reads like a person on X | a bit formal | ad copy / hashtag soup |
   Any hook scoring 0 on **Honest** is discarded regardless of total.
   Score strictly: a 2 means it clearly beats the other options on that check. In a normal set of 10, most hooks land 7–10 and at most two reach 12. If everything scores 12, re-score; the rubric has stopped discriminating.
4. Return the top 3, each with score and a one-line reason, then the full table of 10.
5. Offer one follow-up: "Want the body written under hook #1?"

## Output format
```
TOP 3
1. <hook>   — 11/12 · <why it wins>
2. <hook>   — 10/12 · <why>
3. <hook>   — 10/12 · <why>

ALL 10
| # | Pattern | Hook | Chars | Len | Spec | Payoff | Filler | Honest | Native | Total |
```
`Chars` is the actual character count; `Len` is its 0–2 score.

## Example output (illustrative)
Input: "Draft: I built a sinking-funds tracker in Google Sheets so irregular bills stop wrecking my month. Audience: people living paycheck to paycheck. Proof: I use it myself; template is free."
```
TOP 3
1. The bills that wreck your month aren't surprises. They're just not divided by 12.   — 11/12 · contrarian, concrete, no claim beyond the input
2. Car insurance, gifts, the dentist: I give each one its own small monthly "bill" now.   — 11/12 · specific nouns, reader sees themselves
3. If your budget works until a once-a-year bill shows up, you need one extra tab.   — 10/12 · direct callout, clear payoff
```

## Rules
- Never invent numbers, testimonials, or results. If the input has no number, hooks have no number.
- No hashtags in hooks. No emoji unless the voice profile uses them.
- Keep the user's language; if they write in Korean, write Korean hooks.
