---
name: store-checkup
description: Review the catalog of a Shopify store and report missing descriptions, weak search titles, images without alt text and sold-out products, with the three fixes that would help most. Use when someone asks for a store check-up, a catalog audit, or what to improve in their Shopify store.
---

# Store check-up

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Call `get_store_info`. Note the currency, which areas may be read or edited, and `max_items_per_change`.
2. Go through the active products with `search_products` and the query `status:active`. Follow `next_cursor` for a few pages.
3. Look for products with no description or a very short one, no search title or search description, a main image without alt text, no image, or no stock.
4. Report the findings in a short table with product names, most important first. Say how many products were checked, out of how many.
5. Suggest the three fixes that would help most, and offer to prepare them.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
