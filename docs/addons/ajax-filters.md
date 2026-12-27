---
title: "AJAX Filters"
description: "Category, price, attribute and availability filters that refresh the shop grid without a page reload. Two things in one add-on."
prev:
  text: "Airwallex Payments"
  link: /addons/gateway-airwallex
next:
  text: "Authorize.Net Payments"
  link: /addons/gateway-authorize-net
---

# AJAX Filters <span class="pro-pill">PRO</span>

> Category, price, attribute and availability filters that refresh the shop grid without a page reload.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → AJAX Filters</span></p>

## What it does

Two things in one add-on. First, the shop's own controls — search, sort, the core filter panel, the chips of filters in use and the page links — redraw the products in place instead of loading a new page, with the address and the Back button kept in step. Second, the [ambikly_filters] shortcode renders a richer panel in the core's own filter markup: several categories at once, a minimum and maximum price, attribute checkboxes such as size or color, in stock and on sale boxes, and a sort selector (default, popularity, newest, price ascending and descending). Any change in the panel is debounced for 250 ms and sent to GET /ambikly-pro/v1/filtered-products, which returns published products matching the selection and the term in the shop search box, paginated at up to 60 per page, already drawn as the shop's own product cards. On a page with the panel, the core's simpler filter panel is left out so the two never fight over one grid.

## Capabilities

- Shop search, sort, filters and pagination without a page reload, with the address and Back button kept in step
- [ambikly_filters] panel with category, price range, attribute, in stock and on sale filters plus sort
- Attribute filters work like the core's: OR within one attribute, AND across attributes
- Grid refreshes 250 ms after the last change
- Popularity sort computed from units sold on real orders
- Search term from the core shop box carried through
- Price filtering and sorting on the price the shopper actually pays, in their currency with Multi-Currency
- Cards drawn by the core's own product-card code, so badges, ratings, wishlist and compare buttons stay
- Per page capped at 60; stale responses ignored; error message on failure
- Each part of the panel can be switched off in settings

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>AJAX Filters</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: live shop search, sort, filters and pagination on the shop page.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → AJAX Filters</span>.

| Setting | What it controls |
| --- | --- |
| **Update the shop page without reloading it** | Searching, sorting, filtering and changing page redraw the products in place. Turn off if your theme or another plugin needs a full page load. On by default. |
| **Filter by category** | Add the [ambikly_filters] shortcode to your shop page for a panel that also filters by attribute and by several categories at once. It takes the place of the shop's own filters. On by default. |
| **Filter by price** | Shows minimum and maximum price inputs in the panel. On by default. |
| **Filter by attribute** | Such as size or color. On by default. |

## Where it appears

**On the storefront**

- Live shop search, sort, filters and pagination on the shop page
- [ambikly_filters] panel — categories, price range, attributes, availability, sort
- Loading and error states on the product grid

## When to use it

### Home goods with broad categories

A homeware store lists hundreds of products across kitchen, bath and decor. Shoppers tick two categories and set a price ceiling, and the grid updates in place while they adjust, so they refine the list rather than reloading the page after every change.

### Apparel by size and color

A clothing store adds the [ambikly_filters] panel to its shop page. A shopper ticks Navy and Black and then size M, and the grid shows only products that come in one of those colors and in M, with out-of-stock items hidden by the In stock box.

### Refining a search result

A shopper on a tool store searches for 'drill' using the shop box, then ticks the Cordless category in the panel. The search term travels with the request, so the grid shows cordless drills rather than every cordless product in the catalog.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/filtered-products`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_shop_live_filters`
- `ambikly_shop_show_filters`
- `ambikly_storefront_content_shortcodes`
- `ambikly_storefront_part_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I have to add the shortcode?

No. With the add-on on, the shop's own search, sort, filters and page links already update the grid without a reload. Add [ambikly_filters] to your shop page when you want the richer panel with attributes and several categories at once; it takes the place of the shop's own filter panel.

### Can I filter by attributes like size or color?

Yes. The [ambikly_filters] panel lists attribute values as checkboxes. Choosing Red and Blue shows products in either color; adding size M narrows that to products that also come in M.

### How is the Popularity sort calculated?

Quantities sold are summed per product over orders that are not canceled or failed, and products are sorted by that total. Products with no sales sort last. Newest uses the product's created date, and the price options sort by the price the shopper pays.

### Does applying a filter drop the customer's search term?

No. Before each request the script reads the shop search box and passes its value along, so a shopper who searched for 'lamp' and then ticks a category sees only lamps in that category.

## Works well with

[Smart Search](/addons/smart-search) · [Product Badges](/addons/product-badges) · [Advanced Variations](/addons/advanced-variations) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">AJAX Filters is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
