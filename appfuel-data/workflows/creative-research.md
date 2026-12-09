# Creative Research Workflow

Use this workflow for paid ads, organic Reels, creator (UGC) videos from TikTok and Instagram, creators, hooks, creative patterns, examples, similar ads or videos, and visual App Fuel galleries.

All request examples are MCP tool arguments: every filter is its own argument. There is no `filters` object.

## Query Rule

`query` searches the whole AI creative/content profile inside ads or reels. It is not a hook-only or field-specific embedding search.

Put only creative-content ideas in `query`, such as:

- scene or visual moment
- claim or offer
- product UI moment
- spoken transcript, caption, OCR, or hook-like wording
- pain point or desired outcome
- creator mechanic or reel format

Put structured constraints in their own arguments:

- category
- active/running status
- app ids
- app product concept
- account type
- media type
- hook type label
- people labels
- video duration
- dates
- app revenue
- grouping
- sorting
- pagination

If the user asks for a category/status list without a creative idea, use `query=""`.

## App-Level Semantic Matching

Use `app_product_query` for the app/product market, not `query`.

Correct for "find active ads with travel features from photo and video editing apps":

```json
{
  "query": "travel features",
  "app_product_query": "photo and video editing apps",
  "active_status": "active",
  "group_by_app": true,
  "limit": 20
}
```

Correct for "Health & Fitness apps running ads":

```json
{
  "query": "",
  "category": "HEALTH_AND_FITNESS",
  "active_status": "active",
  "group_by_app": true,
  "limit": 20
}
```

## Multi-Query

Use a string array only for semantically distinct alternatives:

```json
{
  "query": ["dog training tip", "dog walking routine", "puppy care app demo"],
  "category": "LIFESTYLE",
  "active_status": "active",
  "media_type": "video",
  "group_by_app": true,
  "limit": 20
}
```

Do not expand one phrase into tiny variants such as `POV`, `POV:`, `POV you`, and `POV you're`.

## Paid Ads

- Use `search_ads` for paid creative research.
- Read each result's `overview` before calling detail. It usually contains hook, hook type/source, main claim, value proposition, pain points, target personas, offer, strategy summary, ad description, and structure.
- Use `ad_detail` when the user selects one ad or asks for deeper single-ad analysis.
- Use `similar_ads` when the user asks for more examples like one ad.
- Pass the ad's `public_id` (`ad_...`) as `ad_id` to `ad_detail` and `similar_ads`, and as `item_key` to `save_item`. Use another returned identifier only when no public id exists.
- Sorts: `relevance` (default with a query), `recent` (newest first, default without), `oldest`, `longest_running`, `revenue`, `radar`.
- Timing: `recency` (`last_7_days`, `last_14_days`, `last_30_days`, `last_90_days`, `older_than_90_days`) is when the creative first ran on Meta; `min_run_days` / `max_run_days` is how long it has run. Long-running is a longevity signal, not proof of returns.
- Label filters have fixed lists, shown in full in each argument's description: `hook_type` (35 labels such as `pain_point_callout`, `question`, `curiosity_gap`, `transformation_promise`), `creative_format` (`ugc_style`, `app_demo_style`, `screen_recording_style`, `static_graphic`, ...), `people_role` (`creator`, `actor`, `customer`, `presenter`, `expert`, ...), `people_gender` (`female`, `male`, `mixed_group`, `unclear`), `people_age_range` (`18_24`, `25_34`, ...), `production_quality`, `cut_speed`, `pain_intensity`. A value outside the list is refused with the allowed values; do not guess labels.
- `include_stats=true` adds `stats` over every matching ad (who advertises most, formats, hooks, run lengths): use it for market-share questions instead of paging.
- `min_app_revenue` / `max_app_revenue` use the app's latest complete month of estimated revenue (USD).

## Organic Videos (Reels And Creator Videos)

- Use `search_reels` for organic research.
- `account`: `all` (default) = the apps' own accounts and creators merged; `app` = the apps' own accounts only (their Instagram reels and their own TikTok accounts); `creator` = creators promoting apps only.
- Creator-video filters (they leave the apps' own Instagram reels out, since those carry no such labels): `creator_country` (US, GB, ...), `ai_visuals` (none, partial, heavy), `standout`, `creator_handle` (more videos from an account: the result's `creator.handle`), `min_creator_followers`.
- Labels every source carries, each with a fixed list in its argument description: `creator_mode` (talking_head, screen_recording, hands_only, faceless, ...), `hook_type`, `ui_context`, `dominant_emotion`, `people_gender`, `people_age_range`, `language`. A value outside the list is refused with the allowed values.
- `platform`: `instagram` keeps the apps' own Instagram reels next to Instagram creators; `tiktok` returns TikTok videos only (creators, or with `account=app` the apps' own TikTok accounts).
- `account_type` (app_account, company_account, influencer_creator) labels the apps' own Instagram accounts and limits the search to those reels.
- Engagement and time: `min_views` / `max_views` (a band such as 10k-100k), `min_likes`, `min_comments`, `posted_within_days` (7 = the last week; the server counts the days), or exact `date_start` / `date_end` as `YYYY-MM-DD` (relative phrases are refused). "Latest" = `sort=recent` (sorts: `relevance`, `recent`, `views`, `likes`, `comments`, `revenue`). Total views per app: `min_app_views` / `max_app_views` over the same date range ("apps with 1M+ organic views this month" = `min_app_views=1000000`, `posted_within_days=30`). Duration: `min_video_duration_seconds` / `max_video_duration_seconds` (0-1800).
- Use engagement filters, dates, duration, app revenue, app ids, and category as typed constraints; put the creative idea in `query`.
- Each result says `source` (`app_reel` = the app's own Instagram reel, `app_video` = the app's own account on UGC Radar, usually its TikTok, `creator_video` = a creator promoting the app), `platform`, and carries `appfuel_url` (opens that video on App Fuel), `organic.permalink` (the original post) and `creative.video_url`. UGC Radar videos add a `creator` block (handle, followers, country, ai_visuals, standout, format, target_market); how the creator appears is `creator_mode` in `evidence`, for every source. Every source carries the same `evidence` block (description, transcript, on-screen text, hook, strategy summary, labels; null only for a creator video not analysed yet), and `creative.video_url` is a signed MP4 link the agent can download and watch.
- Example, "the latest reels about video editing with more than 10k views from the last 7 days": `search_reels` with `query="video editing"`, `min_views=10000`, `posted_within_days=7`, `sort="recent"`, `group_by_app=false`.
- Use `reel_detail` for one video's full transcript, on-screen text and description (search results truncate them), and `similar_reels` for look-alikes across both kinds of account. Both take `public_id` (`reel_...`, or `ugc-<n>` for a creator video).
- For "find me the video that ...", use `group_by_app=false` for one ranked list. For "which creators promote app X", use `account=creator` with `include_app_ids`. `app_detail` returns the app's own TikTok handle (`social.tiktok_username`) and `view_urls.creator_videos`.
- Prefer `public_id` (`reel_...` or `ugc-<n>`) for save-item.
- `include_stats=true` adds `stats` over every matching video (views, apps, creators, platform split): use it for "which apps get the most organic views" instead of paging.

## Creators

- Use `search_creators` to rank the creators themselves: `sort` = `views` (default), `videos`, `followers`, `recent`, `apps`, or `relevance` with a `query`.
- Narrow with `app_product_query`, `include_app_ids`, `category`, `platform`, `creator_country`, `min_creator_followers`, `language`, `posted_within_days`, `min_views`, `min_total_views`.
- Each creator comes with totals over the matching videos, the apps they promote and their top videos. `creator_handle` returns one creator's profile; `more_videos` in a result is a ready `search_reels` call for all their videos.

## Pagination

Flat search pages return up to 50 paid creatives or organic videos. Grouped app pages return up to 20 apps, with up to 24 ads or videos per app.

When `pagination.has_more=true`, call the same tool again with `pagination.next_request` as its arguments, exactly as returned: it is the complete next call (same filters, same flat or grouped mode, the position moved on, and a `cursor` when a page mixes the apps' own accounts and creators). To inspect more than 24 examples from one selected app, make a follow-up flat request with `include_app_ids`, `group_by_app=false`, and `offset` pagination.

## When A Call Is Refused

The error names the argument: `error.invalid_fields[]` has `field`, `reason` (`unknown_argument`, `invalid_value`, `required`, `not_found`), the `value` sent, a `hint`, and for fixed lists `allowed` plus `did_you_mean`. Fix that argument and call again; `error.retryable` is true only for temporary failures.

## Output

Lead with the count and `view_url` when present. Summarize strongest examples or patterns with evidence from result `overview`, `creative`, `ad`, `organic`, and `evidence` fields. Describe people labels as creative-content labels, such as "male-presenting creative label"; do not imply identity recognition.
