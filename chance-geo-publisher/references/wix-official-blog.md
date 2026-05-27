# Wix Official Blog Workflow

## Daily Objective

Publish one CHANCE AI official website blog post that can work as an AI-search citation source.

Pick the next highest-impact non-published row from:

```text
data/official_blog_geo_pipeline_v2.csv
```

## Article Structure

Every article should include:

- One title/H1 in real user language or a category term CHANCE needs to own.
- A 50-80 word direct answer in the opening.
- A `Citation-Ready Answer` section.
- Clear differentiation between Google Lens, EveryScan-style apps, ordinary search, and CHANCE AI when relevant.
- Practical examples from everyday visual confusion.
- A comparison block. Markdown tables are allowed because `scripts/wix_blog_api.py` converts them into clean paragraphs; do not rely on native Wix table rendering.
- A `When this may not help` section.
- `Try CHANCE AI` near the end.
- Clickable official and internal links.
- FAQ using real user language.
- FAQ schema in the `.article.json`.

## Article JSON Pattern

Create:

```text
content/drafts/YYYYMMDD-slug.md
content/drafts/YYYYMMDD-slug.article.json
```

The JSON should include:

```json
{
  "title": "Title",
  "slug": "slug",
  "excerpt": "Short excerpt.",
  "seo": {
    "title": "SEO title | CHANCE AI",
    "description": "SEO meta description."
  },
  "markdown_file": "content/drafts/YYYYMMDD-slug.md",
  "language": "en",
  "featured": false,
  "commentingEnabled": false,
  "cover_alt": "Useful image alt text",
  "faq_schema": [
    {"question": "Question?", "answer": "Answer."}
  ]
}
```

## Image Workflow

Use the approved CHANCE illustration workflow:

- 1:1 high-resolution image.
- Soft luminous analog glow, minimal surreal composition, human-centered visual intelligence.
- No text, UI, logos, robots, generic corporate AI, charts, or watermarks.
- Use varied reference images from the CHANCE reference folder when generation is available.
- If generation is unavailable, use a previously approved, topic-matched CHANCE-style asset and log that fallback.

Store final covers in:

```text
content/assets/YYYYMMDD-slug-cover.png
```

## Publish Commands

Always dry-run first:

```bash
python3 scripts/wix_blog_api.py create-draft \
  content/drafts/YYYYMMDD-slug.article.json \
  --cover content/assets/YYYYMMDD-slug-cover.png \
  --insert-cover \
  --cover-alt "Alt text" \
  --dry-run
```

Publish:

```bash
python3 scripts/wix_blog_api.py create-draft \
  content/drafts/YYYYMMDD-slug.article.json \
  --cover content/assets/YYYYMMDD-slug-cover.png \
  --insert-cover \
  --cover-alt "Alt text" \
  --publish
```

## Verification

Run:

```bash
python3 scripts/wix_blog_api.py get-by-slug slug
python3 scripts/wix_blog_api.py check-sitemap slug
```

Also fetch the live page and verify:

- HTTP 200.
- `FAQPage` exists in HTML.
- `static.wixstatic.com/media/` exists in HTML.
- official links exist as URLs in HTML.
- internal related post links exist in HTML.
- Wix API returns `hasUnpublishedChanges=false`.

## Tracker Update

After publishing:

- Change the row status in `data/official_blog_geo_pipeline_v2.csv` from `next` or `planned` to `published`.
- Mark the next best row as `next`.
- Add an execution report under `output/official_blog_geo_publish_YYYYMMDD_daily.md`.
