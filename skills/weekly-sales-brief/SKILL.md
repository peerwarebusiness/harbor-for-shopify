---
name: weekly-sales-brief
description: Compare the last seven complete days of a Shopify store with the seven days before, in under 200 words. Use when someone asks for a weekly sales summary, how the week went, or a sales report for their Shopify store.
---

# Weekly sales brief

This skill uses the tools of the Harbor connector. If they are not available, say that Harbor has to be connected first, and stop. It only reads, and changes nothing.

1. Call `summarize_sales` with the period `last_7_complete_days`, then again with `previous_7_complete_days`. Both cover whole days, so today is left out.
2. If a report says that it is still being prepared, call it again after a few seconds.
3. Report total sales, the number of orders and the average order value, each with the change from the week before. Add the best day, the five best sellers, any discount code that was used a lot, and one thing worth looking into.
4. `total_sales` already has refunds taken off. Do not subtract them again.
5. Say which days the two weeks cover. Stay under 200 words, and use no jargon.
