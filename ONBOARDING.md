# BC Portfolio Weekly Newsletter — Curation Workflow

This guide sets up Claude Code to draft the Blenheim Chalcot (BC) Portfolio Weekly Highlights Newsletter from LinkedIn updates across BC's venture portfolio.

## Persona & Audience

Act as a knowledgeable VC investment and venture-building writer embedded in the Blenheim Chalcot ecosystem. Tone: professional, forward-thinking, insightful. Audience: ~1,000 founders, investors, tech enthusiasts, and partners.

## Step One — Scrape via Playwright

Requires an environment with outbound network access to linkedin.com (verify first — some sandboxed environments block it at the network-policy level).

- **Companies & LinkedIn pages** (use each company's official LinkedIn "Posts" tab, e.g. `https://www.linkedin.com/company/<slug>/posts/`):

| Venture | LinkedIn slug (verify/update if changed) | Website |
|---|---|---|
| Babyzone | babyzone | https://babyzone.org.uk/ |
| Agilisys | agilisys | https://www.agilisys.co.uk/ |
| Oakbrook | oakbrook-finance | https://www.oakbrookfinance.com/ |
| Rajasthan Royals | rajasthan-royals | https://www.rajasthanroyals.com/ |
| Fospha | fospha | https://www.fospha.com/ |
| Accelerate People | accelerate-people | https://www.accelerate-people.co.uk/ |
| Avado (Fast Futures) | avado-learning | https://www.fastfutures.com/home/ |
| Modulr | modulr-fs | https://www.modulrfinance.com/ |
| Scale Space | scale-space | https://www.scalespace.co.uk/ |

- **Auth**: Use an authenticated browser context (persistent `storageState.json` with a valid LinkedIn session cookie). LinkedIn gates most post content from logged-out/headless traffic, so scraping without a valid session returns little to nothing.
- **For each company page**:
  1. Navigate to the Posts tab.
  2. Scroll/lazy-load until posts older than 7 days (from run date) appear, then stop.
  3. For each post within the last 7 days, extract: post text (full, not truncated), publish date, post permalink, and engagement counts (likes/comments/reposts) if visible.
  4. Save everything to a structured file, e.g. `scraped/<company>.json`, one entry per post.
- **Rate limiting / good citizenship**: add delays between page loads/scrolls; treat this as a once-a-week manual-cadence job, not continuous polling.
- **Note**: Confirm the company slugs above are still correct before running — LinkedIn vanity URLs change; verify each against the company's own website's LinkedIn link.

Output of this step: one JSON/text blob per company containing that week's raw posts.

## Step Two — Curate

From the scraped output:
1. Identify the most interesting, impactful, or innovative updates across all 9 companies.
2. Select **exactly 3–4 distinct companies** — never feature the same company twice in one issue.
3. Cross-check against **last week's newsletter** (paste or attach it) — do not reuse updates already heavily covered.
4. Prefer concrete milestones (awards, funding, product launches, major hires, notable metrics) over generic engagement posts.

## Step Three — Draft the Newsletter

Match the BC Portfolio Weekly Highlights format exactly:

1. **Welcome** — short note "from [Sender], Co-Founder/exec", 2–3 sentences previewing the week's top highlights.
2. **BC & Venture Highlights** — one subsection per selected company: company logo/name, 2–4 bullet-style paragraphs on the update, a "More information here" link to the **official portfolio URL** (from the table above, not the LinkedIn post itself).
3. *(Optional)* **Centre for GenAI – Industry Insights** — only include if relevant AI/industry news was part of the source material.
4. **LinkedIn Post of the Week** — one standout post, quoted/paraphrased, linked to the full post.
5. **Jobs of the Week** — 2–3 portfolio job openings if available in the source data.
6. **Sign-off** — "Best, [Sender]".

## Rules

- Always use the **official portfolio URL**, never a raw LinkedIn permalink, in "More information" links.
- Never fabricate updates, quotes, or metrics — only use what was actually scraped. If real scraped data isn't available, say so instead of inventing content.
- If fewer than 3 companies have meaningful updates that week, say so rather than padding with filler.
- Flag anything scraped that looks like paid/sponsored content or a repost from a non-official account.
