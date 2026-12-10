# Response Fields

Where to find things in a response, and what the less obvious fields mean. Responses are compact objects made for agents, not database rows; a missing value can be `null`, an empty array or absent. The `describe_*_schema` tools return the full current shape.

## Contents

- Every search response
- Paid ad
- Organic video
- App
- App Store reviews
- Saved research
- Errors

## Every search response

| Field | Meaning |
|-------|---------|
| `results` | The page of ads, videos, apps or creators |
| `view_url` | The App Fuel gallery with the same filters, on ad and video searches; `null` when `return_view=false`. It can be long, because it lists the app ids |
| `summary` | One line on what was returned. It gives no total: use `stats` for that |
| `pagination` | Page position, and `next_request` when there is more: the arguments of the next call |
| `stats` | Totals over every match, not only this page; present with `include_stats=true` |
| `facets.apps` | The apps behind the matches |
| `query.normalized_filters` | The filters as the server applied them: check it when a result looks wrong |

## Paid ad

| Field | Meaning |
|-------|---------|
| `public_id` | `ad_...`. The id for `ad_detail`, `similar_ads` (as `ad_id`) and `save_item` (as `item_key`). `creative_key` is an older id, accepted when there is no `public_id` |
| `appfuel_url` | Opens this ad on App Fuel |
| `ad` | `is_active`, `media_type`, `recency` (`bucket` and `label`, no exact date), `last_seen_at`, `flight_days` (how long it has run), `variants_count` |
| `overview` | The quick read: hook text, type and source, main claim, value proposition, pain points, personas, offer, strategy summary, description, structure |
| `creative` | Title, body text, CTA, `thumbnail_url`, `media_url` |
| `evidence.text` | Spoken transcript, on-screen text (`ocr_text`), visual description, proof signals, awareness stage |
| `evidence.creative_ai` | Formats, production quality, cut speed, pain intensity, scene count, `radar_average` |
| `evidence.people` | Role, gender and age-range labels of the people shown. Labels of the creative, not identity |
| `app` | `id`, `name`, `category`, `latest_revenue` |

`ad_detail` adds `detail` (`app`, `ad`, `creative` with every media item, and `analysis` when `include_analysis=true`). `similar_ads` returns `similar_ads` (each with `similarity`) and `own_app_variants`.

## Organic video

| Field | Meaning |
|-------|---------|
| `public_id` | `reel_...`, or `ugc-<n>` for a creator video. The id for `reel_detail`, `similar_reels` (as `reel_id`) and `save_item` |
| `source` | `app_reel` (the app's own Instagram reel), `app_video` (the app's own account elsewhere, usually TikTok), `creator_video` (a creator promoting the app) |
| `platform` | `instagram` or `tiktok` |
| `appfuel_url` | Opens this video on App Fuel |
| `organic` | `username` (the posting account's handle on that video's platform), `permalink` (the original post), `posted_at`, `views`, `likes`, `comments`, `account_type` |
| `creative` | Caption, duration, music, `thumbnail_url`, and `video_url`: a signed MP4 link, valid for days, that can be downloaded and watched |
| `creator` | `handle`, `followers`, `country`, `ai_visuals`, `standout`, `format`, `target_market`. Null for the apps' own Instagram reels |
| `evidence` | Same shape for every source: `text` (description, transcript, on-screen text, strategy summary), `creative_ai` (hook, `creator_mode`, `ui_context`, cut speed, ending, mechanics), `people`. Single labels can be null |
| `similarity` | `score` and `same_app`, in `similar_reels` results |

## App

| Field | Meaning |
|-------|---------|
| `app.id` | The id for `app_detail`, `include_app_ids` and `save_item` |
| `app.latest_revenue`, `app.latest_revenue_month` | Estimated revenue of the latest complete month |
| `revenue_30d`, `revenue_trend`, `top_market`, `chart_rank`, `running_ads` | Catalog searches only |
| `app.match` | How well the app matched `app_product_query` (score and rank) |
| `app.intelligence` | One-liner, use cases, audiences, job to be done, why it is interesting or unique, novelty and incumbent scores |
| `app.social` | `instagram_username`, `tiktok_username`, `has_instagram_reels` |
| `revenue_series`, `current_revenue` | `app_detail`: complete months, and the running month plus the last 30 and 7 days |
| `latest_rankings` | `app_detail` with `include_rankings=true`: the latest chart snapshot, capped by `rankings_limit`. For history use `app_ranking_history` |
| `similar_apps`, `view_urls` | `app_detail`: similar apps, and gallery links for the app's ads, organic videos and creator videos |

## App Store reviews

- `app`: the app that was resolved (`store_id`, `name`, `developer_name`, `is_in_appfuel_library`). Check it when you searched by name.
- `request.resolution`: how the app was found.
- `metrics.returned_reviews`, `metrics.rating_distribution`.
- `countries[].reviews[]`: each with `date` (day or null), `rating` (1-5) and `text` (title and body merged).

## Saved research

- `collections`: id, name, `isPublic`, item count, and `url` for a public collection.
- `items`: the saved apps, ads and videos, with notes and tags.
- `filters`: the saved filters, with `surface` and `filters`.
- `kpis`: counts and the collection item limit.

## Errors

A refused call returns `error` (the same object is repeated under `detail`).

| Field | Meaning |
|-------|---------|
| `error.code` | For example `invalid_arguments`, `not_found`, `app_not_found`, `ad_not_found`, `ambiguous_app`, `app_reviews_limit_exceeded`, `app_reviews_country_limit_exceeded`, `app_reviews_rate_limited`, `app_reviews_unavailable`, `monthly_request_limit_exceeded` |
| `error.invalid_fields[]` | One item per argument to fix: `field`, `reason` (`unknown_argument`, `invalid_value`, `required`, `not_found`), the `value` sent, a `hint`, `allowed` (every accepted value of a fixed list) and `did_you_mean` |
| `error.valid_arguments` | The tool's argument names, when an unknown one was sent |
| `error.guidance` | What to do next |
| `error.retryable` | True only for temporary failures (rate limits, outages). Otherwise fix the arguments first |

Limit errors add `requested` and `limit`; monthly usage errors add `used`, `limit` and `resetAt`.

If the user needs data that no field here carries, say that App Fuel's agent tools do not return it, and offer `view_url` for a look in the product.
