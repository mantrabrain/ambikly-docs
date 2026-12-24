---
title: "Size Chart"
description: "Shows a size guide for each product category in a dialog opened from the product page. Size charts are built in the add-on's settings with a visual table editor: a chart…"
prev:
  text: "Shipment Tracking"
  link: /addons/shipment-tracking
next:
  text: "Smart Search"
  link: /addons/smart-search
---

# Size Chart <span class="pro-pill">PRO</span>

> Shows a size guide for each product category in a dialog opened from the product page.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Size Chart</span></p>

## What it does

Size charts are built in the add-on's settings with a visual table editor: a chart name, the categories it covers, a table with an optional heading row, and notes above and below it. Charts with formatting the table editor cannot keep are edited as HTML instead. On a product page the ambikly_product_detail_body action draws a Size guide link when a chart matches the product's category or one of its parent categories (walked up to ten levels), or when a chart with no categories acts as the store-wide default; the first matching chart wins, and charts can be reordered. Clicking the link fetches GET /ambikly-pro/v1/size-chart?product_id=N, a public route that answers only for published products and returns the chart's name and table filtered through a strict allow list of table and basic text tags, and opens an accessible dialog that closes on Escape or a backdrop click. The [ambikly_size_chart] shortcode shows the same table inline.

## Capabilities

- Visual table editor with rows, columns, a heading row and notes above and below
- Multiple charts, each assigned to categories and ordered; the first match wins
- A chart with no categories acts as the default for every product
- Parent-category inheritance up to ten levels
- Size guide link drawn only on product pages a chart matches
- Chart fetched once per product and kept in the page
- Inline table with the [ambikly_size_chart] shortcode
- HTML filtered to table and basic text tags only
- Public endpoint answers for published products only

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Size Chart</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: size guide link on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Size Chart</span>.

| Setting | What it controls |
| --- | --- |
| **Link text** | The link on the product page that opens the size chart. Default “Size guide”. |
| **Charts** | The size charts, built in the visual editor with a name, categories, a table and optional notes. |

## Where it appears

**On the storefront**

- Size guide link on product pages
- Size chart dialog with title, table and close button
- [ambikly_size_chart product_id="N"] inline table

**In the admin**

- Size charts editor in the add-on settings panel: name, categories, table and notes per chart
- Link text setting

## When to use it

### Clothing stores with brand-specific fits

An apparel store sells several brands whose sizing differs. It creates one chart per brand category and keeps a general default. Shoppers on any product page see the chart for its brand, without the store editing individual products.

### Footwear with international conversions

A shoe store publishes a UK, EU and US conversion table as a single default chart. Every product page gets the Size guide link, and shoppers unsure of their size open the dialog, check the row and pick a size without leaving the page.

### Kids' ranges under a parent category

A store files products under Kids, then Boys, then Outerwear. A single chart assigned to Kids covers every nested subcategory because matching walks up the parent chain, so subcategories added later inherit the guide automatically.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/size-chart`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_detail_body`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need a size chart for every category?

No. A chart with no categories is the default and applies wherever no specific chart matches. A chart assigned to a parent category such as Clothing also covers products filed under child categories like Men's Shirts, because matching walks up the category tree.

### Do I have to write HTML?

No. The editor builds the table cell by cell, with buttons to add and remove rows and columns. A chart saved earlier with formatting the table editor cannot keep opens in an HTML box instead, so nothing is lost.

### Is merchant-written HTML safe to show shoppers?

The chart HTML passes through wp_kses with an allow list limited to table, thead, tbody, tfoot, tr, th, td, p, strong, em, br, ul, ol, li, small and span, so scripts and event handlers are stripped before the dialog or shortcode shows it.

### Why doesn't the Size guide link appear on some products?

The link appears only on published products that a chart matches through their category chain, or when a default chart exists. Check that the product has a category and that the chart lists that category or one of its parents.

### Can I show the size table inline instead of in a dialog?

Yes. Place [ambikly_size_chart product_id="123"] in page content and the matching chart's table appears in the page, using the same category matching as the link. Without a product_id the shortcode shows nothing.

## Works well with

[Advanced Variations](/addons/advanced-variations) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Size Chart is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
