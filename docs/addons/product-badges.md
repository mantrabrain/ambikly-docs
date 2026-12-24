---
title: "Product Badges"
description: "Adds Sale, New, Hot and Sold out badges to product cards and pages, placed automatically by rules you set. Hooks the core ambikly_product_card_badges filter, so the badges…"
prev:
  text: "Post-purchase Upsells"
  link: /addons/post-purchase-upsells
next:
  text: "Product Bundles"
  link: /addons/bundles
---

# Product Badges <span class="pro-pill">PRO</span>

> Adds Sale, New, Hot and Sold out badges to product cards and pages, placed automatically by rules you set.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Product Badges</span></p>

## What it does

Hooks the core ambikly_product_card_badges filter, so the badges appear wherever the storefront draws a product card or product page. Sale follows the store's own on-sale check, which Flash Sales gates to its schedule: this add-on decides whether that badge shows and what it says, never whether the product is on sale. New compares the product's created date with your day count; Hot is a best-seller signal from units sold in a rolling window, worked out in one query for the whole store and kept for ten minutes; Sold out follows the same stock check the Add to cart button uses, variations included. The corner you pick applies to every card. For markup the storefront does not draw, such as the Product Grid block, a script collects elements carrying data-ambikly-product-id, calls GET /ambikly-pro/v1/badges once (up to 200 ids, cached for five minutes) and paints the badges itself.

## Capabilities

- Four badges, Sale, New, Hot and Sold out, each with its own switch and text
- Sale badge follows the core on-sale check and Flash Sales windows, and takes your own text
- No sale badge in catalog mode, where prices are hidden
- New counts days since the product was created, in the site's timezone
- Hot counts units sold on orders that were not canceled or failed, over a window you set
- Best-seller list computed once for the store, cached ten minutes and refreshed when orders change
- Sold out matches the real stock check, including variable products
- Badge corner (top left, top right, bottom left, bottom right) applied to every product card
- Public badges endpoint for theme and block cards, cached five minutes and capped at 200 ids
- Badge list extensible through the ambikly_pro_product_badges filter

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Product Badges</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: badges on product cards in the shop, search, category and related-product grids.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Product Badges</span>.

| Setting | What it controls |
| --- | --- |
| **Show a badge on products that are on sale** | On by default. |
| **Sale badge text** | Default “Sale”. Shown when “Show a badge on products that are on sale” is on. |
| **Show a badge on new products** | On by default. |
| **New badge text** | Default “New”. Shown when “Show a badge on new products” is on. |
| **A product counts as new for** | Default 30 days. Shown when “Show a badge on new products” is on. |
| **Show a badge on best sellers** | Off by default. |
| **Hot badge text** | Default “Hot”. Shown when “Show a badge on best sellers” is on. |
| **Units sold to count as hot** | Default 50. Shown when “Show a badge on best sellers” is on. |
| **Counted over the last** | Default 30 days. Shown when “Show a badge on best sellers” is on. |
| **Show a badge on products that are sold out** | On by default. |
| **Sold-out badge text** | Default “Sold out”. Shown when “Show a badge on products that are sold out” is on. |
| **Corner of the product image** | Choose Top left, Top right, Bottom left or Bottom right. Default “Top left”. |

## Where it appears

**On the storefront**

- Badges on product cards in the shop, search, category and related-product grids
- Badges on product pages
- Script-drawn badges on block or theme cards that carry a product id

**In the admin**

- Badge switches, texts, thresholds and corner in the add-on settings panel

## When to use it

### Frequent new arrivals

A fashion store adds products weekly. With New set to 14 days, arrivals are labeled automatically and the badge disappears on its own, so nobody has to edit products to add or remove a 'new' tag as the range turns over.

### Highlighting momentum

A gadget store turns on Hot with a threshold of 20 units in 7 days. Products that catch on after a review show the badge while the trend lasts, and it goes once sales slow, giving shoppers a live signal of what others are buying.

### Managing expectations on stock

A store with limited runs keeps sold-out products visible for search traffic. The Sold out badge on cards tells shoppers before they click, matching the unavailable Add to cart they would find on the product page.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/badges`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_card_badges`
- `ambikly_order_created`
- `ambikly_order_status_changed`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What makes a product Hot?

Units sold on orders placed in the last N days, not counting canceled or failed orders, reaching your threshold. The defaults are 50 units over 30 days. It is a current-trend signal rather than an all-time count, so a product that spiked last year does not stay Hot forever. Hot is off until you turn it on.

### Will badges work with my theme's own product cards?

Yes, provided each card element carries data-ambikly-product-id. The script batches those ids into one request to the public badges endpoint and adds the badges, skipping any card the storefront already decorated so nothing is doubled.

### Why is there no Sale badge during a scheduled promotion?

Whether a product is on sale is the store's decision, and Flash Sales limits it to the sale's window. Outside the window the product is not on sale, so no badge appears even if a sale price is stored. Inside it, Flash Sales can show its own badge text instead of Sale.

### How does Sold out decide a product is unavailable?

It uses the same stock check as the Add to cart button. When stock is managed the quantity decides; otherwise the stock status does. A variable product is sold out only when none of its variations is in stock.

### Can I change the word on a badge?

Yes. Each badge has its own text setting. An empty text falls back to the default word rather than showing a blank badge.

## Works well with

[Flash Sales](/addons/flash-sales) · [AJAX Filters](/addons/ajax-filters) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Product Badges is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
