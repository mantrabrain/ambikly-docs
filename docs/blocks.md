---
title: Blocks & store pages
description: Ambikly's blocks for the block editor. 65 in the free plugin and 77 with Pro add-ons on. The shop, product page and cart as blocks, their patterns and Site Editor templates, and each block's settings.
prev:
  text: Reports
  link: /reports
next:
  text: Page builders
  link: /page-builders
---

# Blocks & store pages

Ambikly 1.2.5 has **65 blocks** in the free plugin, and **77** while the matching Pro add-ons are on. All of them sit under the **Ambikly** heading in the block inserter, each with its own icon, description and settings in the block sidebar, and a live preview in the editor.

Since 1.2.2 every store page can be built from blocks:

- **The shop** is a **Product Collection** block. Each product card is built from its own blocks (image, title, price, rating, badges, button and short description), and the toolbar from search, sort, count, active filters, filters, page links and "no results" blocks.
- **The product page** is a **Single Product** container with 18 product blocks.
- **The cart page** is a **Cart Page** container with 10 cart blocks, which can be put in any order.

Each comes with ready-made [patterns](#patterns). On WordPress 6.7 and later, with a block theme, the product page and the shop are also [Site Editor templates](#site-editor-templates).

Every block is rendered on the server. The editor preview asks the server for the same markup the storefront prints, so product names, prices and reviews are in the page's HTML for search engines, and your theme's styles apply. The blocks work in block themes and classic themes alike.

The one-block store pages (Shop, Product Page, Cart and the rest) and the [page-builder widgets](/page-builders) are made from the same catalog. A block and the Elementor, Bricks, Divi or Beaver Builder widget of the same name take the same settings and draw the same thing.

## The 65 free blocks

### The shop: Product Collection

**Product Collection** holds a **Product Template** and the toolbar blocks. Its products come from the shop's address (the category, tag, brand or search being viewed) or from your own choice: a category, a tag, a product type, featured, on sale or hand-picked products, with the sort order, the number per page and the grid or list view.

| Block | Name | What it shows |
|---|---|---|
| Product Collection | `ambikly/product-collection` | A shop you lay out yourself: products from the shop's address or your own choice, with search, sort, filters and page links. |
| Product Template | `ambikly/product-template` | The card each product of a Product Collection is shown with, repeated for every product on the page. |

The card blocks go inside Product Template, and are repeated for every product on the page. A Product Template left as it starts (no settings changed) is drawn by the product card template, `shop/product-card.php`, so a [theme override](/developers/templates) of the card still applies.

| Block | Name | What it shows |
|---|---|---|
| Card Image | `ambikly/product-card-image` | The product's picture on its card, with its badges, linking to the product. |
| Card Title | `ambikly/product-card-title` | The product's name on its card, linking to the product. |
| Card Price | `ambikly/product-card-price` | The product's price on its card, the sale price beside the old one, and the options it comes in. |
| Card Rating | `ambikly/product-card-rating` | The product's average star rating and number of reviews, on its card. |
| Card Badges | `ambikly/product-card-badges` | The product's badges on its card, such as Sale and the ones your add-ons give. |
| Card Button | `ambikly/product-card-button` | The card's View and Add to cart buttons, and the buttons your add-ons put on cards. |
| Card Short Description | `ambikly/product-card-excerpt` | A few words from the product's short description, on its card. |

The toolbar blocks go anywhere inside the Product Collection they belong to.

| Block | Name | What it shows |
|---|---|---|
| Shop Search | `ambikly/collection-search` | A search box that narrows the products of its Product Collection, as the shop's own does. |
| Sort By | `ambikly/collection-sort` | The order the products of its Product Collection are shown in, and the grid or list switch. |
| Result Count | `ambikly/collection-count` | How many products its Product Collection shows, such as Showing 1 to 12 of 40 products. |
| Active Filters | `ambikly/collection-active-filters` | The filters a shopper has chosen, each one a chip to remove, and Clear all. |
| Shop Filters | `ambikly/collection-filters` | The shop's filter panel for category, price, attributes and stock, beside the products or above them. |
| Shop Pagination | `ambikly/collection-pagination` | Links to the other pages of its Product Collection's products. |
| No Results | `ambikly/collection-no-results` | What its Product Collection says when no products match, with a way to clear the search or filters. |

### The product page: Single Product

**Single Product** shows the product being viewed, or one you choose with its **Product** setting. Put the product blocks inside it in any order, with your own columns, groups and content around them.

| Block | Name | What it shows |
|---|---|---|
| Single Product | `ambikly/single-product` | A product page you lay out yourself: put the product blocks inside it, for the product being viewed or one you choose. |

The 18 product blocks:

| Block | Name | What it shows |
|---|---|---|
| Product Breadcrumb | `ambikly/product-breadcrumb` | The trail from your shop through the product's category to the product. |
| Product Badges | `ambikly/product-badges` | The product's badges, such as Sale, as its shop card shows them. |
| Product Gallery | `ambikly/product-gallery` | The product's pictures: the main image and its thumbnails. |
| Product Title | `ambikly/product-title` | The product's name, as the page's main heading. |
| Product Rating | `ambikly/product-rating` | The product's average star rating and its number of reviews. |
| Product Price | `ambikly/product-price` | The product's price, with the sale price and the range across its options. |
| Product Short Description | `ambikly/product-excerpt` | The short description shown near the top of the product page. |
| Product Stock | `ambikly/product-stock` | Whether the product is in stock, running low, or sold out. |
| Add to Cart with Options | `ambikly/product-purchase` | The product's options, quantity, and Add to Cart button in one form. |
| Product SKU and Tags | `ambikly/product-meta` | The product's SKU and tags together. |
| Product SKU | `ambikly/product-sku` | The product's SKU (stock-keeping unit). |
| Product Tags | `ambikly/product-tags` | The product's tags, each linking to the products that share it. |
| Product Description | `ambikly/product-description` | The product's full description. |
| Product Reviews | `ambikly/product-reviews` | The product's reviews with the rating summary, the list, and the form to write one. |
| Product Rating Summary | `ambikly/product-review-summary` | The product's average rating with a breakdown by stars. |
| Product Review List | `ambikly/product-review-list` | The approved reviews of the product. |
| Product Review Form | `ambikly/product-review-form` | The form shoppers use to review the product. |
| Related Products | `ambikly/product-related` | Products related to the one being viewed, as shop cards. |

### The cart page: Cart Page

**Cart Page** holds the cart blocks, in any order, and an **Empty Cart** block for what shows while the cart is empty.

| Block | Name | What it shows |
|---|---|---|
| Cart Page | `ambikly/cart-page` | A cart page you lay out yourself: put the cart blocks inside it in any order, with what shows while the cart is empty. |

The 10 cart blocks:

| Block | Name | What it shows |
|---|---|---|
| Cart Columns | `ambikly/cart-columns` | The cart items beside a summary panel on wide screens, one under the other on phones. |
| Cart Column | `ambikly/cart-column` | One column of the cart page: the items, or the summary panel for the totals and the checkout button. |
| Cart Items | `ambikly/cart-items` | The products in the cart, each with its picture, price, quantity, and Remove. |
| Cart Coupon | `ambikly/cart-coupon` | The field for a discount code or gift card, with the codes already applied. |
| Free Shipping Progress | `ambikly/cart-free-shipping` | How much more the shopper needs to spend for free shipping, with a progress bar, from your free-shipping rule. |
| Cart Totals | `ambikly/cart-totals` | The subtotal, discounts, shipping, fees, tax, and the total, with a line on what is added at checkout. |
| Cart Checkout Button | `ambikly/cart-checkout-button` | The button that takes the shopper from the cart to checkout. |
| Cart Suggestions | `ambikly/cart-cross-sells` | Products that go with what is in the cart, from the same categories, under a heading such as You may also like. |
| Empty Cart | `ambikly/cart-empty` | What the cart page shows while the cart is empty: a message and a way back to the shop, made of any blocks. |
| Continue Shopping | `ambikly/continue-shopping` | A button or link that takes the shopper back to the shop. |

Continue Shopping also works outside a cart page, wherever you want a way back to the shop.

### Store pages, products and the header

| Block | Name | What it shows |
|---|---|---|
| Shop | `ambikly/shop` | The full catalog with search, sorting, filters, and pages; a chosen product opens in place. |
| Product Grid | `ambikly/product-grid` | A grid or swipeable row of products: newest, featured, on sale, from a category or tag, or hand-picked. |
| Product Carousel | `ambikly/product-carousel` | A row of product cards that shoppers swipe through: newest, featured, on sale, from a category or tag, or hand-picked. |
| Featured Product | `ambikly/featured-product` | One product in the spotlight with a large picture, its price, and a buy button. |
| Product Card | `ambikly/product-card` | One product as its shop card with picture, name, price, rating, and buy button. |
| Add to Cart Button | `ambikly/add-to-cart` | A button that puts one product in the shopper's cart. |
| Category Grid | `ambikly/category-grid` | Your product categories as picture tiles, each opening the shop filtered to it. |
| Category List | `ambikly/category-list` | Your product categories as a list of links with their product counts, for a sidebar or menu. |
| Product Search | `ambikly/product-search` | A search box that opens the shop with the matching products. |
| Product Page | `ambikly/product` | A complete product page in one block: gallery, options, add to cart, description, reviews, and related products. |
| Cart | `ambikly/cart` | The cart page with items, quantities, coupons, shipping, and totals, and the button to check out. |
| Checkout | `ambikly/checkout` | The checkout form with the order summary and your payment methods. |
| Customer Account | `ambikly/customer-account` | The customer area where shoppers sign in and see their orders, downloads, addresses, and profile. |
| Order Received | `ambikly/order-received` | The thank-you page shoppers see after paying, with the order number, items, and next steps. |
| Order Tracking | `ambikly/order-lookup` | Lets shoppers find an order by its number and email without signing in, through a secure link sent by email. |
| Customer Reviews | `ambikly/reviews` | Recent approved reviews from the whole store or one product, with the rating summary. |
| Mini Cart | `ambikly/mini-cart` | A cart icon with the item count and subtotal that opens the cart drawer, made for a site header. |
| Account Link | `ambikly/account-link` | A link to the customer area where shoppers sign in or see their orders, made for a site header. |
| Product Part | `ambikly/product-part` | One piece of a product page, kept so pages built with it keep working; new layouts use the separate product blocks. |

**Product Part** is kept so pages built with it in 1.2.0 keep working. The inserter lists it once per piece of a product page, each with a **Part** and a **Product** setting. New layouts use the Single Product block and the separate product blocks.

## The 12 Pro blocks

Each exists while its add-on is on. Turn the add-on off and the block leaves the inserter, and a page that still holds it shows nothing in its place.

| Block | Name | Add-on |
|---|---|---|
| Wishlist | `ambikly/wishlist` | Wishlist |
| Wishlist button | `ambikly/wishlist-link` | Wishlist |
| Product comparison | `ambikly/compare` | Product Compare |
| Recently viewed | `ambikly/recently-viewed` | Recently Viewed |
| Recommended products | `ambikly/recommendations` | Frequently Bought Together |
| Sale countdown | `ambikly/flash-sale` | Flash Sales |
| Loyalty points balance | `ambikly/loyalty-balance` | Loyalty Points |
| Store credit balance | `ambikly/store-credit-balance` | Store Credit Wallet |
| Size chart | `ambikly/size-chart` | Size Chart |
| Instant search | `ambikly/smart-search` | Smart Search |
| Shop filters | `ambikly/filters` | AJAX Filters |
| Currency switcher | `ambikly-pro/currency-switcher` | Multi-Currency |

The first eleven take the same settings as the Pro widgets on [Page builders](/page-builders#the-11-pro-widgets). The currency switcher lets shoppers choose the currency they see prices and pay in.

## Patterns

The plugin registers seven patterns under **Ambikly** in the pattern inserter:

| Pattern | What it lays out |
|---|---|
| Shop: grid with sidebar filters | The shop with its filter panel beside the products, the count, search and sort above them, and page links below |
| Shop: simple grid | The shop without the filter panel: the count, search and sort, then the products and page links |
| Featured products row | Four featured products in a row, for a home or landing page |
| Product page: classic | The gallery on the left and the details on the right, with the description, reviews and related products below |
| Product page: stacked | A wide gallery on top, the details in two columns under it, then the description, reviews and related products |
| Cart: two columns | The items on the left and the totals beside them, with suggestions below |
| Cart: single column | The items, then the totals and the checkout button under them, then suggestions |

The [Ambikly Shop theme](/themes) adds store patterns of its own.

## Site Editor templates

On WordPress 6.7 and later, with a block theme, Ambikly registers two templates made of its blocks:

| Template | Draws |
|---|---|
| Single Product (`single-ambikly-product`) | A product: the Single Product block and its parts |
| Product Archive (`archive-ambikly-product`) | The shop page, a category, tag or brand address and a search: a Product Collection that follows the address |

Edit them under <span class="screen-path">Appearance → Editor → Templates</span>. Which one draws the page, most specific first: the template as you edited it in the Site Editor, then the theme's own file of that name, then the plugin's. Before WordPress 6.7 only the first two exist, so nothing changes on a theme that has no such file.

They are used only on a block theme, and only while the shop page holds nothing but the shop (the `[ambikly_shop]` shortcode or the Shop block, with no settings) and was given no template of its own. A shop page you built yourself (a page builder, blocks around the shop, a product layout page) is drawn as before. A classic theme is never touched. Developers can turn this off or pick another template with the `ambikly_block_template` filter.

## Block settings

The settings of the ten catalog blocks (Shop, Category Grid, Product Search, Order Received, Product Page, Product Card, Product Carousel, Category List, Account Link and Order Tracking) are the same as their page-builder widgets, listed on [Page builders](/page-builders#the-36-free-widgets). The containers and their parts are set in the block sidebar. The eight original blocks take these:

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
| Product type | `productType` | any. `physical`, `digital` or `external` |
| Sort by / Direction | `orderBy` / `order` | `created_at` / `DESC` |

Out-of-stock products are left out when **Out-of-stock products in the shop** is set to hide them (<span class="screen-path">Settings → Products &amp; inventory</span>). The page number comes from `?ap=` in the address.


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

Only approved reviews show, newest first, each with `schema.org/Review` markup. The summary shows the average to one decimal and a "Based on N reviews" line. For the breakdown with a count per star rating, use the **Product Rating Summary** block on a product page. See [Reviews](/reviews).

## Which block belongs on which store page

| Store page | Default content | Block equivalent |
|---|---|---|
| Shop | `[ambikly_shop]` | **Shop** (`ambikly/shop`), or a **Product Collection** laid out yourself |
| Cart | `[ambikly_cart]` | Cart, or a **Cart Page** laid out yourself |
| Checkout | `[ambikly_checkout]` | Checkout |
| My Account | `[ambikly_account]` | Customer Account |
| Order Received | `[ambikly_thank_you]` | Order Received (`ambikly/order-received`) |

The rest go wherever you want them: Mini Cart, Account Link and Pro's Wishlist button in a header template part, Featured Product, Product Carousel and Category Grid on a home or landing page, Category List in a sidebar, Customer Reviews anywhere you want social proof.

<div class="ui-warn"><strong>Careful:</strong> On the Shop page, use <strong>Shop</strong>, not Product Grid. A product's address (<code>/product/&lt;slug&gt;/</code>, or <code>?ambikly_product=</code> on plain permalinks) is drawn by the Shop page unless you set a product page layout, and the Shop block opens the product in place. Product Grid always draws a grid, so with it on the Shop page product links show the grid.</div>

## Build the product page from blocks

<ol class="step-list">
  <li>Create a page, for example "Product".</li>
  <li>Add a <strong>Single Product</strong> block, or start from the <strong>Product page: classic</strong> or <strong>Product page: stacked</strong> pattern. Put the product blocks you want inside it (gallery, title, price, add to cart with options, description, reviews, related products) and arrange them with columns, groups and your own content. Leave its Product setting empty so it shows the product being viewed. In the editor it shows a sample product.</li>
  <li>In the page sidebar, open the <strong>Ambikly</strong> panel and turn on <strong>Use as the product page</strong>. (Or choose the page under <span class="screen-path">Settings → Products &amp; inventory → Product page layout</span>.)</li>
  <li>Publish the page. Every product now opens in it, and old product links redirect to it.</li>
</ol>

The details (one layout page per store, redirects, 404s) are on [Page builders](/page-builders#design-one-page-as-the-product-page). On a block theme with WordPress 6.7 or later you can instead edit the [Single Product template](#site-editor-templates) in the Site Editor.

## Assets

Every block loads the shared storefront stylesheet, and blocks that need interaction also load the storefront script. Both are versioned with the plugin, so an update clears browser caches.

## Where to go next

- [Page builders](/page-builders): the same catalog as Elementor, Bricks, Divi and Beaver Builder widgets.
- [Shortcodes](/shortcodes): the store pages as shortcodes.
- [Store pages](/store-pages): the five store pages, shop filters and storefront behavior.
- [Themes & template overrides](/themes): how far you can customize this markup.
