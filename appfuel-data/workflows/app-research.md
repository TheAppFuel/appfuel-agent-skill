# App Research Workflow

Use this workflow for app discovery, competitor discovery, revenue-banded markets, app detail, rankings, and similar apps.

## Tool Choice

- Use `search_apps` for app discovery by name, category, audience, job-to-be-done, competitor set, product concept, or app description.
- Use `app_product_query` when the user describes what kind of app they want, such as `photo and video editing apps` or `fasting tracker for women`; use `query` for an app name.
- `search_apps` has two modes. A plain search (only `query` / `app_product_query`, optionally `ad_presence` / `organic_presence`) matches every app App Fuel knows. Any other filter, a sort other than `relevance`, or no query at all reads the App Radar catalog: iOS App Store apps, games excluded, with `revenue_30d`, `revenue_trend`, `top_market`, `chart_rank`, `running_ads` and `pagination.total` in each result.
- Catalog filters: `category`, `min_app_revenue` / `max_app_revenue`, `app_release_start` / `app_release_end`, `min_ads_30d` / `max_ads_30d`, `min_organic_views_30d` / `max_organic_views_30d`, `revenue_trend` (up, flat, down), `top_market`, `breakouts_only`. Sorts: `relevance`, `revenue`, `ads_30d`, `organic_views_30d`, `newest`, `trending`.
- `ad_presence=running_ads` keeps apps advertising right now; `organic_presence=has_reels` apps with organic videos.
- Use `app_ranking_history` for chart momentum ("how did it climb", "when did it enter the top 50"): daily ranks per chart with latest, best and worst rank and the 7/30/90-day change.
- Use `app_detail` after an app is selected, or when the user asks for revenue, app intelligence, similar apps, or gallery entry points. `revenue_series` holds complete months; `current_revenue` has the running month, the last 30 and 7 days.
- Set `include_rankings=true` only when the user asks for rankings. Keep `rankings_limit` modest unless the user asks for a larger ranking sample.
- Use `describe_apps_schema` when unsure about current fields, filters, or limits.

## Revenue And Market Filters

For requests such as "apps doing 20k a month and running ads":

- Use `min_app_revenue` and `max_app_revenue`. In `search_apps` they mean estimated revenue over the last 30 days; in `search_ads`, `search_reels` and `search_creators` they mean the app's latest complete month.
- For "around 20k", start with `min_app_revenue=15000` and `max_app_revenue=30000`.
- For "20k+", use `min_app_revenue=20000`.
- For smaller-app research, add an upper bound so results do not drift toward category leaders.

Do not inspect local config files or credentials to discover hidden API options. Use schema tools and documented filters.

## App-To-Creative Drilldown

When app search identifies interesting apps:

1. Use `app_detail` on selected apps for context, revenue, similar apps, and gallery URLs.
2. Use `search_ads` with `include_app_ids` to inspect paid ads for selected apps.
3. Use `search_reels` with `include_app_ids` to inspect organic content for selected apps.
4. Use `app_store_reviews` when user language, pain points, objections, or praise evidence is needed.

Keep app ids out of creative `query`; use `include_app_ids`, `exclude_app_ids`, or `app_product_query`.

## Output

Lead with the scope and result count. Include the filters used, especially country/category/revenue/status constraints. Prefer compact tables for app comparisons and short evidence-backed takeaways.

Useful next actions often include:

- inspect ads or reels for the top apps
- pull reviews for selected apps
- save selected apps to a collection
