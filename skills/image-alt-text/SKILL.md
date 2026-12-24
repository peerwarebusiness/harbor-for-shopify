---
name: image-alt-text
description: Write alt text for Shopify product images that have none. Use when someone asks for alt text, image descriptions or image accessibility in their Shopify store.
---

# Image alt text

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Find the products with images that have no alt text. `search_products` lists products, and `get_product` shows each image.
2. Describe what the picture shows in under 125 characters. Mention the product name once. Do not start with "image of".
3. If a picture cannot be seen, say so, and use only the title and the options of the product.
4. Prepare the edits with `update_image_alt_text`. Work in batches no larger than `max_items_per_change`, which `get_store_info` returns.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
