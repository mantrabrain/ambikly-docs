---
title: "Quick View"
description: "Opens a fast product preview from any shop page, with options, quantity and Add to cart in the same box. Adds a Quick view button to every product card through the…"
prev:
  text: "Product Compare"
  link: /addons/compare
next:
  text: "Recently Viewed"
  link: /addons/recently-viewed
---

# Quick View <span class="pro-pill">PRO</span>

> Opens a fast product preview from any shop page, with options, quantity and Add to cart in the same box.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Quick View</span></p>

## What it does

Adds a Quick view button to every product card through the ambikly_product_card_actions filter. Clicking it opens an accessible dialog (focus moves in, is trapped while open and returns to the card on close) and fetches GET /ambikly-pro/v1/quick-view/{id}, a public route that returns only published products and only what the box needs: name, image, price, sale price, description, stock and link. A product with variations shows its price range and an option picker, with color and picture swatches where you set them; each choice offers only values an in-stock variation has, and the price, picture and stock follow the variation picked. Simple products get a quantity box capped by stock and any per-order limit, external products get their own Buy button, and catalog mode shows its notice in place of prices. Prices come back in the shopper's currency when Multi-Currency is on. Adding to the cart closes the box and shows the store's usual added-to-cart notice.

## Capabilities

- Quick view button on product cards in every grid
- Public endpoint limited to published products and the fields the box draws
- Price range for products with variations, From price when the box opens
- Option picker with color and picture swatches; out-of-stock combinations are not offered
- Price, picture and stock follow the chosen variation
- Quantity box limited by stock and the product's per-order maximum
- External products link to their own store with their own button text
- Catalog mode respected: no prices or Add to cart where prices are hidden
- Prices converted to the shopper's currency with Multi-Currency
- Buttons other add-ons put on the product page, such as Wishlist and Compare, appear in the box
- Dialog with focus trap; closes on backdrop click, the close button or Escape
- No settings and no database changes

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Quick View</strong> and switch it on. There is nothing else to install.</li>
  <li>Visit your storefront to confirm the new surface appears: quick view button on product cards.</li>
</ol>

## Settings

This add-on has no settings — turning it on is the whole configuration.

## Where it appears

**On the storefront**

- Quick view button on product cards
- Preview dialog with image, price or price range, description and options
- Add to cart, Out of stock, Select options or the external product's Buy button
- View full details link to the product page

## When to use it

### Fashion grids with many similar items

A clothing store's category pages show dozens of tees. Shoppers open Quick view, pick a color swatch and a size, and add the shirt to the cart without leaving the grid, so their place in the list is still there for the next one.

### Simple consumables bought in bulk

A store selling stationery or snacks has mostly simple products. Shoppers preview each item, set a quantity and add it from the box, working through a whole category page without a page load or losing the filters they applied.

### Browsing a sale grid

During a sale, shoppers on a homeware store scan a grid of discounted items. The box shows the struck-through regular price beside the sale price and a working Add to cart, so the decision happens where the discount caught their eye.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/quick-view/{id}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_card_actions`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does Quick View work with variable products?

Yes. The box shows the price range and an option picker. Only combinations that some in-stock variation offers can be chosen, and Add to cart stays disabled until a full variation is picked, so a shopper never adds the parent product at the wrong price. If a product's variations cannot be shown as a picker, the box links to the product page with Select options instead.

### Why does Quick View have its own REST endpoint?

The core products route is limited to store staff, so guests would be refused. This add-on registers a public GET /ambikly-pro/v1/quick-view/{id} route that returns only published products and only the fields the box needs.

### How does the box decide a product is out of stock?

It uses the store's own stock rules. When stock is managed the quantity must be above zero; otherwise the stock status must be in stock. For a variable product each variation is checked on its own.

### Are there any Quick View settings to configure?

No. Turn the add-on on and the button appears on cards. Prices are formatted the way the rest of the store formats them, in the shopper's currency when Multi-Currency is on.

## Works well with

[Advanced Variations](/addons/advanced-variations) · [Wishlist](/addons/wishlist) · [Product Compare](/addons/compare) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Quick View is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
