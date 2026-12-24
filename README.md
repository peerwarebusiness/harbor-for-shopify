# Harbor for Shopify

Harbor connects the AI app you already use, such as Claude or ChatGPT, to your Shopify store. Ask it about products, stock,
orders and sales, or have it edit prices, SEO text, discounts and pages.

By default, a change shows the old and the new values before it is saved. You can also make changes wait for your approval
in Shopify admin. Most changes can be undone later from the activity log.

This page explains how to connect, and lists seven free skills for everyday store work. Harbor itself is a hosted service,
so there is nothing to run on your computer.

## What you need

1. **The Harbor app in your Shopify store.** It is on the [Shopify App Store](https://apps.shopify.com/harbor), and there
   is a free plan.
2. **An AI app that can connect to a remote MCP server.** Some AI apps offer this only on certain plans.

## Connect

Harbor's address is `https://harbor.peerware.site/mcp`. It signs in to the store you used last in Shopify. If you have
more than one store, copy the address of the right one from Harbor's Home page in that store.

The first time, your AI app opens Shopify, and Harbor asks you to approve the connection inside your admin. Nothing can
use the address before that.

- **Claude:** the [Claude guide](https://harbor.peerware.site/connect-claude-to-shopify) has the steps.
- **ChatGPT:** the [ChatGPT guide](https://harbor.peerware.site/connect-chatgpt-to-shopify) has the steps. Which plans can
  connect to a server is OpenAI's choice.
- **Any other AI app:** [Harbor's guide](https://harbor.peerware.site/docs) has the steps for the common ones.

## The plugin for Claude

The plugin brings the connection and these seven skills. [Harbor's guide](https://harbor.peerware.site/docs#plugin) says how
to add it.

| Skill | What it does | Changes the store |
| --- | --- | --- |
| `store-checkup` | Finds missing descriptions, weak search titles, images without alt text and sold-out products | Only if you accept a suggested fix |
| `seo-tune-up` | Writes search titles and descriptions where they are missing or too long | Yes. It shows you the changes first |
| `product-descriptions` | Rewrites descriptions in one tone and keeps the facts | Yes. It shows you the changes first |
| `image-alt-text` | Writes alt text for images that have none | Yes. It shows you the changes first |
| `low-stock-report` | Lists what runs out first, based on recent sales | No |
| `weekly-sales-brief` | Compares the last seven complete days with the week before | No |
| `plan-a-sale` | Prepares lower prices or a discount code, and says how to end the sale | Yes. It shows you the changes first |

The plugin is seven text instructions and one connection, to `https://harbor.peerware.site/mcp`. It runs no code on your
computer and connects to nothing else. Claude's requests go to Harbor, which carries them out in your Shopify store. The
[privacy policy](https://harbor.peerware.site/privacy) says what Harbor stores, and for how long.

## Things to ask

- What were my ten best sellers in the last 30 days, and how many of each do I have left in stock?
- Go through my active products and list the ones with no SEO title or no SEO description.
- Lower the prices in my Summer collection by 15%, end them in .99, and show the old price next to the new one. Show me
  every old and new price first.

More are on the [prompts page](https://harbor.peerware.site/ai-prompts-for-shopify).

## The 36 tools

| Area | Read | Edit |
| --- | --- | --- |
| Products and collections | `search_products`, `get_product`, `list_collections`, `get_collection` | `update_products`, `update_variants`, `adjust_prices`, `create_product`, `set_metafields`, `update_image_alt_text`, `create_collection`, `update_collection` |
| Inventory | `get_inventory`, `list_locations` | `set_inventory` |
| Orders and sales | `search_orders`, `get_order`, `summarize_sales` | `update_order` |
| Discounts | `list_discounts`, `get_discount` | `create_discount_code`, `set_discount_status` |
| Pages, blog posts and redirects | `list_content`, `get_content` | `create_page`, `update_page`, `create_article`, `update_article`, `create_redirects` |
| The store and past changes | `get_store_info`, `list_changes`, `get_change` | `apply_change`, `discard_change`, `undo_change` |

An editing tool prepares a change and returns the old and the new values. `apply_change` saves it, unless you chose to
approve changes in Shopify admin or to have them saved at once. `undo_change` reverses most applied changes.

## What Harbor can and cannot do

- You choose for each area of the store: off, read only, or read and edit. Everything starts as read only.
- Customer names, email addresses, phone numbers and street addresses are not passed to your AI app. Order
  notes, tags, discount codes and tracking numbers are passed as written.
- Orders go back 60 days.
- It does not change themes, refund, cancel or ship orders, or send emails.
- Requests made in advanced mode, an option on the largest plan that is off by default, cannot be undone.

## Help

Read [Harbor's guide](https://harbor.peerware.site/docs) or open an issue here. Please keep store data out of issues.
To report a security problem, follow the [privacy policy](https://harbor.peerware.site/privacy#security) instead.

The files here are under the MIT license. Harbor is made by Peerware Ltd. It is an independent product, not affiliated with or endorsed by Shopify, Anthropic or OpenAI.
