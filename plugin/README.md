# Shopkit

Run your Shopkit online store from a conversation: see which orders need handling, find and update orders, create a product from a description and a link to its photo, change prices and stock, review low stock, create discount coupons, write pages and blog posts, read sales, visits and traffic reports, and change the look of your store.

## Getting started

1. Install the plugin and connect Shopkit when asked.
2. Sign in with your Shopkit account, choose your store and approve the access.
3. Ask, for example: "How is my store doing this month?", "Which orders do I need to handle today?" or "Which products are low on stock?"

## What it can access

The plugin connects to [Shopkit's MCP server](https://shopk.it/developers/mcp) (`https://mcp.shopk.it/mcp`) through OAuth. When you sign in you see and approve the areas it can use (orders, products, customers, coupons, content, statistics, appearance, media and others), and it never goes beyond your own permissions in the store. You can change or remove that access at any time in your store's admin, under Apps › Conectadas.

## What it sends

When you ask for something, the assistant reads or changes your store's data through the Shopkit server, and the results it needs to answer you (orders, products, reports) come back into the conversation. That can include your customers' names, e-mail addresses, phone numbers and addresses when a request needs them. Before creating an order, issuing an invoice, changing several products at once or publishing a design change, it tells you what will happen and waits for your yes. Passwords and payment card data never go through it, and deleting records is done in the Shopkit admin. The plugin runs no code on your computer and sends nothing to any other service.

## Feedback

Something not working, or something you wish it could do? Tell the assistant. It can send your problem or suggestion to the Shopkit team: it shows you the text first and sends it only after you agree. You get a copy by e-mail, and the team may reply to it.

## Requirements

A Shopkit store on a plan with API access.

## Documentation and support

- MCP server documentation (tools, sign-in, how to connect other assistants): https://shopk.it/developers/mcp
- Help: https://shopk.it/support
- Privacy policy: https://shopk.it/privacy-policy#assistentes-ia
- Terms: https://shopk.it/terms
- License: MIT, see `LICENSE`. The Shopkit name and logo are trademarks of Shopkit.
