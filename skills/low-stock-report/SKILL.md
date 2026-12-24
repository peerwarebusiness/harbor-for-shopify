---
name: low-stock-report
description: List what is running low or sold out in a Shopify store and what to reorder first, based on recent sales. Use when someone asks about low stock, reordering, or how long their Shopify stock will last.
---

# Low stock report

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop. It only reads, and changes nothing.

1. Treat 5 units or fewer as low, unless another number is given.
2. Call `get_inventory` with `max_available` set to that number.
3. Call `summarize_sales` for the last 30 days with `top_products` set to 50, to see which of those products sell. It counts sales per product, not per variant, and lists only the 50 best sellers.
4. Give a table: product, variant, SKU, available, units sold in the last 30 days, and roughly how many days of stock are left. Say when the estimate is rough because a product has several variants, and leave it out where there are no sales.
5. Put the items that run out soonest at the top. List sold-out products that were selling separately.
