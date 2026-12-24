---
name: plan-a-sale
description: Prepare a sale in a Shopify store, either with lower prices next to the old ones or with a discount code, and explain how to end it. Use when someone wants to run a sale, a promotion or a discount in their Shopify store.
---

# Plan a sale

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop.

1. Find out what goes on sale and how much comes off.
2. Ask which way they prefer, unless they already said: lower prices with the old price shown next to the new one (`adjust_prices` with `compare_at` set to `set_to_old_price`), or a discount code (`create_discount_code`).
3. Say how many products and variants are affected before preparing anything.
4. For lower prices, end them in .99 unless told otherwise. Leave the rounding out if the currency has no decimals, such as yen.
5. Mention every warning in the preview, such as a variant that keeps its current price.
6. Afterwards, explain how to end the sale: `undo_change` puts the old prices back, and `set_discount_status` switches a code off.

Before anything is saved:

- Show every change as a before and after list, and wait for a clear yes.
- Say that a change was made only when Harbor reports it as applied. If the store needs its owner's approval, say that the change is waiting in Harbor, on the Activity page.
