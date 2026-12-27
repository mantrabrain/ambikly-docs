---
title: "Smart Search"
description: "Type-ahead product search with thumbnails, prices and matching category suggestions. A type-ahead search box from the [ambikly_smart_search] shortcode, or any input given the…"
prev:
  text: "Size Chart"
  link: /addons/size-chart
next:
  text: "Social Login"
  link: /addons/social-login
---

# Smart Search <span class="pro-pill">PRO</span>

> Type-ahead product search with thumbnails, prices and matching category suggestions.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Smart Search</span></p>

## What it does

A type-ahead search box from the [ambikly_smart_search] shortcode, or any input given the data-ambikly-smart-search attribute. Keystrokes wait 180 ms and then go to GET /ambikly-pro/v1/smart-search. Every word typed (up to six) must appear somewhere in the product's name, SKU or short description, in any order; products whose name contains the whole phrase come first, then best sellers by units sold on orders that were not canceled or failed. Up to five matching published categories can be suggested as well. The panel shows thumbnails, names and prices the way the shop shows them (sale prices only while the sale is live, From prices for products with options, the shopper's currency with Multi-Currency, no prices in catalog mode), a See all results link, arrow-key navigation, Enter and Escape, and combobox ARIA attributes. Links point at the real shop page, so the box works in a header or widget. The endpoint enforces the minimum character count and allows 60 requests per IP address per minute.

## Capabilities

- Results appear as the shopper types, 180 ms after the last keystroke
- Every word must match the name, SKU or short description, in any order
- Whole-phrase name matches first, then best sellers, then newest
- Up to five published category suggestions, shortest name first
- Thumbnails and store-formatted prices, including From prices and live sale prices
- Prices in the shopper's currency with Multi-Currency; hidden in catalog mode
- See all results link to the full shop search
- Arrow keys, Enter and Escape with combobox ARIA
- Minimum characters enforced on the server; 60 requests per IP address per minute
- Stale responses discarded so fast typing never shows old results

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Smart Search</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: [ambikly_smart_search] shortcode with an optional placeholder attribute.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Smart Search</span>.

| Setting | What it controls |
| --- | --- |
| **Suggestions shown** | The most products listed in the results panel. Default 8. |
| **Start suggesting after** | How many characters a shopper types before results appear. The server enforces the same minimum. Default 2 characters. |
| **Suggest categories as well as products** | Adds up to five matching categories above the products. On by default. |
| **Hint in the search box** | The gray text shown while the box is empty. Default “Search products...” |

## Where it appears

**On the storefront**

- [ambikly_smart_search] shortcode with an optional placeholder attribute
- Any input carrying data-ambikly-smart-search
- Results panel with Categories and Products groups and a See all results link

## When to use it

### Stores where customers search by SKU

A parts or supplies store whose repeat buyers know product codes. Typing part of a SKU brings up the exact item with its thumbnail and price, letting a trade customer reorder in seconds without browsing categories.

### Large catalogs with deep categories

A store with hundreds of categories keeps category suggestions on. A shopper typing 'lamp' sees the Lamps category above individual products and can jump straight to it, while the product list below still shows the best sellers that match.

### Header search on a content-heavy site

A store that also publishes buying guides adds the box to the site header. Because links go to the shop page, product results open correctly from a blog post, and a reader who learns about a product in an article can reach it in one step.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/smart-search`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does Smart Search need a search index or external service?

No. It runs a match over name, SKU and short description in the products table, with popularity worked out from order history in the same query. That suits catalogs of roughly ten thousand products; no cron job or outside service is involved.

### How are search results ranked?

Products whose name contains the whole phrase come first. Within that, the most units sold on orders that were not canceled or failed come first, and the newest product breaks ties. Category suggestions are listed shortest name first.

### Can a shopper type words in any order?

Yes. Each word, up to six, must appear somewhere in the name, SKU or short description, so "blue mug large" finds a product named "Large Blue Mug".

### Can I put the search box in my header instead of the shop page?

Yes. Result links are built from your shop page's address, not the current page, so the box works in a header, footer or sidebar widget. Use the shortcode or add data-ambikly-smart-search to an existing input.

### Can someone hammer the search endpoint?

The endpoint refuses queries shorter than your minimum character setting and answers 429 once an IP address has made 60 requests within a minute. Normal typing stays well under that because the box waits 180 ms after the last keystroke.

## Works well with

[AJAX Filters](/addons/ajax-filters) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Smart Search is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
