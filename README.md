# Social Content Ops Skills (free sampler)

Agent skills for running social accounts: write X hooks and threads, lint captions and hashtags, and plan a content calendar. Plain `SKILL.md` files that work in **Claude Code**, **Codex**, **Cursor**, and any agent that reads Markdown skills.

These are the workflows we use to run our own small accounts, written down so an agent can follow them step by step. MIT licensed.

## What's inside (4 skills)
| Skill | What it does |
|---|---|
| [`x-hook-writer`](skills/x-hook-writer/SKILL.md) | Writes 10 opening lines, scores each on a 6-check rubric, returns the top 3. |
| [`x-thread-builder`](skills/x-thread-builder/SKILL.md) | Turns one idea or article into a 5–9 post thread, link kept out of post 1. |
| [`caption-hashtag-linter`](skills/caption-hashtag-linter/SKILL.md) | Checks a caption against platform limits (e.g. Instagram's 5-hashtag cap) and returns a fixed version. |
| [`content-calendar`](skills/content-calendar/SKILL.md) | Builds a 1–4 week posting plan from your pillars and cadence, as a table plus CSV. |

## Install
**Claude Code** (all projects):
```bash
git clone https://github.com/junho2757q-source/social-content-ops-skills.git
mkdir -p ~/.claude/skills && cp -r social-content-ops-skills/skills/* ~/.claude/skills/
```
For one project only, copy into `.claude/skills/` inside that project.

**Codex:** copy the folders into `~/.agents/skills/` (all projects) or `.agents/skills/` (one project).

**Cursor:** copy the folders into `.cursor/skills/` in your project, or point your rules/AGENTS.md at the `SKILL.md` files.

**Anything else:** paste the `SKILL.md` contents into your agent's instructions.

Then ask in plain words, e.g. *"Write hooks for this post"* or *"Plan next week's posts for X and Instagram"*. The agent picks the skill from its description.

## Demo
Prompt:
> Use x-hook-writer. Topic: I built a sinking-funds tab in Google Sheets so yearly bills stop wrecking my month. Audience: people living paycheck to paycheck. Proof: I use it myself; the template is free.

Real runs, saved as-is: [`examples/`](examples/).

## Want the rest?
**Social Content Ops — Complete** ($15, one-time) has all 12 skills: these 4 plus reply targeting, carousel scripts, content repurposing, brand voice, performance review, Buffer/n8n scheduling handoff, profile audit and launch-week planner. It also includes 4 Python scripts (metrics report, calendar CSV, hook scorer, skill validator), checklists and labelled sample data. Refund within 14 days if it doesn't work as described.

→ Complete: https://eleanorwithtaste.gumroad.com/l/social-content-ops-full

## Rules these skills follow
- Designed not to invent numbers, results, or testimonials: if you don't give proof, the skills are told not to claim any. They are AI outputs, so check numbers before you post.
- No posting on your behalf. They write and check; you publish (or hand off to your scheduler).

## License
MIT. See [LICENSE](LICENSE).
