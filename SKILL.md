---
name: job-application-pipeline
description: "Runs a careful, honest job-application pipeline: source roles, screen out blockers and hard disqualifiers, tailor framing without changing facts, file applications, and log every submission and outcome in a tracking sheet. Use when a job seeker wants an agent to apply for roles on their behalf without embellishing, fudging, or submitting anything they haven't approved."
compatibility: Requires an agent with web browsing and file access. Works with Claude Code, OpenClaw, Codex, Cursor, and other Agent Skills clients.
---

# Job Application Pipeline — Free Version

A complete workflow for applying to jobs through an AI agent, built around one
rule: **tailor the framing, never the facts.** Every submission is logged, every
block is reported, and nothing sensitive is ever entered by the agent.

This free version is the full core pipeline. It is genuinely useful on its own:
anyone can run a careful application process with it. A paid version adds the
judgment and templates — a detailed preflight checklist, tailoring templates,
a weekly cadence guide, a log validator script, follow-up email templates, a
weekly unemployment-filing module, and a worked end-to-end example. See
`README.md` at the product root for the full split. Paid version ($24
one-time): https://849792324055.gumroad.com/l/ffvnzc

## Before you start

Collect these from the user first. Do not begin sourcing roles until all of
them are set:

- **Master resume.** Job titles, dates, and employers exactly as printed on
  the resume. These never change, in any application, for any reason.
- **Target criteria.** Roles, locations, remote/on-site/hybrid, and the salary
  band the user will accept.
- **Clearance status.** One of: no clearance, able to obtain one, or already
  holds an active clearance. This drives the disqualifier screen.
- **Filing authorization.** Which roles the agent may file without asking, and
  which need approval first. Write it down. Never assume it.
- **Credentials the user does NOT hold.** List them explicitly (for example,
  a certification the user has never earned). The agent must never claim them,
  even when a posting lists them as desired.

## Step 1: Source roles

Search the user's chosen boards and company sites. For each role, record:
company, position, location, posted pay band if listed, posting URL, and date
posted. Skip roles that are clearly outside the target criteria.

## Step 2: Preflight blocker screen

Check every role for hard blockers **before** tailoring anything. If any of
these apply, stop and report it to the user. Never fudge a blocker:

- The form hard-requires references with contact information.
- The posting requires an already-active clearance and the user does not hold
  one. (Employer-sponsored clearance, or "ability to obtain," is fine.)
- The form demands a fact the user has not supplied.

Report the block, name the role, and move on. Do not work around it.

## Step 3: Hard-disqualifier screen

Skip honestly when a role requires something the user does not have: a
credential they do not hold, a degree they do not have, a license they do not
carry. Log the skip with the reason. Do not stretch the resume to fit.

## Step 4: Tailor framing, never facts

Per role, adjust only these: the bullet points, the summary, and the skills
emphasis. Master resume titles, dates, and employers stay identical
everywhere.

Salary fields: enter the researched fair rate for that specific role, or the
posted band. Never enter "Negotiable" and never invent a number.

## Step 5: File the application

Submit through the posting's own route. Then log it immediately in the
tracking sheet (see below) — never batch the logging for later.

## Step 6: Report every submission and every block

Tell the user the same day: what was filed, and what was blocked or skipped
and why. A submission the user doesn't know about didn't happen.

## Step 7: Track outcomes

Update the tracking sheet as replies come in: screen-outs, interviews,
offers, rejections. Mark a role closed only when the user explicitly says to.
Never close a row on your own judgment.

## Guardrails (non-negotiable)

- **Never embellish** work history, credentials, or experience. If the user
  tinkered with a tool, that is not proficiency. Say so or say nothing.
- **Never enter an SSN, sign an attestation, or click submit/certify** on the
  user's behalf without their explicit in-the-moment authorization. Stop at
  those steps and hand them back.
- **Never claim a credential the user does not hold**, even when a posting
  lists it as desired.
- **Verify before asserting.** Check the posting, the date, and the pay band
  from the source. Do not state a fact from memory.

## Tracking sheet

Use `assets/application-log-template.csv`. Columns:

`Date Applied, Company, Position, How Applied, Reference / Job ID, Status`

One row per application. `Status` values: Applied, Screened Out, Interview,
Offer, Closed. Fill in `Status` as outcomes arrive; never leave a filed
application unlogged.

## What this skill does not do

- It does not write a resume from scratch. The user supplies the master
  resume.
- It does not submit anything the user hasn't authorized for that role.
- It does not handle unemployment filings or benefits paperwork. (The paid
  version includes a state-specific weekly unemployment-filing module.)
- It does not contact employers, references, or recruiters on the user's
  behalf unless the user explicitly asks.
