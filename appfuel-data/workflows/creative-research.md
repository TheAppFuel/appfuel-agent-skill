# Creative Research

Paid ads, organic videos, creators, hooks and look-alikes. Examples are MCP tool arguments: every filter is its own argument.

## Contents

- Splitting a request into arguments
- Paid ads (`search_ads`)
- Organic videos (`search_reels`)
- Creators (`search_creators`)
- Page sizes and going deeper
- Writing the answer

## Splitting a request into arguments

The creative idea goes in `query`, the market in `app_product_query`, everything else in its own argument.

"Active ads with travel features from photo and video editing apps":

```json
{
  "query": "travel features",
  "app_product_query": "photo and video editing apps",
  "active_status": "active",
  "group_by_app": true,
  "limit": 20
}
```

"Health & Fitness apps running ads" (no creative idea, so an empty query):

```json
{
  "query": "",
  "category": "HEALTH_AND_FITNESS",
  "active_status": "active",
  "group_by_app": true,
  "limit": 20
}
```

Several ideas at once, each a different concept:

```json
{
  "query": ["dog training tip", "dog walking routine", "puppy care app demo"],
  "category": "LIFESTYLE",
  "media_type": "video",
  "group_by_app": true,
  "limit": 20
}
```

`group_by_app=true` answers "which apps do this" (apps with their examples). `group_by_app=false` answers "show me ads that ..." or "find the video that ..." (one ranked list).

A page does not say how many matches exist in total. When the user needs a count or a ranking of apps ("how many", "who does this most", "the top app"), add `include_stats=true`: `stats` covers every match.

A sort other than `relevance` orders every match by that field, so with a query the first results can be only loosely on topic. For "the latest videos about X", scope the market as well (`app_product_query`), then read the results and leave out the ones that miss.

## Paid ads (`search_ads`)

| The user wants | Argument |
|----------------|----------|
| Ads running now | `active_status="active"` |
| Video or image ads | `media_type` |
| New creatives | `recency`: `last_7_days`, `last_14_days`, `last_30_days`, `last_90_days`, `older_than_90_days`. It is when the creative first ran on Meta; the exact start date is not exposed |
| Long-running ads | `min_run_days` / `max_run_days`, or `sort="longest_running"` |
| A hook, format or kind of person | `hook_type`, `creative_format`, `people_role`, `people_gender`, `people_age_range`, `production_quality`, `cut_speed`, `pain_intensity` |
| Apps of a certain size | `min_app_revenue` / `max_app_revenue`: the app's latest complete month, estimated, USD |
| Only, or without, certain apps | `include_app_ids` / `exclude_app_ids`, with ids from `search_apps` |
| Who advertises most, which formats or hooks dominate | `include_stats=true`: `stats` covers every match, so there is no need to page |

- The label filters take fixed lists, shown in full in each argument's description. A value outside the list is refused, so pick from the list.
- `hook_type` is a label filter. To search hook wording, put the wording in `query`.
- The default sort is `relevance` with a query and `recent` without one.
- Each result's `overview` already holds the hook, main claim, value proposition, pain points, personas, offer and structure. Read it before spending a call on `ad_detail`.
- An ad's `public_id` (`ad_...`) is its id everywhere: `ad_id` for `ad_detail` and `similar_ads`, `item_key` for `save_item`.

## Organic videos (`search_reels`)

Results mix three sources, named in each result's `source`: `app_reel` (the app's own Instagram reel), `app_video` (the app's own account elsewhere, usually TikTok) and `creator_video` (a creator promoting the app).

| The user wants | Argument |
|----------------|----------|
| Creators only, or the apps' own accounts only | `account="creator"` or `account="app"` (default `all`) |
| One platform | `platform="tiktok"` or `"instagram"` |
| The creator videos for app X | `account="creator"` with `include_app_ids`. To rank the creators themselves, use `search_creators` |
| More from one creator | `creator_handle`, from a result's `creator.handle` |
| Creator country, size, AI visuals | `creator_country`, `min_creator_followers`, `ai_visuals`, `standout` |
| How the video is made | `creator_mode` (talking head, screen recording, faceless, ...), `hook_type`, `ui_context`, `dominant_emotion`, `people_gender`, `people_age_range`, `language` |
| A views band, or minimum engagement | `min_views` / `max_views`, `min_likes`, `min_comments` |
| "From the last week" | `posted_within_days=7`; the server counts the days |
| Exact dates | `date_start` / `date_end` as `YYYY-MM-DD`; phrases such as "last month" are refused |
| "Latest" | `sort="recent"` |
| Apps with 1M+ organic views this month | `min_app_views=1000000` with `posted_within_days=30` (total views per app over the date range) |
| Video length | `min_video_duration_seconds` / `max_video_duration_seconds` |

- The creator filters (`creator_country`, `ai_visuals`, `standout`, `creator_handle`, `min_creator_followers`) leave the apps' own Instagram reels out, because those carry no such labels. `account_type` does the opposite: it keeps only the apps' own Instagram accounts.
- A label filter keeps only videos that carry that label. Many creator videos have no `hook_type` or `ui_context` yet, so these filters can drop most of them; say so when a filtered result is thin.
- Every result has `appfuel_url`, `organic.permalink` (the original post) and `creative.video_url`, a signed MP4 link you can download and watch when the text evidence is not enough.
- `evidence` (description, transcript, on-screen text, hook, labels) has the same shape for every source; single labels inside it can be null.
- Search results shorten transcripts and on-screen text. `reel_detail` returns them in full; `similar_reels` finds look-alikes across all three sources. Both take the video's `public_id` (`reel_...`, or `ugc-<n>` for a creator video) as `reel_id`; it is also the `item_key` for `save_item`.
- `include_stats=true` adds totals over every match (views, apps, creators, platform split): use it for "which apps get the most organic views".

"The latest videos about video editing with more than 10k views from the last 7 days":

```json
{
  "query": "video editing",
  "min_views": 10000,
  "posted_within_days": 7,
  "sort": "recent",
  "group_by_app": false
}
```

## Creators (`search_creators`)

Ranks the creators themselves. `sort`: `views` (default), `videos`, `followers`, `recent`, `apps`, or `relevance` with a `query`. Narrow with `app_product_query`, `include_app_ids`, `category`, `platform`, `creator_country`, `min_creator_followers`, `language`, `posted_within_days`, `min_views`, `min_total_views`.

Each creator comes with totals over the matching videos, the apps they promote and their top videos. The totals follow the filters you send: carry over the date range and platform of the search you are following up, or the numbers are all-time. `search_creators` returns no `view_url`. `creator_handle` returns one creator's profile, and `more_videos` in a result is a ready `search_reels` call for all of that creator's videos.

## Page sizes and going deeper

A flat page holds up to 50 ads or videos. A grouped page holds up to 20 apps with up to 24 examples each. To see more than 24 from one app, search again with `include_app_ids` for that app, `group_by_app=false` and `offset`.

## Writing the answer

Lead with what was searched and `view_url`, and with the total when you asked for `stats`. Back each pattern with evidence from the results (`overview`, `evidence`, `organic`), and give each example its `appfuel_url`.
