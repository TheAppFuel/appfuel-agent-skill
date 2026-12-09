# REST Endpoints

Only for when the MCP tools are unavailable. The REST API returns the same data with the same rules; the request shape differs in two ways:

- Search filters are nested in a `filters` object (on MCP every filter is its own argument).
- Grouping is `"group_by": "app"` or `""` (on MCP `group_by_app` true or false).

Base: `https://new.theappfuel.com/api/elite/v1/elite`

The current contract, with every filter and limit, is public: `GET /agent/openapi.json`, `GET /agent/schema` (and `/agent/schema/ads`, `/reels`, `/apps`, `/app-reviews`, `/collections`), `GET /agent/instructions.md`. Read those for anything not shown here.

## Authentication

Data endpoints need a bearer API key, which the user creates on the App Fuel MCP page and configures outside chat. Without it they answer `{"detail":"Agent authentication credentials were not provided."}`. Never ask for the key in chat or print it.

## Endpoints

All data endpoints are `POST` with a JSON body, except usage.

| Endpoint | MCP tool |
|----------|----------|
| `GET /agent/usage` | `get_account_usage` |
| `/agent/apps/search` | `search_apps` |
| `/agent/apps/detail` | `app_detail` |
| `/agent/apps/reviews` | `app_store_reviews` |
| `/agent/ads/search` | `search_ads` |
| `/agent/ads/detail` | `ad_detail` |
| `/agent/ads/similar` | `similar_ads` |
| `/agent/reels/search` | `search_reels` |
| `/agent/reels/detail` | `reel_detail` |
| `/agent/reels/similar` | `similar_reels` |
| `/agent/collections/list` | `list_collections` |
| `/agent/collections/create` | `create_collection` |
| `/agent/collections/update` | `update_collection` |
| `/agent/collections/save-item` | `save_item` |
| `/agent/collections/save-filter` | `save_filter` |

## Request shapes

Search (ads; organic videos are the same with `reels_per_app`):

```json
{
  "query": "travel features",
  "filters": {
    "app_product_query": "photo and video editing apps",
    "active_status": "active",
    "media_type": "video"
  },
  "limit": 20,
  "ads_per_app": 8,
  "group_by": "app",
  "return_view": true
}
```

One ad, and look-alikes:

```json
{"ad_id": "ad_09dad398629428b7d984", "include_analysis": true}
```

```json
{"ad_id": "ad_09dad398629428b7d984", "limit": 12, "exclude_same_app": true}
```

Reviews:

```json
{"app": "store:897446215", "countries": ["us", "gb"], "reviews_per_country": 200, "ratings": [1, 2, 3]}
```

Save an item:

```json
{"item_type": "app", "item_key": "1234567890", "collection_name": "Fitness apps running ads", "notes": "Strong onboarding."}
```

## Pagination

`pagination.next_request` is the request body of the next page: send it back unchanged. Grouped results move through `app_offset`, flat results through `offset`.
