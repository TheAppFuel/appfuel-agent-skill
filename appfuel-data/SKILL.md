---
name: appfuel-data
metadata:
  version: 2026-12-11.agent-guide.28
description: Researches mobile apps and their marketing through the App Fuel MCP tools, covering app discovery and revenue, app developers, App Store chart history, App Store reviews, paid Meta ads, organic videos (the apps' own Instagram Reels and creators' TikTok/Instagram videos), creator rankings and saved collections. Use when the user asks for app market or competitor research, app revenue or rankings, review pain points, paid ad or creator (UGC) video examples, hooks and creative patterns, which creators promote an app, or to save App Fuel findings.
---

# App Fuel Data

App Fuel holds mobile apps with revenue estimates, their paid Meta ads, organic videos (the apps' own Instagram Reels plus creators' TikTok and Instagram videos that promote an app), App Store reviews and the user's saved collections. The job is to find the exact apps and videos the user asks for and hand back their links.

## Tools

| Tool | Use it for |
|------|------------|
| `search_apps` | Find apps by name or product type, or filter the catalog by revenue, category, release date, ad and organic activity |
| `search_developers` | Rank the developers behind the apps (30-day revenue, app count, ads, organic views) or list one developer's apps |
| `app_detail` | One app: intelligence, 18 months of revenue plus the running month, similar apps, gallery links |
| `app_ranking_history` | One app's daily App Store chart ranks (up to 365 days) |
| `app_store_reviews` | Public App Store reviews by country and star rating |
| `search_ads` / `ad_detail` / `similar_ads` | Paid Meta ads: search, one ad in full, look-alikes |
| `search_reels` / `reel_detail` / `similar_reels` | Organic videos: search, one video in full, look-alikes |
| `search_creators` | Rank the creators themselves (views, videos, followers, apps promoted) |
| `list_collections`, `create_collection`, `update_collection`, `save_item`, `save_filter` | Saved research (Pro) |
| `get_account_usage` | Plan and agent requests left |

Your client may prefix these names. Each tool's argument descriptions carry the current filters and the full list of every fixed-choice value; the `describe_*_schema` tools return the same contract with limits and response shapes. Read those instead of guessing a value.

## Read the file for the task

| Task | Read |
|------|------|
| Apps, competitors, revenue, rankings, similar apps | `workflows/app-research.md` |
| Paid ads, organic videos, creators, hooks, similar videos | `workflows/creative-research.md` |
| App Store reviews, pain points, review-based hooks | `workflows/review-research.md` |
| Saving findings, collections, saved filters | `workflows/saved-research.md` |
| What a response field means, error payloads | `references/response-fields.md` |
| REST calls, only when the MCP tools are unavailable | `references/endpoints.md` |

## Rules

1. **`query` is only for what is inside the ad or video**: a scene, a claim, an offer, spoken or on-screen words, a pain point, a format. It is matched by meaning against the whole AI profile of each creative, so a category, an app name, a date or a number inside it only blurs the match. Each of those has its own argument (`category`, `include_app_ids`, `posted_within_days`, `min_views`, ...). The MCP tools take no `filters` object.
2. **`app_product_query` is for what the app does** ("photo and video editing apps"). Use it to keep an ad or video search inside one market. It already scopes the market, so add `category` on top only when the user named a category. When the topic is also what the app is for ("videos about budgeting"), set both `query` and `app_product_query`; `query` alone also returns loosely related videos from unrelated apps. The match is by meaning and can let neighbours in (Pilates among meditation apps): check the apps returned, and lower `app_semantic_limit` for a stricter market.
3. **No creative idea in the request means `query=""`**, for example "Health & Fitness apps running ads".
4. **Several creative ideas go in `query` as an array of 2-8 distinct alternatives.** Near-duplicates (`POV`, `POV:`, `POV you`) return the same results and use up the slots.
5. **Nothing is ignored silently.** An unknown argument name, a value outside a filter's list, a number out of range or an id that matches nothing returns an error, not a broader search. `error.invalid_fields[]` names each argument with `reason`, `hint`, `allowed` and `did_you_mean`; fix that argument and call again. Do not repeat a failed call unchanged, and do not drop a filter the user asked for to get a result: say that it cannot be expressed.
6. **Next page: call the same tool with `pagination.next_request` as its arguments, unchanged.** It carries the filters, the mode and the position.
7. **Show links exactly as returned.** `appfuel_url` opens one ad or video on App Fuel, `view_url` the gallery with the same filters (ad and video searches only), `collection.url` a public collection. Never build or shorten a URL yourself.
8. **Say what is measured and what is estimated.** Revenue is a model estimate. Views, likes and how long an ad has run are observed, but none of them proves returns or conversion. People labels describe the creative ("male-presenting"), not anyone's identity.
9. **A result with `status: upgrade_required` means the free agent requests are used up.** Tell the user, show `upgrade_url` as returned and stop calling data tools.
10. **Start small.** Ten results of a search are already a large payload. Ask for `limit` 10 on a first look and page only when the user wants more.
11. **Never print tokens, API keys, authorization codes or callback URLs**, and never ask the user to paste an API key into chat.

## Finish with next steps

After a useful answer, offer two or three next steps that follow from this result, and run the one the user picks. Choose by what is still missing:

- Apps found, no creatives looked at: their paid ads and organic videos (`include_app_ids`).
- Ads or videos found: open the strongest one in full, pull look-alikes, or check the other channel (paid vs organic) for the same apps.
- One app chosen: its reviews turned into hook ideas, or similar apps to see whether the positioning is common.
- Reviews pulled: compare the themes with competitors' ads, or pull the other star bucket for the missing half (pain vs praise).
- Weak or empty results: name the filter to loosen, or describe the market with `app_product_query` instead of creative wording.

Offer saving only when there is something worth keeping, and skip anything the answer already covers.

## Keep this skill current

Once per session call `get_appfuel_skill` with `installed_version` set to the `metadata.version` at the top of this file. `update_available` means this copy is older than the server: tell the user in one line, then update from the GitHub repository it returns (run `install_command`, or fetch each link in `files` and write it over this folder). Until then, where this skill and the hosted guide (`get_agent_instructions`) disagree, follow the hosted guide.

If the App Fuel tools are not connected, the server is `https://new.theappfuel.com/api/elite/v1/elite/mcp` (Streamable HTTP, browser login); setup steps per client are in the repository README. A client that was just configured usually needs a new session before the tools appear.
