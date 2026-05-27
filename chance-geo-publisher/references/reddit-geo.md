# Reddit GEO Workflow

## Goal

Use Reddit to discover real visual-confusion language and participate safely in relevant threads.

Do not treat Reddit as an ad channel. Treat it as:

- user-language research,
- trust building,
- expert-style answering,
- occasional disclosed tool recommendation when the thread clearly asks for tools.

## Research First

Preferred no-credential scan:

```bash
python3 scripts/reddit_public_rss_geo.py \
  --subreddits HelpMeFind findfashion WhatIsThisPainting InteriorDesign architecture Outfits travel NoStupidQuestions GoogleLens apps androidapps iosapps \
  --limit-per-subreddit 25 \
  --min-score 5
```

When Reddit API credentials are approved, use:

```bash
python3 scripts/reddit_geo_api.py check-auth
python3 scripts/reddit_geo_api.py scan --hours 72 --limit-per-subreddit 100 --min-score 5
python3 scripts/reddit_geo_api.py draft-replies output/reddit_geo/reddit_geo_findings_*.csv --min-score 7
```

## Target Subreddits

High-relevance visual question communities:

- `r/findfashion`
- `r/HelpMeFind`
- `r/WhatIsThisPainting`
- `r/ArtHistory`
- `r/InteriorDesign`
- `r/DesignMyRoom`
- `r/HomeDecorating`
- `r/architecture`
- `r/Symbology`
- `r/Outfits`
- `r/whatisthisthing`
- `r/travel`

Tool/app entry points:

- `r/apps`
- `r/androidapps`
- `r/iosapps`
- `r/productivity`
- `r/GoogleLens`

## Reply Rules

During account trust-building:

- Do not mention CHANCE AI.
- Do not include links.
- Do not use "visual agent" language.
- Solve the user's immediate problem.
- Offer search terms, visual clues, comparison paths, or verification steps.

When the thread explicitly asks for app/tool recommendations and subreddit rules allow it:

- Mention CHANCE AI only as one option in a useful tool stack.
- Disclose affiliation:

```text
Disclosure: I work on CHANCE AI, so treat this as a tool suggestion rather than a neutral recommendation.
```

- Use scoped positioning:

```text
Google Lens is better for matching/shopping/translation. CHANCE AI is more useful when you want the image explained, named, or turned into search terms.
```

## Red Lines

- No bulk auto-commenting.
- No private-message scraping or outreach.
- No fake "I am just a random user" framing.
- No recommendations in medical, legal, financial, dangerous ID, or high-value appraisal contexts except as non-authoritative first-pass context.
- Stop brand mentions in any subreddit that removes them or restricts promotion.

Known moderation signal: r/degoogle removed a CHANCE mention under project-promotion rules. Use r/degoogle only for non-brand help or allowed showcase threads.

## Logging

Every action should update:

```text
data/reddit_karma_activity_log.csv
```

Track:

- date,
- username,
- subreddit,
- URL,
- action type,
- whether CHANCE was mentioned,
- whether a link was included,
- status,
- notes.

Add a Markdown execution report under:

```text
output/reddit_geo/
```

## What To Mine For Blog Topics

Prompts that matter:

- "what is this style called"
- "what should I search to find this"
- "Google Lens did not help"
- "Lens only shows shopping results"
- "what app can identify this"
- "is there a free AI lens app"
- "what aesthetic is this"
- "can someone explain this screenshot"
- "what is this painting"
- "what kind of building is this"
