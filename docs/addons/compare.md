---
title: "Product Compare"
description: "Adds a compare button to product cards and pages, and a side-by-side comparison table. Adds a compare button, labeled with your own word, to shop-grid cards and the single…"
prev:
  text: "Product Bundles"
  link: /addons/bundles
next:
  text: "Quick View"
  link: /addons/quick-view
---

# Product Compare <span class="pro-pill">PRO</span>

> Adds a compare button to product cards and pages, and a side-by-side comparison table.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Product Compare</span></p>

## What it does

Adds a compare button, labeled with your own word, to shop-grid cards and the single product page through the ambikly_product_card_actions and ambikly_product_detail_actions filters. Clicking it toggles the product id in an ambikly_compare cookie that lasts seven days and holds at most your configured maximum; when the list is full the oldest product drops off and the shopper is told which one. A floating tray lists the chosen products with remove buttons and a Compare button that activates at two items. That button calls GET /ambikly-pro/v1/compare, which returns published products with image, price, sale price, SKU, availability, weight, dimensions, summary and their attributes. The table opens in a dialog over the page, or inside the [ambikly_compare] shortcode when the page has one, and each column has its own add-to-cart or view button.

## Capabilities

- Compare button on grid cards and product pages
- Selection kept in a seven-day cookie
- Oldest item drops off when the list is full, with a notice naming it
- Floating tray with per-product remove buttons and Clear all
- Compare button enabled once two products are chosen
- Rows for image, name, price, sale price, SKU, availability, weight, dimensions, summary and each attribute
- Show only differences toggle hides rows where every product is the same
- Add to cart, select options or view product from each column
- Opens in an accessible dialog, or inside the [ambikly_compare] shortcode
- Only published products are returned

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Product Compare</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: compare button on cards and product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Product Compare</span>.

| Setting | What it controls |
| --- | --- |
| **Products that can be compared at once** | Most products in the tray; adding one more drops the oldest. At least 2. Default 4. |
| **Button text** | The word on the compare button and tray. Default “Compare”. |

## Where it appears

**On the storefront**

- Compare button on cards and product pages
- Floating compare tray
- Comparison dialog, or the [ambikly_compare] table container
- Side-by-side comparison table with Show only differences

## When to use it

### Electronics with close specifications

A store selling headphones or routers has products that differ mainly in weight, size and a few attributes. Shoppers pick two to four models from the grid, open the table and tick Show only differences, so they read just the rows that set the models apart.

### Furniture that must fit a space

A furniture store's customers care about dimensions above all. The compare table lists length, width and height for each chosen piece in one row, so a shopper can check which desk or shelf fits the wall they have measured before adding it to the cart from the same table.

### Sale-price shopping

During a promotion a shopper on a kitchenware store collects several similar items and opens the table. Regular and sale prices sit in adjacent rows, making it obvious which product carries the bigger reduction without reading each product page in turn.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/compare`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_card_actions`
- `ambikly_product_detail_actions`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### How many products can shoppers compare at once?

As many as your setting allows, four by default. When a shopper adds one more than the maximum, the oldest selection is dropped and they are told which, so the tray never fills up permanently.

### Does the compare list survive a page refresh?

Yes. Product ids are stored in an ambikly_compare cookie that expires after seven days, so the tray repaints with the same products on every page during that time. Nothing is written to the database for the selection itself.

### Where does the comparison table appear?

In a dialog over the current page. If the page contains the [ambikly_compare] shortcode, the table renders inside it instead, which suits a dedicated compare page.

### Which product fields are compared?

Image, name, price, sale price, SKU, availability, weight, dimensions, the short description and each visible attribute, such as color or material. Dimensions are built from the product's length, width and height. Rows left blank for every product are not drawn.

## Works well with

[Quick View](/addons/quick-view) · [Wishlist](/addons/wishlist) · [Advanced Variations](/addons/advanced-variations)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Product Compare is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
