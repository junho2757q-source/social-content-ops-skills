# Example run: `caption-hashtag-linter`

Real run, not simulated. Agent: OpenAI Codex CLI 0.166.0 (`codex exec`, read-only sandbox) with this repo's skills installed in `.agents/skills/`. Run on 2026-11-30. Output pasted unedited below. The input is a demo scenario, not a real customer.

## Prompt

> Use the caption-hashtag-linter skill. Platform: Instagram. Goal: saves. Niche keywords: budgeting, sinking funds, budget template, paycheck to paycheck. Caption: Hey guys!! So today I wanted to share something I've been working on for weeks... my new budget template is finally here 🎉🎉 It has 4 tabs: monthly budget, sinking funds, debt payoff and a 52-week savings tracker. Honestly it changed my life and it will change yours too, guaranteed! Link in bio! Comment below! Tag a friend! Save this! #budget #money #finance #savings #reels #explore #fyp #budgeting #moneytips

## Output

## Instagram caption audit · Goal is saves

| Check | Result | Note |
|---|---|---|
| Length | PASS | The draft fits within the 2,200-character reference limit. |
| First line | FIX | The budget template comes after a long opener. |
| One CTA | FIX | The draft asks readers to visit the bio, comment, tag a friend, and save. |
| Readability | FIX | Break up the paragraph so readers can scan the four tabs. |
| Hashtags | FIX | Trim nine tags to five and remove generic discovery tags like `#reels`, `#explore`, and `#fyp`. |
| Claims | FIX | Remove the guaranteed life change. The four tabs and 52-week tracker are details supplied in the draft. |
| Links | PASS | The draft contains no raw URL. |

## Fixed caption

My new budget template is here 🎉 If you’re living paycheck to paycheck, start by planning your next one.

It has 4 tabs:  
• Monthly budget  
• Sinking funds  
• Debt payoff  
• 52-week savings tracker

Save this for your next payday.

#budgeting #savingmoney #sinkingfunds #budgettemplate #paychecktopaycheck

## Changes

- Moved the template into the first line and added a payday angle.
- Put each tab on its own line and removed the guarantee.
- Kept one call to action tied to a specific moment: saving the post for payday.
- Used two broad tags (`#budgeting`, `#savingmoney`) and three niche tags (`#sinkingfunds`, `#budgettemplate`, `#paychecktopaycheck`).

Instagram Help was temporarily unavailable, so verify the current hashtag limit before posting. [Instagram Help](https://help.instagram.com/351460621611097)
