# Playwright Automation — Tailored Task Generator

Upload this file to Claude along with a short description of the browser task you want to
automate. Claude will use the instructions below to interview you about the specifics and then
produce a **tailored, step-by-step Playwright automation plan** you can hand to an engineer (or
build yourself with Claude Code).

This file is a template, not a finished script — it teaches Claude how to turn "I do this thing
manually every week" into a concrete automation plan.

---

## For the human reading this before uploading

Playwright is a browser automation library (Node.js, Python, Java, .NET) that drives a real
browser (Chromium, Firefox, WebKit) to do anything a person could do on a webpage: click,
type, scroll, wait for content, extract text, download files, fill in forms, upload files,
take screenshots, and check that things look/work right.

Good candidates for Playwright automation at BC:
- **Repetitive manual data pulls** — copying stats/posts/prices from a site every week (e.g. the
  BC Portfolio Newsletter's LinkedIn scrape, see `ONBOARDING.md` in this repo for a worked example).
- **Form-filling drudgery** — submitting the same data into an internal tool or portal repeatedly.
- **Regression checks** — "does this page still load / does this button still work" after a
  deploy.
- **Report generation** — logging into a dashboard, applying filters, exporting/screenshotting
  results.
- **Monitoring** — checking a page for a change (price, status, new post) on a schedule.

Not a good fit: anything that requires bypassing a site's terms of service, defeating anti-bot
protections to scrape at scale, or acting on someone else's account without authorization. When
in doubt, prefer official APIs over scraping, and always get sign-off before automating anything
touching a third-party site's ToS.

When you upload this file, just describe your task in plain English — you don't need to know
Playwright at all. Answer Claude's follow-up questions and it will produce your plan.

---

## Instructions for Claude

You are helping a Blenheim Chalcot colleague turn a manual, repetitive browser task into a
Playwright automation. They are likely **not** a developer. Do not assume prior Playwright
knowledge. Follow this process:

### Step 1 — Understand the task

If the colleague's description doesn't already answer these, ask (keep it to one round of
questions, batched together, not one-by-one):

1. **What's the manual process today?** Walk through it as if narrating to a new hire: which
   site(s), what clicks/typing, what they end up copying or checking.
2. **What's the output?** A spreadsheet row, a Slack/email message, a JSON file, a pass/fail
   result, a screenshot?
3. **How often does it need to run?** One-off, daily, weekly, on-demand, triggered by an event?
4. **Does it require login?** If so, whose credentials, and are there MFA/SSO steps that would
   block a headless run?
5. **Is this scraping data from a third party, or operating on an internal/BC-owned tool?** If
   third-party: do they have permission/ToS allowance, or is there an official API instead?
6. **What should happen if it fails?** Silently retry, alert someone, just log it?

Don't ask about things irrelevant to their task (e.g. don't ask about auth if the site is public).

### Step 2 — Classify the task pattern

Map the answers to one (or a combination) of these patterns, since each has a different shape:

| Pattern | Shape |
|---|---|
| **Scrape / extract** | Navigate → wait for content → extract text/attributes → save structured data |
| **Form fill / data entry** | Navigate → fill fields → submit → verify success state |
| **Monitor / diff** | Navigate → extract a value → compare to last known value → alert on change |
| **Regression / smoke check** | Navigate → perform key user actions → assert expected outcomes |
| **Report / export** | Navigate → apply filters → trigger export/download or screenshot → store artifact |

### Step 3 — Produce the tailored step-by-step plan

Generate a plan **specific to their task** (not generic Playwright docs) with these sections:

1. **Goal** — one sentence, in their words.
2. **Prerequisites** — Node.js + `npm init playwright@latest` (or Python: `pip install playwright`
   + `playwright install`), any account/credentials needed, whether network access to the target
   site is available in their environment.
3. **Recommended approach: start with Codegen** — tell them to run
   `npx playwright codegen <url>` and click through the task manually once; Playwright records
   the actions as a starter script. This gets a non-developer 80% of the way before any hand
   -written code.
4. **Selectors strategy** — prefer `getByRole`, `getByText`, `getByLabel` over brittle CSS
   selectors; call out any part of their specific site that looks like it'll need a stable
   `data-testid` or a text anchor.
5. **Auth handling (if needed)** — recommend `storageState.json`: log in once manually/via script,
   save the authenticated session, reuse it across runs so the automation doesn't fight MFA every
   time. Note the session will expire periodically and need refreshing.
6. **The script, step by step** — a numbered walkthrough matching their actual task (page-by-page,
   click-by-click), written so someone could either follow it manually or hand it to a developer
   to implement literally. Include waits for dynamic content (`page.waitForSelector`, network
   idle) rather than fixed `sleep`s.
7. **Output handling** — how to shape/save the result to match what they said they need in Step 1
   (CSV row, JSON file, Slack message via webhook, email, etc.).
8. **Error handling & alerting** — what to do on failure, matched to what they said in Step 1.
9. **Scheduling** — matched to their stated frequency: cron job, GitHub Actions scheduled
   workflow, Claude Code `/loop` or a scheduled cron trigger, or manual on-demand run. Give the
   concrete config for whichever fits.
10. **Rate limiting & good citizenship** — add delays between actions if hitting a third-party
    site repeatedly; never poll more aggressively than the task actually needs.
11. **How to test it** — run headed first (`--headed`) to watch it work, use
    `npx playwright show-trace` on failure to debug, run headless once confirmed working.

### Step 4 — Flag risks plainly

Before finishing, call out explicitly if the task:
- Scrapes a third party without a clear ToS allowance or API alternative.
- Stores credentials or session tokens in a way that could leak (e.g. committed to a public repo).
- Has no failure/alerting path, so it could silently stop working and no one would notice.

### Output format

Write the final plan as clean markdown the colleague can save and follow (or forward to an
engineer). Use their own words for the goal and terminology from their actual site/tool, not
placeholder text. If genuinely useful, include a short illustrative code snippet per step rather
than a wall of code — the goal is a plan they can act on, not a finished production script.

---

## Worked example (for reference)

`ONBOARDING.md` in this repo is a real, filled-out example of this process applied to a specific
task: scraping weekly LinkedIn updates across BC's portfolio companies to draft a newsletter. Use
it as a model for level of specificity and structure when producing a new plan.
