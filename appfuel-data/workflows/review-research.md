# Review Research

Public App Store review text: low-star pain points, high-star praise, objections, missing features, and hooks built on them.

## Calling `app_store_reviews`

- `app`: `store:<store_id>` when the id is known. A name or an App Store URL also works, so check which app was resolved. A well-known name usually matches several apps and returns `ambiguous_app` with candidates: call again with the right candidate's store id.
- `countries`: two-letter App Store codes (`us`, `gb`, `de`), default `us`, up to 10. The country inside a URL only helps find the app.
- `reviews_per_country`: 1-500, default 500. A larger number is refused with `app_reviews_limit_exceeded`.
- `ratings`: `1`, `5`, `[1,2,3]` or `"1-3"`.

## What the sample is

Each country has a pool of its latest 500 reviews at most. Star filters apply inside that pool, so a star bucket can return fewer reviews than asked for, and older reviews never fill it. Describe the result as recent reviews, not all-time reviews.

Pools are reused for 14 days, including empty ones. `force_refresh=true` fetches again; use it only when newly posted reviews matter.

## From reviews to hooks

1. Pull low-star reviews for pains, objections, churn triggers and missing features, and high-star reviews for desired outcomes and proof language.
2. Group repeated wording into a few themes, each with its review evidence.
3. Check the themes against what competitors already say, with `search_ads` or `search_reels`.
4. Draft concepts: theme, review evidence, hook, body, CTA, format, first three seconds, confidence.

These are drafts for a person to approve. Thin review evidence lowers the confidence of a concept; it is not a reason to stop.

## Writing the answer

Give the review count, countries and star filter, then the strongest themes. Reviews are in `countries[].reviews[]` with `date`, `rating` and `text`. Paraphrase with short snippets instead of long quote dumps, and tie each recommendation to a theme.
