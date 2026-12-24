---
title: Blocks & store pages
description: Ambikly's blocks for the block editor. 18 in the free plugin and 28 with Pro add-ons on, plus the Product part block, each with its settings. Includes the shop with filters, the category grid and the single product with its parts.
prev:
  text: Reports
  link: /reports
next:
  text: Page builders
  link: /page-builders
---

# Blocks & store pages

Ambikly 1.2.0 has **18 blocks** in the free plugin, and **28** while the matching Pro add-ons are on. There is also one **Product part** block, which offers each of the 18 pieces of a product page as its own variation. All of them sit under the **Ambikly** heading in the block inserter, each with its own settings in the block sidebar and a live preview in the editor.

Every block is rendered on the server. The editor preview asks the server for the same markup the storefront prints, so product names, prices and reviews are in the page's HTML for search engines, and your theme's styles apply. The blocks work in block themes and classic themes alike.

The block list and the [page-builder widgets](/page-builders) are made from the same catalog. A block and the Elementor, Bricks, Divi or Beaver Builder widget of the same name take the same settings and draw the same thing.

## The 18 free blocks

| Block | Name | What it shows |
|---|---|---|
| Product Grid | `ambikly/product-grid` | A grid or carousel of products |
| Featured Product | `ambikly/featured-product` | One product in the spotlight |
| Add to Cart Button | `ambikly/add-to-cart` | A buy button for one product |
| Mini Cart | `ambikly/mini-cart` | A header cart icon with its count that opens the cart drawer |
| Cart | `ambikly/cart` | The cart page |
| Checkout | `ambikly/checkout` | The checkout |
| Customer Account | `ambikly/customer-account` | The customer area, or a sign-in form |
| Product Reviews | `ambikly/reviews` | Recent approved reviews, with the rating summary |
| Shop with filters | `ambikly/shop` | The full catalog with search, sorting, filters and pages. Opens a product in place |
| Product categories | `ambikly/category-grid` | Categories as picture tiles |
| Product search | `ambikly/product-search` | A search box that opens the shop |
| Order received | `ambikly/order-received` | The thank-you page after paying |
| Product page | `ambikly/product` | A whole product page |
| Product card | `ambikly/product-card` | One product as its shop card |
| Product carousel | `ambikly/product-carousel` | A row of product cards that swipes |
| Category list | `ambikly/category-list` | Categories as a list of links, for a sidebar or menu |
| Account button | `ambikly/account-link` | A link to the customer area, for a header |
| Order tracking | `ambikly/order-lookup` | Find an order by its number and email, without signing in |

The last ten are new in 1.2.0.

### Product part

| Block | Name | What it shows |
|---|---|---|
| Product part | `ambikly/product-part` | One piece of a product page |

The inserter lists it once per piece: Product breadcrumb, Product badges, Product gallery, Product title, Product rating, Product price, Product short description, Product stock, Product add to cart with options, Product SKU and tags, Product SKU, Product tags, Product description, Product reviews, Product rating summary, Product review list, Product review form and Product related products. Each has a **Part** and a **Product** setting. Leave Product empty and it shows the product the page is open on, which is how you build a product page layout (see [below](#build-the-product-page-from-blocks)).

## The 10 Pro blocks

Each exists while its add-on is on. Turn the add-on off and the block leaves the inserter, and a page that still holds it shows nothing in its place.

| Block | Name | Add-on |
|---|---|---|
| Wishlist | `ambikly/wishlist` | Wishlist |
| Product comparison | `ambikly/compare` | Product Compare |
| Recently viewed | `ambikly/recently-viewed` | Recently Viewed |
| Recommended products | `ambikly/recommendations` | Frequently Bought Together |
| Sale countdown | `ambikly/flash-sale` | Flash Sales |
| Loyalty points balance | `ambikly/loyalty-balance` | Loyalty Points |
| Store credit balance | `ambikly/store-credit-balance` | Store Credit Wallet |
| Size chart | `ambikly/size-chart` | Size Chart |
| Instant search | `ambikly/smart-search` | Smart Search |
| Shop filters | `ambikly/filters` | AJAX Filters |

Their settings match the Pro widgets on [Page builders](/page-builders#the-10-pro-widgets).

## Block settings

The settings of the ten catalog blocks (Shop with filters through Order tracking) are the same as their page-builder widgets, listed on [Page builders](/page-builders#the-36-free-widgets). The eight original blocks take these:

### Product Grid

| Setting | Attribute | Default |
|---|---|---|
| Columns | `columns` | `3` (1–6) |
| Products to show | `perPage` | `9` (1–100) |
| Category | `category` | none |
| Tag | `tag` | none |
| Featured products only | `featured` | off |
| On sale only | `onSale` | off |
| Hand-picked product IDs | `ids` | none. Comma-separated, shown in this order |
| Layout | `layout` | `grid`, or `carousel` |
| Sort by / Direction | `orderBy` / `order` | `created_at` / `DESC` |

Out-of-stock products are left out when **Out-of-stock products in the shop** is set to hide them (<span class="screen-path">Settings → Products &amp; inventory</span>). The page number comes from `?ap=` in the address.

::: warning Product type has no effect
The **Product type** setting (`productType`) is shown and saved but does not change which products appear. Narrow the grid by category, tag, featured, on sale or hand-picked IDs instead.
:::

### Featured Product

| Setting | Attribute | Default |
|---|---|---|
| Product | `productId` | none (required) |
| Show description | `showDescription` | on |
| Show price | `showPrice` | on |
| Show Add to Cart | `showAddToCart` | on |
| Image position | `mediaPosition` | `left`, `right` or `top` |
| Button label | `ctaLabel` | "Add to cart" |

An external product gets a link to the partner site instead of an add-to-cart button. With no product chosen, the block says "Select a product to feature." A product that is not published shows nothing.

### Add to Cart Button

| Setting | Attribute | Default |
|---|---|---|
| Product | `productId` | none (required) |
| Button label | `label` | "Add to cart" |

An external product links to its partner URL in a new tab.

### Mini Cart

| Setting | Attribute | Default |
|---|---|---|
| Show subtotal | `showSubtotal` | on |

The count is drawn on the server with the visitor's real cart, so it is right on first paint. A store whose header has no Mini Cart gets a [floating cart button](/store-pages#floating-cart-button) instead.

### Cart

| Setting | Attribute | Default |
|---|---|---|
| Layout | `layout` | `two-column`, or `stacked` |
| Show coupon field | `showCoupons` | on |
| Show shipping total | `showShipping` | on |
| Checkout button label | `checkoutLabel` | "Checkout" |

### Checkout and Customer Account

No settings. They draw the same checkout and account as `[ambikly_checkout]` and `[ambikly_account]`. A signed-out visitor sees the account's sign-in card.

### Product Reviews

| Setting | Attribute | Default |
|---|---|---|
| Product | `productId` | none: reviews from the whole store |
| Reviews to show | `count` | `5` (1–50) |
| Minimum rating | `minRating` | `0` (0–5) |
| Show rating summary | `showSummary` | on |

Only approved reviews show, newest first, each with `schema.org/Review` markup. The summary shows the average to one decimal and a "Based on N reviews" line. For the breakdown with a count per star rating, use the **Product rating summary** part on a product page. See [Reviews](/reviews).

## Which block belongs on which store page

| Store page | Default content | Block equivalent |
|---|---|---|
| Shop | `[ambikly_shop]` | **Shop with filters** (`ambikly/shop`) |
| Cart | `[ambikly_cart]` | Cart |
| Checkout | `[ambikly_checkout]` | Checkout |
| My Account | `[ambikly_account]` | Customer Account |
| Order Received | `[ambikly_thank_you]` | Order received (`ambikly/order-received`) |

The rest go wherever you want them: Mini Cart and Account button in a header template part, Featured Product, Product carousel and Product categories on a home or landing page, Category list in a sidebar, Product Reviews anywhere you want social proof.

<div class="ui-warn"><strong>Careful:</strong> On the Shop page, use <strong>Shop with filters</strong>, not Product Grid. Shop with filters opens a product in place when the address carries <code>?ambikly_product=</code>, which is how every product page works unless you set a product page layout. Product Grid always draws a grid, so with it on the Shop page product links show the grid.</div>

## Build the product page from blocks

<ol class="step-list">
  <li>Create a page, for example "Product".</li>
  <li>Add <strong>Product part</strong> blocks for the pieces you want (gallery, title, price, add to cart with options, description, reviews, related products) and arrange them with columns, groups and your own content. Leave each part's Product empty. In the editor the parts show a sample product.</li>
  <li>In the page sidebar, open the <strong>Ambikly</strong> panel and turn on <strong>Use as the product page</strong>. (Or choose the page under <span class="screen-path">Settings → Products &amp; inventory → Product page layout</span>.)</li>
  <li>Publish the page. Every product now opens in it, and old product links redirect to it.</li>
</ol>

The details (one layout page per store, redirects, 404s) are on [Page builders](/page-builders#design-one-page-as-the-product-page).

## Assets

Every block loads the shared storefront stylesheet, and blocks that need interaction also load the storefront script. Both are versioned with the plugin, so an update clears browser caches.

## Where to go next

- [Page builders](/page-builders): the same catalog as Elementor, Bricks, Divi and Beaver Builder widgets.
- [Shortcodes](/shortcodes): the store pages as shortcodes.
- [Store pages](/store-pages): the five store pages, shop filters and storefront behavior.
- [Themes & template overrides](/themes): how far you can customize this markup.
