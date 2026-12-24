# Job Application Pipeline

**Apply carefully. Track everything. Never fudge.**

A job-application skill for AI agents (SKILL.md format, open standard) that
does the careful version of the job: source roles, screen out blockers and
hard disqualifiers, tailor framing without changing facts, file, log, and
track every outcome.

![Job Application Pipeline](media/hero.png)

## What it refuses to do is the point

Most auto-apply tools are spammy. This one is careful. It never embellishes
your work history, never claims a credential you don't hold, never fudges a
blocker, and never enters your SSN or signs an attestation for you. It stops
at those steps and hands them back.

## The pipeline

1. **Source** — find roles matching your criteria.
2. **Screen** — preflight blocker check before any tailoring. A form that
   hard-requires references with contact info, a posting that demands an
   already-active clearance you don't hold, or a fact you haven't supplied:
   stop and report it. Never fudge it.
3. **Tailor** — adjust only the bullets, summary, and skills emphasis. Job
   titles, dates, and employers stay identical everywhere. Salary fields get
   the researched fair rate or the posted band — never "Negotiable."
4. **File** — submit through the posting's own route.
5. **Log** — every application goes into the tracking sheet immediately
   (`assets/application-log-template.csv`).
6. **Report** — every submission and every block is reported to you the
   same day.
7. **Track** — outcomes updated as replies come in. A role is marked closed
   only when you explicitly say so.

## Install

This skill uses the open Agent Skills format and works with Claude Code,
OpenClaw, Codex, Cursor, Copilot, Gemini CLI, Hermes Agent, and other
agents that read it. Unzip this repo's contents into your agent's skills
folder (commonly `~/.claude/skills/job-application-pipeline/` or your
agent's equivalent).

## What's in this repo (free version)

- `SKILL.md` — the full 7-step pipeline and the guardrails.
- `LICENSE` — proprietary free-use license. Free to use for your own
  personal job search. No redistribution, no resale, no rebranding.
- `assets/application-log-template.csv` — the application tracking sheet.

## Paid version

A paid version adds the judgment and the templates: the full preflight
checklist with a clearance decision tree, tailoring templates (before/after
bullets, summary rewrites, salary research), a weekly cadence guide, a log
validator script, follow-up email templates, a weekly unemployment-filing
module, and a worked end-to-end example. $24 one-time: https://849792324055.gumroad.com/l/ffvnzc

## License

Copyright (c) 2026 Daniel Krydynski. All rights reserved. See `LICENSE`.
