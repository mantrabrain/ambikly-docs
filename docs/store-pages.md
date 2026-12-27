---
title: Store pages
description: The five pages Ambikly creates, the shortcodes on them, how slugs are recorded, why you sometimes get shop-2, how to move or rename a store page safely, and how the storefront behaves (shop filters, the added-to-cart notice, the floating cart, payment returns).
prev:
  text: Demo store
  link: /demo-store
next:
  text: Your first product
  link: /first-product
---

# Store pages

Ambikly's storefront is five ordinary WordPress pages, each carrying one shortcode. Activation creates them, the setup wizard can recreate them, and the plugin remembers which page is which by slug. This page covers what each one does, how the mapping works, what to do when you end up with a `shop-2`, and how to move or rename a page without breaking checkout.

## The five pages

| Page | Title created | Shortcode | Key in `ambikly_settings_pages` | What it renders |
|---|---|---|---|---|
| Shop | Shop | `[ambikly_shop]` | `shop` | The product listing, and — with `?ambikly_product=` in the URL — the single product page |
| Cart | Cart | `[ambikly_cart]` | `cart` | Line items, quantity controls, coupon field, totals |
| Checkout | Checkout | `[ambikly_checkout]` | `checkout` | Billing and shipping fields, shipping methods, payment methods, place order |
| My Account | My Account | `[ambikly_account]` | `account` | Login, plus the customer's orders, downloads, addresses and profile |
| Order Received | Order Received | `[ambikly_thank_you]` | `thank_you` | The post-purchase confirmation, and the return target for redirect gateways |

All five are published immediately, with no parent and no menu entry. They are normal pages — you can edit their content, add blocks above or below the shortcode, assign a page template, or exclude them from search.

Four more shortcodes exist but no page is created for them: `[ambikly_product]`, `[ambikly_search]`, `[ambikly_archive]` and `[ambikly_order_lookup]`. Use them wherever you like. See [Shortcodes](/shortcodes).

<div class="ui-tip"><strong>Tip:</strong> Each of these pages also exists as a block and as a page-builder widget, so you can build them in the block editor, Elementor, Bricks, Divi or Beaver Builder instead. They draw the same markup. See <a href="/blocks">Blocks &amp; store pages</a> and <a href="/page-builders">Page builders</a>.</div>

If another plugin shows its own products at the address of an Ambikly store page (WooCommerce does at `/shop/`), the Plugins and Dashboard screens say so and how to fix it, and the Tools screen's store checks list it.

## The Order Received page matters more than it looks

It is tempting to treat Order Received as decoration. It is not. It is the URL Stripe and PayPal send the customer back to after they approve a payment, and it is where the order is finalized for redirect gateways. If it is missing, trashed, or no longer contains `[ambikly_thank_you]`, customers who pay by card land somewhere that cannot complete their order.

Leave it published, leave the shortcode in place, and do not add it to your navigation menu — nobody should reach it except after buying something.

## How Ambikly finds each page

Ambikly does not store page IDs. It stores **slugs**, in a single option:

```php
get_option( 'ambikly_settings_pages' );
// [ 'shop' => 'shop', 'cart' => 'cart', 'checkout' => 'checkout',
//   'account' => 'my-account', 'thank_you' => 'order-received' ]
```

At runtime, `Settings::get('pages', 'cart', 'cart')` reads that array, and the storefront calls `get_page_by_path()` on the slug it finds. If the key is missing, the lookup falls back to the key name itself — so a missing `cart` entry makes Ambikly look for a page at `/cart`.

Those resolved URLs are handed to the storefront JavaScript on every front-end page load, which is how the cart knows where the checkout is and the checkout knows where the thank-you page is.

::: warning There is no admin screen for this option
`ambikly_settings_pages` is written in exactly two places — the activation seed and the setup wizard's Pages step. No Settings tab reads it, edits it, or shows it to you. To change the mapping you edit the option directly, as described below.
:::

## Two writers, one rule

Both writers follow the same rule, and the rule is the reason a store sometimes ends up with `shop-2`.

**A page is only adopted if it already contains the matching shortcode.**

Here is what happens per page, in order:

1. **Already ours?** (wizard only) If the option already records a slug for this key, and that page exists, is not in the trash, and still contains the shortcode, stop. Nothing changes.
2. **An existing page with our shortcode?** Look up the bare slug — `shop`, `cart`, `checkout`, `account`, `thank_you`. If a page is there **and** its content contains the shortcode, adopt it: record its slug and stop.
3. **Otherwise, create a new page.** Publish a new page with the standard title and the shortcode, passing **no explicit slug**. WordPress then assigns a free one.

Step 3 is where `shop-2` comes from. If `/shop` is already taken by a page that does not contain `[ambikly_shop]` — very commonly a page another eCommerce plugin or your theme created — WordPress cannot give the new page the `shop` slug, so it appends a number. Ambikly records `shop-2` in the option and uses it.

This is deliberate. Adopting a page by slug alone would silently point your entire storefront at unrelated content. A URL you did not expect is a much smaller problem than a shop page that shows somebody else's text.

### You got a `shop-2` — now what

You have two good options.

**Option A — keep it.** `/shop-2` works perfectly. The store functions, the links resolve, nothing is broken. If the URL does not bother you, do nothing.

**Option B — free up the nice slug.** Decide what should own `/shop`:

<ol class="step-list">
  <li>Go to <span class="screen-path">Pages</span> and find the page currently sitting at <code>/shop</code>.</li>
  <li>If it belongs to a plugin you no longer use, trash it. If you still need it, edit it and change its slug to something else — <code>/old-shop</code>, say.</li>
  <li>Open Ambikly's own page — the one containing <code>[ambikly_shop]</code> — and change its slug from <code>shop-2</code> to <code>shop</code>.</li>
  <li>Update <code>ambikly_settings_pages</code> to match, using one of the methods below. Ambikly does not notice the rename on its own.</li>
</ol>

## Moving or renaming a store page

The page and the recorded slug must stay in sync. Change one and you must change the other, in this order.

<ol class="step-list">
  <li>Edit the page under <span class="screen-path">Pages</span> and change its slug. Keep the shortcode in the content.</li>
  <li>Update the matching key in <code>ambikly_settings_pages</code>.</li>
  <li>Load the storefront and click through Shop → Cart → Checkout to confirm the links resolve.</li>
</ol>

### Updating the option with WP-CLI

`wp option patch` edits one key inside the array without rewriting the rest:

```bash
# Point the shop key at a page whose slug is now "store"
wp option patch update ambikly_settings_pages shop store

# Check the result
wp option get ambikly_settings_pages --format=json
```

### Updating the option in code

Run this once from a mu-plugin or a snippet, then remove it:

```php
$pages = get_option( 'ambikly_settings_pages', [] );
$pages['shop'] = 'store'; // the page's new slug, not its title
update_option( 'ambikly_settings_pages', $pages );
```

The valid keys are `shop`, `cart`, `checkout`, `account` and `thank_you`. The value is always a page **slug** — the `post_name` — never a page ID, a title, or a full URL.

<div class="ui-warn"><strong>Careful:</strong> Two pages must never carry the same shortcode. If <code>[ambikly_checkout]</code> appears on both <code>/checkout</code> and an old duplicate, customers can reach a checkout that Ambikly does not consider canonical, and redirect gateways will return them to the wrong place. Trash the duplicate rather than unpublishing it.</div>

### Nesting a page under a parent

Nesting changes the slug path but not the `post_name`. A page moved under a parent has the URL `/store/shop/` while its `post_name` is still `shop`. Ambikly calls `get_page_by_path()`, which resolves the full path, so record the **full path** in the option in that case:

```php
$pages['shop'] = 'store/shop';
```

## Permalinks

The store pages are ordinary WordPress pages, so they follow your permalink structure. Products, categories, tags and brands get addresses of their own as soon as the site uses any structure other than Plain.

| Permalink setting | Store pages | Products and catalog pages |
|---|---|---|
| Post name (recommended), or any other non-plain structure | `/shop/`, `/cart/`, `/checkout/` | `/product/blue-mug/`, `/product-category/mugs/`, `/product-tag/gift/`, `/brand/acme/` |
| Plain | `/?page_id=42` | The shop page with `?ambikly_product=blue-mug` or `?category=4` |

Set the structure under <span class="screen-path">Settings → Permalinks</span>. Ambikly rebuilds its rewrite rules on its own (on activation, after an update, and when a base, the shop page or the product layout page changes), so you never need to flush permalinks by hand.

## Product and category addresses

Since Ambikly 1.2.1 a product lives at `/product/<slug>/`, a category at `/product-category/<slug>/`, a tag at `/product-tag/<slug>/` and a brand at `/brand/<slug>/`. There is no post type behind them. The address is matched by a rewrite rule, Ambikly checks that the product or term exists, and the shop page (or, for a product, the page you chose as the [product page layout](/page-builders#design-one-page-as-the-product-page)) draws it.

- **An address for a product or term that does not exist is a real 404**, sent before the theme draws anything.
- **Old links keep working.** With pretty permalinks on, the shop page opened with `?ambikly_product=`, `?category=`, `?tag=` or `?brand=` redirects with a 301 to the address that names it, and keeps every other argument (a sort order, a price filter, chosen options).
- **Category, tag and brand pages** get their own title, description and canonical address.
- **The product slug** comes from the product's **Web address (URL slug)** field in the editor. Changing it changes the address.

### Changing the bases

Set the four bases under <span class="screen-path">Ambikly → Settings → Permalinks</span>, which shows an example address for each. The same four fields are also in the **Ambikly store** section of the WordPress <span class="screen-path">Settings → Permalinks</span> screen. Leave a field empty for the default.

Before saving, Ambikly checks each base:

- A base with no letters or numbers, a base WordPress uses itself (such as `page`, `feed`, `wp-json` or your post category and tag bases), or a base another store address already uses is refused, and the old value is kept with a message that says why.
- A page of yours at the same path is pointed out: it still opens, but a page inside it would show the store instead.

When you change a base, links under the old one redirect (301) to the new one. Ambikly remembers the last five bases of each kind for this.

### For developers

The links Ambikly prints pass through `ambikly_product_permalink`, `ambikly_category_permalink` and `ambikly_term_permalink`. Return `false` from `ambikly_pretty_permalinks` to keep the query-string addresses on a site with pretty permalinks. See [Shortcodes → Product URLs](/shortcodes#product-urls) and [Hooks & filters](/developers/hooks).

## Checking your store pages

Five checks, all quick:

| Check | Where | What you want |
|---|---|---|
| All five exist and are published | <span class="screen-path">Pages</span> | Shop, Cart, Checkout, My Account, Order Received |
| Each has its shortcode | Edit each page | Exactly one Ambikly shortcode, and only on that page |
| The mapping matches | `wp option get ambikly_settings_pages` | Five keys, each holding a real slug |
| Links resolve | The storefront | Shop → product → Cart → Checkout without a 404 |
| No duplicates | <span class="screen-path">Pages</span>, search "Shop" | One page per shortcode |

If a store page shows its raw shortcode text instead of the store, the plugin is deactivated — the shortcodes are registered by Ambikly and unregistered with it.

If checkout redirects you back to the cart, or the thank-you page 404s, the recorded slug no longer matches a real page. Re-check the option.

More symptoms and fixes in [Troubleshooting](/troubleshooting).

## How the storefront behaves

These are the store-wide behaviors shoppers notice most, and where each is set.

### Shop filters

The Shop page (and the Shop with filters block or widget) has filters for **Category**, **Price** (Min and Max), **In stock only**, **On sale**, and any attribute from the <span class="screen-path">Products → Attributes</span> library marked as filterable (color attributes show their swatch). Chosen filters appear as chips above the grid, each with its own remove link, plus **Clear all**.

Where the filters sit is set under <span class="screen-path">Ambikly → Settings → Products &amp; inventory → Shop page → Shop filters</span>:

| Option | Layout |
|---|---|
| **Left sidebar** (default) | A column to the left of the products |
| **Above the products** | A panel above the grid |

On phones the filters always open from a **Filters** button, whichever you choose.

Every filter is a plain address parameter (`?category=4&min_price=10&in_stock=1&filter_color[]=red`), so a filtered shop can be reloaded, bookmarked and shared, and works with scripts turned off. With scripts on, filters apply as you change them. Without scripts, an **Apply** button does it. In catalog mode, a visitor who sees no prices gets no price filter or price sorting either. The Pro AJAX Filters add-on adds a [Shop filters](/page-builders#the-11-pro-widgets) widget that updates the products without a page load.

### After adding to cart

Set under <span class="screen-path">Ambikly → Settings → Checkout → Cart and checkout → After adding to cart</span>. It applies when a shopper adds a product from a product page or the shop.

| Option | What the shopper sees |
|---|---|
| **Stay on the page and show a notice** (default) | They stay where they are. A notice says what went in, such as "“Blue Mug” was added to your cart.", with a **View cart** link. |
| **Go to the cart page** | They are taken straight to the cart. |

Developers can change the choice per request with the `ambikly_after_add_to_cart` filter (`notice` or `cart`). The cart and checkout pages themselves are covered on [Cart & checkout](/cart-checkout).

### Floating cart button

When the theme's header has no Mini Cart block or widget, the storefront shows a round cart button in the corner, with the item count, as soon as the cart has something in it. It opens the same cart drawer as the Mini Cart. It does not appear on the cart, checkout or order received pages, or on any page that already shows a mini cart. The count is remembered on the shopper's device, so the button costs no extra request.

To turn it off, add this to your theme or a small plugin:

```php
add_filter( 'ambikly_floating_cart', '__return_false' );
```

### The bottom dock on phones

Everything Ambikly pins to the bottom of the screen shares one layer, the bottom dock: the floating cart button and, with Ambikly Pro, the floating currency switcher sit in a row, with Pro's sticky Add to cart bar under them. They are laid out together, so they cannot cover each other, and the dock keeps clear of the phone's safe area (the home indicator).

- **Nothing is hidden under it.** The page ends with a spacer as tall as the dock, in the color of the page's last background (usually the footer), so the last products and the footer can always be scrolled into view.
- **It stays out of the way while typing.** On a phone or tablet the dock steps aside while a form field has the focus, so the keyboard and the dock do not stack up.
- **At checkout** it sits above the Place order bar.

A control from another plugin can join the dock by carrying `data-ambikly-dock="float"` (a round button in the row) or `data-ambikly-dock="bar"` (a full-width bar).

### Coming back from a payment that did not go through

A shopper who cancels on the payment provider's page, or whose payment fails or times out, comes back to the cart with a notice that says so. The cart is still there.

| What happened | Notice |
|---|---|
| Cancelled | Payment was cancelled. Your cart is still here, so you can try again or choose another payment method. |
| Failed | Your payment did not go through. Please try again or choose another payment method. |
| Timed out | Your payment session expired. Please try again. |

The notice shows once. Reloading the page does not show it again.

## Customizing what the pages look like

Your levers, from lightest to heaviest:

- **Settings.** Accent color, button corners, the Buy now button and options on product cards, under <span class="screen-path">Settings → Storefront appearance</span>.
- **Block, widget and shortcode settings.** Column counts, product limits, which controls show. See [Blocks](/blocks), [Page builders](/page-builders) and [Shortcodes](/shortcodes).
- **Your own product page.** Design one page as the product page in any builder or the block editor. See [Page builders](/page-builders#design-one-page-as-the-product-page).
- **CSS.** The storefront stylesheet is enqueued as `ambikly-storefront`; override it from your theme.
- **Template copies.** Copy the product card, an email, the invoice or the packing slip into `yourtheme/ambikly/` and edit it. Copies made for an older version are flagged on the Plugins and Dashboard screens.
- **Filters and actions.** `ambikly_`-prefixed hooks throughout the storefront.

See [Themes & template overrides](/themes) and [Hooks & filters](/developers/hooks).

## Next

Your storefront is in place but empty. [Your first product](/first-product) walks through creating one physical and one digital product.
