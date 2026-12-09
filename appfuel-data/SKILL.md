---
name: appfuel-data
metadata:
  version: 2026-12-09.agent-guide.25
description: Use App Fuel enriched app, App Store review, paid ad, organic video (the apps' own Instagram Reels and creators' TikTok/Instagram videos), and saved collection intelligence through the App Fuel MCP tools. Trigger when a user asks for app market research, app discovery, competitor lists, app revenue or chart rank history, review pain points, paid ad examples, organic or creator (UGC) video examples, creator rankings, creative patterns, hook research, revenue-filtered app research, or saved App Fuel research collections.
---

# App Fuel Data

Use App Fuel for app discovery, competitor research, public App Store reviews, paid ad intelligence, organic video intelligence (the apps' own Instagram Reels plus creators' TikTok and Instagram videos that promote an app), and saved research collections. The job is to find the exact videos and apps the user asks for and hand back their links.

## Load Only What You Need

This skill uses progressive disclosure. Read the focused file that matches the request:

| User intent | Read |
|-------------|------|
| Find apps, competitors, app revenue, rankings, rank history, or similar apps | `workflows/app-research.md` |
| Find paid ads, organic reels, creator (UGC) videos, creators, creative examples, hooks, formats, or similar videos | `workflows/creative-research.md` |
| Mine App Store reviews for pain points, praise, objections, or hook evidence | `workflows/review-research.md` |
| Save findings, create collections, or organize research | `workflows/saved-research.md` |
| Decide what to suggest after completing a research task | `workflows/completion-followups.md` |
| Need the REST endpoints (only when MCP is unavailable) | `references/endpoints.md` |
| Need returned field names or error payloads | `references/response-fields.md` |

Prefer live schema tools when MCP is connected: `describe_agent_schema`, `describe_ads_schema`, `describe_reels_schema`, `describe_apps_schema`, `describe_app_reviews_schema`, and `describe_collections_schema`. Call `get_agent_instructions` when the installed skill may be stale or tool behavior disagrees with local docs. If the hosted guide disagrees with this file, follow the hosted guide.

## Keep This Skill Current

Once per session, when MCP is connected, call `get_appfuel_skill` with `installed_version` set to the `metadata.version` at the top of this file. `status: current` means nothing to do. `status: update_available` means this copy is older than the server: tell the user in one line, then update from the GitHub repository it returns: run the returned `install_command`, or fetch every link in `files` and write it over this folder (same relative paths). Until it is updated, follow the hosted guide where the two disagree.

## Tools

| Tool | Use it for |
|------|------------|
| `search_apps` | Find apps by name or product type, or filter the catalog by revenue, category, release date, ad and organic activity |
| `app_detail` | One app: intelligence, 18 months of revenue plus the running month, similar apps, gallery links |
| `app_ranking_history` | One app's daily App Store chart ranks (up to 365 days) |
| `app_store_reviews` | Public App Store reviews by country and star rating |
| `search_ads` / `ad_detail` / `similar_ads` | Paid Meta ads: search, one ad in full, look-alikes |
| `search_reels` / `reel_detail` / `similar_reels` | Organic videos (apps' own accounts and creators): search, one video in full, look-alikes |
| `search_creators` | Rank the creators themselves (views, videos, followers, apps promoted) |
| `list_collections`, `create_collection`, `update_collection`, `save_item`, `save_filter` | Saved research (Pro) |
| `get_account_usage` | Plan and agent requests left |

## Core Rules

1. Use MCP tools when available. Use the REST API only when MCP is unavailable and the user has configured an App Fuel API key outside chat.
2. Never print OAuth tokens, API keys, authorization codes, callback URLs, or refresh tokens.
3. Use `query` only for the creative/content idea inside an ad or reel: scenes, claims, offers, captions, transcripts, OCR text, visible UI, pain points, creator mechanics, product moments, or hook-like wording.
4. Keep category, app ids, active status, media type, revenue, dates, duration, people labels, hook labels, grouping, sorting, and pagination in their own arguments, not in `query`. Every filter is its own tool argument (`category`, `min_views`, `sort`, ...); the MCP tools have no `filters` object. Lists take an array or a comma-separated string.
5. Use `app_product_query` for app-level semantic matching, such as `photo and video editing apps`; it searches the full app intelligence/profile, not a hook or positioning-only field.
6. If the user only asks for an app/category/status list and gives no creative-content constraint, pass `query=""`.
7. For several creative concepts, send `query` as 2-8 semantically distinct alternatives. Do not create tiny spelling, punctuation, casing, singular/plural, contraction, or filler-word variants.
8. Return links verbatim: `appfuel_url` opens one specific video or ad on App Fuel, `view_url` the gallery with the same filters, `collection.url` a public collection. Never invent URLs.
9. Treat App Fuel metrics, revenue, ads, reviews, and AI labels as signals unless the response explicitly says otherwise.
10. Nothing is ignored silently. An unknown argument name, a value outside a filter's list, a number out of range or an id that matches nothing returns an error, not a broader search. Read `error.invalid_fields[]` (`field`, `reason`, `value`, `hint`, `allowed`, `did_you_mean`) and `error.guidance`, fix that argument and call again. Never repeat a failed call unchanged, and never drop a filter the user asked for just to get a result: say so when a filter cannot be expressed.
11. For the next page, call the same tool with `pagination.next_request` as its arguments, exactly as returned.
12. Finish useful research by suggesting 2-3 adaptive next actions based on the user's goal, evidence already gathered, missing evidence, and available App Fuel capabilities; read `workflows/completion-followups.md` for the decision pattern.

## Hosted MCP Setup

Use the hosted Streamable HTTP MCP server:

```text
https://new.theappfuel.com/api/elite/v1/elite/mcp
```

Install or update this skill:

```bash
npx -y skills add TheAppFuel/appfuel-agent-skill
```

Codex:

```bash
npx -y skills add TheAppFuel/appfuel-agent-skill
codex mcp add appfuel-data --url 'https://new.theappfuel.com/api/elite/v1/elite/mcp'
codex mcp login appfuel-data
```

Claude Code:

```bash
npx -y skills add TheAppFuel/appfuel-agent-skill
claude mcp add --transport http appfuel-data 'https://new.theappfuel.com/api/elite/v1/elite/mcp' --scope user
claude mcp login appfuel-data
```

Cursor:

```json
{
  "mcpServers": {
    "appfuel-data": {
      "url": "https://new.theappfuel.com/api/elite/v1/elite/mcp"
    }
  }
}
```

Other MCP clients: configure a remote Streamable HTTP MCP server named `appfuel-data` at the hosted MCP URL above, then use the client OAuth/browser-login flow if supported. There is no single JSON shape that works for every MCP client.

If MCP tools do not reload in the current session after setup, ask the user to open a new session or restart/refresh the MCP client.
