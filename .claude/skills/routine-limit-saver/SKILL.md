---
name: routine-limit-saver
description: Use when Claude usage limits or API bills run out because of scheduled tasks and routine bots. Audits every recurring task, counts Claude runs per day, finds the biggest eaters and moves routine work to scripts or free LLM tiers (Gemini, Groq, Cloudflare Workers AI, FreeLLMAPI) while keeping judgement work on Claude.
---

# Routine limit saver

The cost of an automated setup is driven by **how many times Claude is started**, not by which
fetch or search tool it uses. A task that runs every hour costs 24 runs a day even when it
ends with "nothing new". This skill finds those runs and removes them.

## 1. Audit (read-only)

1. List every enabled recurring scheduled task (all projects, not only the current one), plus
   CI workflows that call a paid LLM API (grep `.github/workflows` for `ANTHROPIC_API_KEY`,
   `CLAUDE_API_KEY`, `OPENAI_API_KEY`).
2. For each one compute **runs per day** from its cron:
   hourly = 24, `*/2` = 12, `*/3` = 8, `*/4` = 6, `*/6` = 4, daily = 1, weekly = 1/7.
   Add sub-agents the prompt starts (one sub-agent = one more run).
3. Check that the cron matches the prompt. A prompt that says "weekly" on a `*/6` cron is
   pure waste and the easiest fix.
4. Sort by runs per day. The top 3 usually hold half of all usage.

Output a short table: task, schedule, runs/day, what it usually ends with
("nothing to do", "posted", "report"), and a verdict from step 2.

## 2. Classify each task

| Kind of work | Where it should run |
|---|---|
| Health checks, "is CI green", uptime, "anything new?" polling | **Script, no LLM.** GitHub Actions cron or a tiny worker. Alert (Telegram, email, issue) only when something is wrong. Wake Claude only then. |
| Collect data and summarise: trends, listening, analytics numbers, SEO stats | **Script + free model.** Script fetches, a free model writes the 5-line summary. |
| Short routine posts from a ready queue or template: choice questions, reposting a queue with keywords | **Free model**, with a strict format check in code (length, banned words, no links). |
| Facts that must be right: news, money numbers, trading charts, legal claims | **Claude**, but fewer runs: batch them, start a cheaper Claude model for drafting, keep the strong model for checking. |
| Browser work on logged-in accounts, code changes and PRs, decisions | **Claude.** Lower the frequency instead. |

## 3. Free model options

- **Direct free tiers** you may already hold keys for: Google AI Studio (Gemini), Groq,
  Cerebras, OpenRouter free models, Mistral, Cloudflare Workers AI (free daily allowance on
  any Cloudflare account). Check each provider's current limits and terms before relying on it.
- **FreeLLMAPI** (github.com/tashfeenahmed/freellmapi, MIT) is a self-hosted router that stacks
  many free tiers behind one OpenAI-compatible `/v1` endpoint (and an Anthropic-style
  `/v1/messages`), with failover when one tier hits its limit. Runs in Docker, on a small
  server, or inside a CI job.

Be honest about the trade-offs:
- Pointing Claude Code at FreeLLMAPI does **not** give you free Claude. Its own README says
  Claude model names are routing aliases: a free model answers unless you add a provider
  that serves real Claude. You get the Claude Code interface with a weaker brain.
- Free tiers have daily caps; quality drops late in the day as the best models hit them.
- Some free tiers may use your prompts for training. Never send private data, keys,
  customer lists or unpublished numbers to them.
- Scheduled cloud Claude sessions always run on Claude. The only way to save their limit is
  to run them less often or move the work out of them.

## 4. Roll out safely

1. Start with zero-risk wins: fix cron/prompt mismatches, cut hourly polling to the few
   hours that matter, merge duplicate tasks.
2. Replace one polling task with a script gate. Run both side by side for 2–3 days and
   compare what each caught.
3. Move one routine writer to a free model with a code-level quality check. Keep a fallback:
   if the free model fails or the check rejects its text, the old Claude task runs.
4. Re-count runs per day after a week and report before/after numbers.

Never turn off a task the owner asked for without saying so; change its schedule or engine,
not its purpose.

## Report format

- One line: runs/day before → expected after.
- Top eaters with their runs/day.
- What moves where (script / free model / stays on Claude) and why.
- What was changed already, what needs the owner's yes.
