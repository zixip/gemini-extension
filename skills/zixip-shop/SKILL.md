---
name: zixip-shop
description: Turn a Zixip workspace's products into a small shop on a page and follow its sales. Use when the person wants to import products (a CSV, a spreadsheet, a price list), sell them on their page, take orders on WhatsApp, by text message, by email, or on their own payment link, check orders or sales, or confirm, mark paid or cancel an order.
---

# Zixip shop: Inventory, a shop page, Sales

Three pieces, all in the workspace this connection belongs to:

1. **Inventory**: the products, with price, currency, category, picture and stock.
2. **A shop block on a page**: Inventory live on the page, with a cart. "Order" records the
   order and hands it to the seller: a WhatsApp chat or a text message (SMS) with the items,
   quantities and total typed out, the seller's own checkout link (Stripe, Mercado Pago, Wompi…), or an email.
3. **Sales**: every order, with its status: `new` → `confirmed` (stock goes out) → `paid`, or
   `cancelled` (stock comes back).

## Delivery, coupons and variants (set in the dashboard)

These apply to every shop on the workspace's pages and its websites' carts. The tools you have
don't set them yet: tell the person where they are, in their language, and don't promise you did it.

- **Delivery and pickup**: a delivery fee and note, a pickup place and hours (same screen).
- **Coupons**: discount codes, percent or a fixed amount, with an end date and a use limit
  (Sales → Coupons; Free has none, Starter 20, Pro 200, Business 1,000).
- **Variants**: sizes, colours… each with its own SKU, price and stock (Inventory → a product →
  Variants). `list_products` shows products; their variants show in the dashboard.
- In `list_orders`, an online order has channel `online`; abandoned online checkouts aren't
  listed.

## Import products

- `import_products` with `csv` (the file's text: comma, semicolon or tab separated; English,
  Spanish, Shopify and WooCommerce headers, an image column of picture addresses) or `rows`.
  Try `dry_run: true` first on a file you haven't seen, and show the person what was read.
- A row whose `sku` matches a product updates it; rows without a SKU are always new, so give
  products a short SKU when you build the rows yourself. A SKU repeated in a file keeps its later
  row.
- A CSV with problems is refused, naming the lines. Tell the person which lines and why; with
  their OK, `skip_bad_rows: true` imports the rest.
- Pictures download right after the import (25 per call). Send `images_left` to
  `set_product_images` to continue; uploads are limited to 100 an hour, so for a big catalog say
  the rest will come later.
- Plan limits (`products.max`): Free 25, Starter 500, Pro 5,000, Business 10,000. On
  `limit_reached`, say how many fit and suggest a plan, don't retry.

## Put the shop on a page

1. `list_pages`, then `get_page` for the page (usually the workspace's profile page).
2. `edit_shop` with `page_id` and `shop`:

   ```json
   {
     "title": "",
     "intro": "Pick what you want and send us the order.",
     "source": "all",
     "category": "",
     "productIds": [],
     "checkout": { "via": "whatsapp", "whatsapp": "+573001234567" },
     "message": "",
     "contact": "optional"
   }
   ```

   `source`: `all`, `category` (with `category`) or `items` (with `productIds`, in that order,
   up to 200). `contact`: `none`, `optional` or `required` (the buyer's name and phone, which
   land in the CRM with the order). Ask the person how their customers order and for that number
   (international format), email or checkout link; never invent one. In the US and Canada
   people text rather than use WhatsApp: `{ "via": "sms", "phone": "+15551234567" }`.

3. Prices, pictures and "sold out" come from Inventory and stay live. Give the person the page's
   short address (a `zixip.to` link pointing at the page), not its zixip.app address.

## Sales

- `list_orders` (filter `status: "new"` for what's waiting) and `sales_summary` (orders,
  revenue from confirmed and paid orders, best sellers).
- `set_order_status` only when the person says so. Confirming takes counted stock out of
  Inventory and is refused when stock ran out: say which product, and suggest updating the stock
  (`adjust_stock`) if the person actually has it. An online order can't be marked paid while its
  checkout is open, nor go back to `new` once paid.
- An order's buyer is a contact (`contact_id`): use the CRM tools for follow-ups.
