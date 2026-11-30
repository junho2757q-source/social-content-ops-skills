# Example run: `x-hook-writer`

Real run, not simulated. Agent: OpenAI Codex CLI 0.166.0 (`codex exec`, read-only sandbox) with this repo's skills installed in `.agents/skills/`. Run on 2026-11-30. Output pasted unedited below. The input is a demo scenario, not a real customer.

## Prompt

> Use the x-hook-writer skill. Topic: I built a sinking-funds tab in Google Sheets so yearly bills (car insurance, gifts, dentist) stop wrecking my month. Audience: people living paycheck to paycheck. Proof: I use it myself; the template is free. No other numbers are available.

## Output

## Top 3

1. **Living paycheck to paycheck? I made a free Google Sheets tab to plan ahead for yearly bills.** — **12/12** · Names the reader and tells them exactly what the free template helps with.
2. **If your budget works until car insurance comes due, here's the free template I use.** — **12/12** · Starts with a recognizable moment and backs up the offer with personal use.
3. **I use a Google Sheets tab to set money aside for car insurance, gifts, and the dentist.** — **11/12** · Shows what you use the tab for in everyday terms.

## All 10

The list hooks name the expenses you supplied and leave out numerical claims.

| # | Pattern | Hook | Chars | Len | Spec | Payoff | Filler | Honest | Native | Total |
|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | Specific result | I use a Google Sheets tab to set money aside for car insurance, gifts, and the dentist. | 87 | 2 | 2 | 1 | 2 | 2 | 2 | 11 |
| 2 | Specific result | Car insurance used to wreck my month. Now I set money aside for it before the bill comes. | 89 | 2 | 2 | 1 | 2 | 2 | 2 | 11 |
| 3 | Contrarian | A yearly bill belongs in my monthly budget. That's why I built a sinking-funds tab. | 83 | 2 | 1 | 1 | 2 | 2 | 2 | 10 |
| 4 | Contrarian | I plan for my dentist bill before it shows up in my budget. | 59 | 2 | 2 | 1 | 2 | 2 | 1 | 10 |
| 5 | Curiosity gap | Here's what I changed so a yearly bill could stop wrecking my month. | 68 | 2 | 1 | 2 | 1 | 2 | 2 | 10 |
| 6 | Curiosity gap | I built a free Google Sheets template for the bills that used to throw off my month. | 84 | 2 | 2 | 2 | 2 | 2 | 1 | 11 |
| 7 | List promise | Car insurance, gifts, the dentist: here's how I set money aside for each. | 73 | 2 | 2 | 1 | 2 | 2 | 2 | 11 |
| 8 | List promise | Here's how I plan for car insurance, gifts, and dentist bills in the same Google Sheets tab. | 92 | 2 | 2 | 2 | 1 | 2 | 1 | 10 |
| 9 | Direct callout | Living paycheck to paycheck? I made a free Google Sheets tab to plan ahead for yearly bills. | 92 | 2 | 2 | 2 | 2 | 2 | 2 | 12 |
| 10 | Direct callout | If your budget works until car insurance comes due, here's the free template I use. | 83 | 2 | 2 | 2 | 2 | 2 | 2 | 12 |

Want the body written under hook #1?
