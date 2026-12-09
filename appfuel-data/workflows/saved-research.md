# Saved Research

Saving, organising and sharing findings. These tools need App Fuel Pro.

## Collections

`save_item` is usually the only call needed: `collection_name` creates the collection or reuses the one with that name. Use `list_collections` to see what exists, and `create_collection` only for an empty collection.

`save_item` takes `item_type`, `item_key` and `collection_name` (or `collection_id`), plus optional `notes` and `tags`:

| Item | `item_key` |
|------|-----------|
| App | the app `id` |
| Paid ad | `public_id` (`ad_...`) |
| Organic video | `public_id` (`reel_...`, or `ugc-<n>` for a creator video) |

App Fuel fills in the title, media and links from the key.

Collections are private by default. Make one public (`collection_is_public=true` when saving, or `update_collection`) only when the user asks to share it. A public collection returns `collection.url`: show it.

## Saved filters

`save_filter` keeps a search instead of single items, for a request that is broad or repeated ("keep this search for active fitness ads around 20k revenue"). `surface` is `apps`, `ads` or `reels`, and `filters` is an object holding that search's arguments:

```json
{
  "surface": "ads",
  "name": "Active fitness ads, 15-30k",
  "filters": {"category": "HEALTH_AND_FITNESS", "active_status": "active", "min_app_revenue": 15000, "max_app_revenue": 30000}
}
```

## Writing the answer

Say what was saved and where, whether it is private or public, and give the link when there is one. A user can keep up to 20,000 saved items across collections; if the limit blocks a save, say the item was not saved and suggest a saved filter.
