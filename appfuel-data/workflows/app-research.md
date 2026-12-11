# App Research

App discovery, competitors, revenue bands, chart history and similar apps.

## `search_apps` has two modes

- **Plain search**: only `query` (an app name) or `app_product_query` (what the app does, such as `fasting tracker for women`), optionally with `ad_presence` / `organic_presence`. It matches every app App Fuel knows.
- **Catalog search**: any other filter, a sort other than `relevance`, or no query at all. It reads the App Radar catalog (iOS App Store apps, games excluded) and each result adds `revenue_30d`, `revenue_trend`, `top_market`, `chart_rank` and `running_ads`, with `pagination.total`.

So an app missing from a filtered search may still exist: search it by name without filters.

Catalog filters: `category`, `min_app_revenue` / `max_app_revenue`, `app_release_start` / `app_release_end`, `min_ads_30d` / `max_ads_30d`, `min_organic_views_30d` / `max_organic_views_30d`, `revenue_trend` (up, flat, down), `top_market`, `breakouts_only`. Sorts: `relevance`, `revenue`, `ads_30d`, `organic_views_30d`, `newest`, `trending`.

`ad_presence="running_ads"` keeps apps advertising right now; `organic_presence="has_reels"` keeps apps with organic videos.

## Revenue bands

`min_app_revenue` / `max_app_revenue` mean estimated revenue over the last 30 days in `search_apps`, and the app's latest complete month in `search_ads`, `search_reels` and `search_creators`.

- "Around 20k a month": `min_app_revenue=15000`, `max_app_revenue=30000`.
- "20k+": `min_app_revenue=20000`.
- For small-app research always set an upper bound, otherwise the results drift toward the category leaders.

## One app

- `app_detail`: intelligence, similar apps and gallery links. `revenue_series` holds complete months; `current_revenue` has the running month and the last 30 and 7 days. Set `include_rankings=true` only when the user asks for rankings.
- `app_ranking_history`: chart momentum ("how did it climb", "when did it enter the top 50"). Daily ranks per chart with the latest, best and worst rank and the 7/30/90-day change.

## Developers (`search_developers`)

Ranks the developers (App Store sellers) instead of the apps: "the biggest developers in health", "solo developers making 50k+", "studios growing on organic without ads", "what else does this developer make".

- Figures add up the developer's apps over the last 30 days: `revenue_30d`, `ads_30d`, `organic_views_30d`. `apps` counts every App Store app (games included); `radar_apps` is how many of them the figures cover.
- Filters: `query` (part of the developer's or an app's name), `category` (the developer's main category), `top_market`, `min_revenue_30d` / `max_revenue_30d`, `min_apps` / `max_apps` (`max_apps=1` for single-app developers), `min_ads_30d` / `max_ads_30d` (`max_ads_30d=0` = not advertising), `min_organic_views_30d` / `max_organic_views_30d`, `newest_app_release_start` / `newest_app_release_end`, `breakouts_only`. Sorts: `revenue`, `apps`, `ads_30d`, `organic_views_30d`, `newest`.
- One developer: `developer` takes the `seller` of a `search_apps` / `app_detail` result or the developer page address. Raise `apps_per_developer` (up to 20) to list the portfolio in `top_apps`.
- Show `developer_url` verbatim. Pass `top_apps` ids to `app_detail`, or to `search_ads` / `search_reels` through `include_app_ids`.
- Only developers with at least one iOS non-game app are listed.

## From apps to their creatives

1. `search_ads` with `include_app_ids` for their paid ads.
2. `search_reels` with `include_app_ids` for their organic videos.
3. `app_store_reviews` when the user's own words, pain points or praise are needed.

App ids go in `include_app_ids` / `exclude_app_ids`, never in `query`.

## Writing the answer

Lead with the scope and the result count, and state the filters used (category, revenue band, status). A compact table works best for comparing apps.

Use only the documented filters and the schema tools; do not look in local config files or credentials for other API options.
