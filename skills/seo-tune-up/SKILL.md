---
name: seo-tune-up
description: Write search titles and descriptions for Shopify products that have none, or whose current ones are too long, too short or repeated. Use when someone asks to improve the SEO, the meta titles or the meta descriptions of their Shopify products.
---

# SEO tune-up

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Ask which products to work on if it is not clear: a collection, a tag, or all active products.
2. Read each product before writing about it. `search_products` lists them, and `get_product` gives the detail.
3. Search title: 50 to 60 characters, the words a shopper would type first, the brand last.
4. Search description: 140 to 160 characters, one clear benefit, and a reason to open the page.
5. Leave good ones alone. Write new ones only where the current text is missing, too long, too short or repeated on another product.
6. Use only facts from the product itself. Never invent a material, a size, a price or a promise.
7. Prepare the edits with `update_products`. Work in batches no larger than `max_items_per_change`, which `get_store_info` returns.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
