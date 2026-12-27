---
title: Shortcodes
description: All nine Ambikly shortcodes with every attribute and default, the shop query strings for sorting, paging and filtering, and the AmbiklyStore bootstrap object.
prev:
  text: Page builders
  link: /page-builders
next:
  text: Themes & template overrides
  link: /themes
---

# Shortcodes

Ambikly registers nine shortcodes. The five pages created at activation each hold one. Their attributes are plain text you can edit in any editor. In the block editor or a page builder, the [blocks](/blocks) and [page-builder widgets](/page-builders) give you the same things with a settings panel.

Every shortcode enqueues the storefront stylesheet and script when it renders, so there is nothing to load manually.

## The nine shortcodes at a glance

| Shortcode | Renders | Usual page |
|---|---|---|
| `[ambikly_shop]` | Product grid, or a single product when the address names one | Shop |
| `[ambikly_product]` | One product's detail page | Shop (via the product's address) |
| `[ambikly_cart]` | The cart application | Cart |
| `[ambikly_checkout]` | The checkout application | Checkout |
| `[ambikly_account]` | Customer account, or a sign-in form | My Account |
| `[ambikly_thank_you]` | Order confirmation | Order Received |
| `[ambikly_search]` | Search results grid | A search page |
| `[ambikly_archive]` | Category, tag or brand listing | An archive page |
| `[ambikly_order_lookup]` | Find an order by number and email without signing in; a secure link is emailed | An order tracking page |

## [ambikly_shop]

The catalog grid, and the busiest shortcode in the plugin.

| Attribute | Default | Clamp / accepted values | What it does |
|---|---|---|---|
| `per_page` | `12` | Clamped to 1–100 | Products per page. |
| `columns` | `""` | Empty or `auto`, or 1–6 | Empty fits four across on a wide screen and fewer as it narrows. A number is kept as your choice. |
| `category` | `""` | Category ID | Restrict to one category. A `?category=` query arg overrides it. |
| `featured` | `""` | See below | Show only featured products. |
| `type` | `""` | `physical`, `digital` or `external`, or several joined by commas | Show only products of that type, for example `type="digital"` or `type="physical,digital"`. Since 1.2.1. |
| `show_filters` | `yes` | `no` hides them | Show the filters (see [Shop filters](/store-pages#shop-filters)). |
| `show_sort` | `yes` | `no` hides it | Show the sort dropdown. |
| `show_search` | `yes` | `no` hides it | Show the search box. |
| `view` | `grid` | `grid` or `list` | Cards in a grid, or one per row. |

<div class="ui-warn"><strong>Careful:</strong> <code>featured</code> is on for <em>any</em> value except an empty string, <code>no</code> and <code>false</code>. Write <code>featured="yes"</code> to turn it on and simply leave the attribute off to turn it off.</div>

### Delegating to the single product page

When the address names a product (`/product/<slug>/` with pretty permalinks, `?ambikly_product=<slug>` without), `[ambikly_shop]` hands off to the single-product renderer instead of drawing the grid. A product's address is drawn by the Shop page, which is what lets one WordPress page serve as both the catalog and every product detail page.

This is also why the Shop page must keep this shortcode, or the **Shop** block (the **Shop with filters** widget in a page builder), which does the same. Replacing it with the Product Grid block breaks every product URL on the site, unless you have set a [product page layout](/page-builders#design-one-page-as-the-product-page).

### Sorting

The sort dropdown submits `?orderby=`. Four values are recognized:

| `?orderby=` value | Label in the dropdown | Sorts by |
|---|---|---|
| `created_at` | Newest | `created_at` descending |
| `price_asc` | Price: low to high | `price` ascending |
| `price_desc` | Price: high to low | `price` descending |
| `name` | Name A–Z | `name` ascending |

Anything else falls back to `created_at`. Sorting keeps every active filter. In catalog mode, the two price sorts are not offered.

### Pagination

Pages are addressed with `?ap=`. `?ap=1` is the first page; the value is floor-clamped to 1.

If you ask for a page past the end of the result set — a stale bookmark, or `?ap=9999` — the grid re-queries clamped to the real last page and shows that instead of an empty "No products matched your search." The pagination nav itself always shows the first and last page plus a two-page window around the current one, with ellipses between, so a large catalog does not emit dozens of links.

### Filtering by query string

| Query arg | Example | Effect |
|---|---|---|
| `?ambikly_s=` | `?ambikly_s=mug` | Free-text product search. |
| `?category=` | `?category=4` | Filter to a category ID. Overrides the `category` attribute. |
| `?tag=` | `?tag=summer` | Filter to a tag slug. |
| `?brand=` | `?brand=acme` | Filter to a brand slug. |
| `?min_price=` / `?max_price=` | `?min_price=10&max_price=50` | Price range. A reversed range is swapped. |
| `?in_stock=` | `?in_stock=1` | In stock only. |
| `?on_sale=` | `?on_sale=1` | On sale only. |
| `?filter_{attribute}=` | `?filter_color[]=red&filter_color[]=blue` | An attribute from the library marked as filterable: one term slug, several joined by commas, or a list. |
| `?orderby=` | `?orderby=price_asc` | Sort, as above. |
| `?ap=` | `?ap=3` | Page number. |
| `?ambikly_product=` | `?ambikly_product=blue-mug` | Render that product's detail page. With pretty permalinks this redirects (301) to `/product/blue-mug/`. |

Each active filter shows as a chip above the grid ("Search: mug", "Price: $10.00 – $50.00", "In stock") with its own remove link, plus **Clear all**.

A category whose own status is not `published` matches nothing. Draft and archived categories are not browsable from the front end even if you know their ID.

### What a product card shows

Cards are shared by the shop grid, search, archives, related products and the `ambikly/product-grid` block:

- Image (or a placeholder), linked to the product.
- A **Sale** badge, passed through the `ambikly_product_card_badges` filter.
- A **Digital** or **External** type label where it applies.
- Title, price, and rating stars with a review count when there is at least one approved review.
- A **View** button and an add-to-cart button. The button is disabled and reads "Out of stock" when the product is not in stock, and reads "Download" for digital products.
- Any extra buttons returned by the `ambikly_product_card_actions` filter.

A product with options shows "From $16.99" on its card, the lowest price it can be bought at. On the product page it shows the range ("$16.99 – $24.99") until an option is chosen. With **Show options on product cards** on (<span class="screen-path">Settings → Storefront appearance</span>), the card also lists what the product comes in. The card itself can be overridden by copying `templates/shop/product-card.php` into your theme (see [Themes & template overrides](/themes)).

## [ambikly_product]

One product's full detail page: gallery, attribute selectors, variations, pricing plans, description, reviews and related products.

| Attribute | Default | What it does |
|---|---|---|
| `id` | `""` | Look the product up by numeric ID. |
| `slug` | `""` | Look the product up by slug. |

With neither attribute set, the shortcode shows the product the address names. That is how the Shop page serves product detail pages.

If the product does not exist, or exists but is not `published`, the page sends a **404** status header, disables caching, and renders:

> Product not found.

with a link back to the Shop page. Draft products are never visible to anonymous visitors, even by a guessed slug.

The page also adds real SEO output on `wp_head`: a `rel="canonical"` link to the product's own URL, a meta description from the product's `meta_description` (falling back to its short description, trimmed to 30 words), and a document title from `meta_title` (falling back to the product name).

### Product URLs

Since 1.2.1, store addresses follow the site's permalink setting. With pretty permalinks:

| Kind | Address | Base |
|---|---|---|
| Product | `/product/{slug}/` | `product` |
| Category | `/product-category/{slug}/` | `product-category` |
| Tag | `/product-tag/{slug}/` | `product-tag` |
| Brand | `/brand/{slug}/` | `brand` |

Change the bases under <span class="screen-path">Ambikly → Settings → Store → Permalinks</span>, which shows a live example address and checks for clashes before saving, or on the WordPress Permalinks screen. Links under an old base move to the new one with a 301. These addresses have no post type behind them: a rewrite rule matches the address, Ambikly checks the product or term exists, and the Shop page (or the [product page layout](/page-builders#design-one-page-as-the-product-page), for a product) draws it. An address for a product or term that does not exist is a real 404.

The old addresses keep working: with pretty permalinks on, the Shop page opened with `?ambikly_product=`, `?category=`, `?tag=` or `?brand=` redirects (301) to the address that names it, keeping every other argument (a sort order, a price filter). With plain permalinks nothing changes, and product URLs stay query-string based:

```
{shop page URL}?ambikly_product={slug}
```

Every product URL is built by one helper and passed through the `ambikly_product_permalink` filter; category, tag and brand addresses go through `ambikly_category_permalink` and `ambikly_term_permalink`. `ambikly_pretty_permalinks` returning `false` keeps the query-string addresses on a site with pretty permalinks. See [Hooks & filters](/developers/hooks).

## [ambikly_cart]

The cart application. **No attributes.**

Renders `#ambikly-cart-app` with a "Loading cart..." placeholder, then `storefront.js` fetches the cart over REST and takes over. For a server-rendered first paint with a real item preview, use the `ambikly/cart` block instead.

## [ambikly_checkout]

The checkout application. **No attributes.**

Renders `#ambikly-checkout-app` with a "Loading checkout..." placeholder. Everything after that — addresses, shipping methods, gateways, order placement — runs in JavaScript against the REST API.

## [ambikly_account]

The customer account area. **No attributes.**

**Logged out**, it renders a branded sign-in card: a WordPress login form, whatever the `ambikly_login_form_after` filter returns (this is where the Social Login add-on injects its buttons), and a "Lost your password?" link.

**Logged in**, it renders a sidebar and one tab of content. The tab comes from `?ambikly_tab=`; an unknown value falls back to the dashboard.

| `?ambikly_tab=` | Tab | Content |
|---|---|---|
| `dashboard` *(default)* | Dashboard | "Hello, {name}", plus live order count and total spent. |
| `orders` | Orders | Paginated order table with number, date, status, total and an invoice link. |
| `downloads` | Downloads | Paginated file list with use count, limit and expiry. |
| `addresses` | Addresses | Saved billing and shipping addresses. |
| `profile` | Profile | Display name, email and phone. |

Both the orders and downloads tables paginate 50 rows at a time, using the same `?ap=` parameter as the shop grid.

The tab list runs through the `ambikly_account_tabs` filter, and after the core tab renders, `ambikly_account_tab_{tab}` fires — that is how Pro add-ons add a Subscriptions, Licenses, Gift Cards or Wishlist tab.

Customers can edit their saved addresses on the Addresses tab and save them with **Save address**.

## [ambikly_thank_you]

The order confirmation page. **No attributes.**

Reads `?order_id=` and `?key=` from the URL. The `key` is an HMAC token returned by the checkout response; without a valid one, only the order's owner (matched on user ID or email) or a store administrator can view the page. Anyone else sees the generic "Thank you for your purchase." message. That guard is what stops sequential order IDs from leaking order numbers, totals and payment status.

For a paid order the page shows the item table, the order number, payment method, payment status, total, and a **View invoice** button.

This page is also the completion point for redirect gateways. When a paid order lands here for the first time, the cart is cleared and `ambikly_checkout_completed` fires — once, guarded by order meta so a refresh does not re-fire it.

<div class="ui-tip"><strong>Tip:</strong> For Stripe and PayPal, <code>ambikly_checkout_completed</code> fires with <code>null</code> as its second argument. Any handler you write must null-check it.</div>

## [ambikly_search]

| Attribute | Default | Clamp |
|---|---|---|
| `per_page` | `12` | Clamped to 1–100 by the grid |
| `columns` | `3` | Not clamped |

Delegates to the shop grid, so it honors `?ambikly_s=`, `?orderby=`, `?ap=` and every other shop query arg. Use it when you want a dedicated search results page separate from the catalog.

## [ambikly_archive]

| Attribute | Default | Clamp |
|---|---|---|
| `per_page` | `12` | Clamped to 1–100 by the grid |
| `columns` | `3` | Not clamped |

Also delegates to the shop grid. It is meant for category, tag and brand listings driven by `?category=`, `?tag=` and `?brand=`. With pretty permalinks, category, tag and brand links go to their own addresses (`/product-category/{slug}/` and the rest), which the Shop page draws.

## [ambikly_order_lookup]

**No attributes.** A card where a shopper enters an order number and the email it was placed with. If they match, Ambikly emails a secure link to the order, so a guest can check an order without an account. The **Order tracking** block and widget draw the same card.

## window.AmbiklyStore

Every storefront page that enqueues the script also gets a small bootstrap object on `window`. The JavaScript reads it instead of hard-coding anything, and you can read it too.

```js
window.AmbiklyStore = {
  rest_url: 'https://example.com/wp-json/ambikly/v1',
  nonce: 'a1b2c3d4e5',
  currency: 'USD',
  currency_symbol: '$',
  store: {
    country: 'US'
  },
  pages: {
    shop: 'https://example.com/shop/',
    cart: 'https://example.com/cart/',
    checkout: 'https://example.com/checkout/',
    account: 'https://example.com/my-account/',
    thank_you: 'https://example.com/order-received/'
  }
};
```

| Key | What it holds |
|---|---|
| `rest_url` | Base URL for the `ambikly/v1` REST namespace. |
| `nonce` | A `wp_rest` nonce. Send it as the `X-WP-Nonce` header. |
| `currency` | The store currency code. |
| `currency_symbol` | The symbol for that currency. |
| `store.country` | The store country, used as the default in the checkout country select. |
| `pages` | Resolved permalinks for the five store pages. |

That is the whole object. There is nothing else on it — no cart contents, no customer data.

## Recipes

### A category landing page

Create a page, drop in the archive shortcode, and link to it with the category ID.

```
[ambikly_archive per_page="24" columns="4"]
```

Then link to `/mugs/?category=4`. The grid filters itself and the header shows "Category: Mugs". Sorting and paging from there keep the filter.

If you would rather bake the category into the page so no query string is needed, use the shop shortcode with the attribute instead:

```
[ambikly_shop category="4" columns="4" per_page="24" show_search="no"]
```

### A search results page

Create a page at `/search/` with:

```
[ambikly_search per_page="24" columns="3"]
```

Then point any search form at it:

```html
<form method="get" action="/search/">
  <input type="search" name="s" placeholder="Search products…">
  <button type="submit">Search</button>
</form>
```

The grid reads `?s=` and shows the match count in its header. An empty result renders "No products matched your search."

### A featured row on the home page

```
[ambikly_shop featured="yes" per_page="4" columns="4" show_sort="no" show_search="no"]
```

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Filtering without a page reload</span></div>
  <p class="pro-callout__desc">The shop grid filters through query strings, which means a full page load per change. The AJAX Filters add-on adds faceted filter widgets that refresh the grid in place, and Smart Search replaces the plain search box with instant results.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>

## Where to go next

- [Themes & template overrides](/themes) — how to restyle and extend this markup.
- [Blocks & store pages](/blocks) — the block equivalents, and their limits.
- [Store pages](/store-pages) — which page each shortcode belongs on.
