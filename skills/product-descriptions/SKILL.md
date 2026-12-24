---
name: product-descriptions
description: Rewrite Shopify product descriptions in one consistent tone while keeping every fact. Use when someone asks to rewrite, shorten, clean up or improve the descriptions of their Shopify products.
---

# Product descriptions

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Ask for the products and the tone if they are missing. The default tone is clear, warm and confident.
2. Read each product with `get_product`.
3. Keep every size, material, measurement and care instruction. Do not add a claim that is not in the current text.
4. Write short paragraphs, and a list for the specifications, as simple HTML.
5. If a fact looks wrong or contradicts the title or the options, point it out instead of correcting it silently.
6. Prepare the edits with `update_products`. Work in batches no larger than `max_items_per_change`, which `get_store_info` returns.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
