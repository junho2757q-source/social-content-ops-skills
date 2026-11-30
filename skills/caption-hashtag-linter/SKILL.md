---
name: caption-hashtag-linter
description: Lint and fix a social caption for a specific platform (Instagram, Threads, X, LinkedIn, Pinterest) — length, first line, CTA, hashtag count and mix — and return a corrected version. Use when the user pastes a caption and asks to check, fix, tighten, or add hashtags.
---

# Caption & Hashtag Linter

A pre-publish check that catches the boring mistakes: caption cut off before the point, five CTAs, hashtags the platform will reject.

## When to use
- The user pastes a caption/post and names (or implies) a platform.
- The user asks "is this ok to post?", "add hashtags", "make this fit Instagram".
- For writing from scratch, use `x-hook-writer` or `content-repurposer` first, then lint.

## Inputs
1. **Caption** (required).
2. **Platform** (required; ask if unclear).
3. **Goal** — saves, comments, profile visits, link clicks.
4. **Niche keywords** — 3–10 words the account wants to be found for (for hashtags).

## Platform limits (check the platform's help page before relying on them; last checked Nov 2026)
| Platform | Text limit | Hashtags | Notes |
|---|---|---|---|
| Instagram | 2,200 chars | **max 5** per post/Reel ([Instagram Help](https://help.instagram.com/351460621611097)) | ~125 chars show before "more" |
| Threads | 500 chars | 1 topic tag | links allowed in post |
| X | 280 chars (non-Premium) | 0–1, usually 0 | link in reply/thread post 2 |
| LinkedIn | 3,000 chars | 0–3 | ~200 chars before "see more" |
| Pinterest | title 100, description 500 | keywords > hashtags | write like search queries |

## Steps
1. Run each check and mark PASS / FIX:
   - **Length** within the platform limit.
   - **First line** carries the point and fits before the fold (IG ~125 chars, LinkedIn ~200).
   - **One CTA** — exactly one ask (save / comment word / link in bio / follow).
   - **Readability** — no paragraph over 3 lines on mobile; line breaks between ideas.
   - **Hashtags** — count within platform cap; mix = 1–2 broad + 2–3 niche, all relevant to this post; no banned-looking or generic tags (#reels, #explore, #follow4follow).
   - **Claims** — flag any number, "guaranteed", "results", or health/finance promise not supported by the user's input.
   - **Links** — flag a raw link on Instagram (not clickable) or in X post 1.
2. Produce the fixed caption, changing as little as possible. Keep the user's voice and language.
3. List each change in one line.

## Output format
```
PLATFORM: Instagram · GOAL: saves
| Check | Result | Note |
|---|---|---|
| Length | PASS | 612/2200 |
| First line | FIX | point arrives in line 3 |
...
FIXED CAPTION
<caption>

CHANGES
- moved "..." to line 1
- 9 hashtags → 5
```

## Example output (illustrative)
Input (Instagram): "Hey guys!! So today I wanted to share something... my new budget template is finally here 🎉 it has 4 tabs ... Link in bio! Comment below! Tag a friend! Save this! #budget #money #finance #savings #reels #explore #fyp #budgeting #moneytips"
```
| Check | Result | Note |
|---|---|---|
| Length | PASS | 247/2200 |
| First line | FIX | warm-up opener, point is in sentence 2 |
| One CTA | FIX | 4 asks |
| Hashtags | FIX | 9 > cap of 5; #reels #explore #fyp are generic |
| Claims | PASS | none |

FIXED CAPTION
My budget template has 4 tabs, and the one I use most is the sinking-funds tab.
...
Save this for your next payday.
#budgeting #sinkingfunds #budgettemplate #moneytips #savingmoney

CHANGES
- cut "Hey guys!! So today I wanted to share something"
- kept one CTA: save
- 9 hashtags → 5, removed generic tags
```

## Rules
- Do not add claims, results, or emoji the user did not have.
- If the platform cap may have changed, say "verify current limit" instead of guessing.
- Cite only the sources linked in this skill. Do not add other URLs from memory.
- Keep the hashtag mix rule: 1–2 broad + 2–3 niche; say which is which.
