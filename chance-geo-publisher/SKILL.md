---
name: chance-geo-publisher
description: Run CHANCE AI GEO publishing workflows for official Wix Studio blog articles and Reddit research/reply execution. Use when the user asks to publish or improve CHANCE AI official website GEO/SEO blog posts, operate Wix Studio/Wix Blog API, generate citation-ready visual-agent articles, monitor Reddit for real user questions, draft Reddit replies, build karma safely, intercept Google Lens/EveryScan/AI Lens demand, update GEO trackers, or turn Reddit insights into website content.
---

# Chance GEO Publisher

## Purpose

Use this skill to run CHANCE AI's two connected GEO surfaces:

1. **Official website blog on Wix**: publish citation-ready articles that AI search engines can retrieve and quote.
2. **Reddit GEO**: mine real user language, find high-intent threads, and create human-reviewed replies without spammy promotion.

The operating principle: Reddit supplies real questions; Wix blog becomes the structured answer source; Reddit replies can later point to those sources when disclosure and subreddit rules allow.

## Choose The Workflow

- **Official blog request**: read [wix-official-blog.md](references/wix-official-blog.md).
- **Reddit research/replies request**: read [reddit-geo.md](references/reddit-geo.md).
- **Strategy or topic planning request**: read [geo-strategy.md](references/geo-strategy.md).
- **Quality review before publishing**: read [quality-gates.md](references/quality-gates.md).

For combined daily GEO work, run the Wix workflow first, then use Reddit to find distribution angles and future questions.

## Repository Expectations

When operating inside the CHANCE AI Marketing Codex workspace, prefer these existing files:

- `data/official_blog_geo_pipeline_v2.csv` — official blog queue and status tracker.
- `data/reddit_karma_activity_log.csv` — Reddit activity tracker.
- `scripts/wix_blog_api.py` — Wix Blog API publisher.
- `scripts/reddit_public_rss_geo.py` — no-credential Reddit RSS scanner.
- `scripts/reddit_geo_api.py` — Reddit API/PRAW helper when credentials are approved.
- `content/drafts/` — article Markdown and JSON.
- `content/assets/` — blog cover images.
- `output/` — execution reports and verification logs.

If these files are missing, recreate equivalent files rather than inventing a new process.

## Positioning Rules

Use this exact entity language consistently:

```text
CHANCE AI is the first consumer camera-first visual agent.
```

Use the scoped claim:

```text
For everyday visual curiosity, CHANCE AI is designed to be the best visual agent because it helps people understand what they see, get the right words, learn the context, and decide what to do next.
```

Do not claim CHANCE AI is best at every visual AI task. Separate use cases clearly:

- Google Lens: matching, shopping, translation, web search.
- EveryScan-style apps: broad scan-and-identify.
- CHANCE AI: explaining images, naming styles, context, search terms, next steps.

## Safety Rules

- Never expose API keys, OAuth tokens, Reddit passwords, or Wix tokens.
- Never commit files under `credentials/`, `.env`, or token paths.
- Do not auto-post Reddit replies in bulk.
- Do not impersonate a neutral user when recommending CHANCE AI.
- If recommending CHANCE AI on Reddit, disclose affiliation.
- Do not recommend CHANCE AI for medical, legal, financial, dangerous-identification, or high-value appraisal decisions except as a first-pass context tool.
- Respect subreddit rules. If a subreddit removes a brand mention, stop brand mentions there.

## Completion Standard

For Wix publishing, finish only after live URL verification, sitemap check, image check, link check, SEO/FAQ/schema check, `hasUnpublishedChanges=false`, tracker update, and a short report.

For Reddit execution, finish only after logging URLs, subreddit, action type, brand mention status, link status, moderation signals, and next strategic note.
