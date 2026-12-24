---
title: "Wishlist"
description: "Lets shoppers save favorites, share the list by link and add it all to the cart. Works for guests, and the list follows them when they sign in. Adds a heart button to product…"
prev:
  text: "Subscriptions"
  link: /addons/subscriptions
next:
  text: "Developer overview"
  link: /developers/
---

# Wishlist <span class="pro-pill">PRO</span>

> Lets shoppers save favorites, share the list by link and add it all to the cart. Works for guests, and the list follows them when they sign in.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Wishlist</span></p>

## What it does

Adds a heart button to product cards and a Save button to product pages through the card and detail action filters, backed by the free plugin's ambikly_wishlists and ambikly_wishlist_items tables. Signed-in customers are identified by their account and guests by the store session, when guest wishlists are on; when they are off, the heart links signed-out visitors to the sign-in page. Saving or removing shows a notice with a link to the list. When a guest signs in, their list moves to their account, without duplicates if the account already has one. The list lives on a Wishlist tab of the customer account, optionally with the item count, and in the [ambikly_wishlist] shortcode, with each item's image, current price and Add to cart; a saved variation shows its own price and picture. A signed-in customer can share the list: a link with a random 32-character token opens a read-only copy that anyone can browse and add to their own cart, the page is kept out of search engines, and Stop sharing kills the link. Add all to cart puts every item that can go straight in (in stock, a simple product or a saved variation) into the cart in one step and names the ones it left out.

## Capabilities

- Heart button on product cards and a Save button on product pages
- Guest wishlists through the store session, with a switch to require sign-in
- Guest list moved into the account on sign-in, without duplicates
- Duplicate-safe saves for products and variations; up to 200 items per list
- Saved notice with a View wishlist link
- Share link with a random token: read-only, not indexed by search engines, and revoked by Stop sharing
- Add all to cart from your own list or a shared one, naming items that need options or are out of stock
- Wishlist account tab with an optional item count, and the [ambikly_wishlist] shortcode
- Saved variations show their own price and image
- No wishlist request for guests who have nothing saved

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Wishlist</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: heart toggle on product cards and save button on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Wishlist</span>.

| Setting | What it controls |
| --- | --- |
| **Let guests keep a wishlist** | Visitors who are not signed in can save products. The list moves to their account when they sign in. On by default. |
| **Show the number of saved items in My Account** | Shown next to the Wishlist tab. On by default. |

## Where it appears

**On the storefront**

- Heart toggle on product cards and Save button on product pages
- Wishlist tab on the customer account page
- [ambikly_wishlist] shortcode
- Add to cart on each saved item, and Add all to cart
- Share and Stop sharing controls with Copy link
- Read-only shared wishlist page

## When to use it

### Gift shopping before the holidays

A toy store's visitors browse weeks ahead and save candidates without creating an account. When they register at checkout time, the guest list moves into their new account automatically, so nothing they saved over those weeks is lost.

### A list for someone else to buy from

A customer saves the items they would like for a birthday and shares the link with family. Relatives open the read-only list, press Add all to cart, and check out with everything that is in stock, without needing an account of their own.

### Variation-specific favorites

A store selling prints in several sizes saves the chosen variation with the product. The wishlist then shows that size's own price and image rather than the parent's, so the shopper sees exactly what they picked when they come back.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/wishlist`
- `POST /ambikly-pro/v1/wishlist/items`
- `DELETE /ambikly-pro/v1/wishlist/items/{id}`
- `POST /ambikly-pro/v1/wishlist/share`
- `DELETE /ambikly-pro/v1/wishlist/share`
- `POST /ambikly-pro/v1/wishlist/add-all`
- `GET /ambikly-pro/v1/wishlist/shared/{token}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_account_tabs`
- `ambikly_account_tab_wishlist`
- `ambikly_product_card_actions`
- `ambikly_product_detail_actions`
- `ambikly_storefront_content_shortcodes`
- `wp_login`
- `pre_do_shortcode_tag`
- `pre_render_block`
- `wp_robots`
- `init`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does the wishlist work for guests?

Yes, when Let guests keep a wishlist is on. Guests are identified by the store session, and their list lasts as long as that session. With the setting off, the heart takes signed-out visitors to the sign-in page instead.

### Do guests keep their wishlist after they sign up or sign in?

Yes. On sign-in the guest list is looked up for the current session. If the account has no list yet, the guest list becomes the account's; otherwise each guest item is moved across unless the account already has that product or variation.

### How does sharing work?

A signed-in customer presses Share on their wishlist and gets a link with a random 32-character token. Anyone with the link sees the list read-only and can add its items to their own cart; nobody can change it. Stop sharing clears the token, so the old link stops working and a new one is different. Shared pages are marked noindex.

### What does Add all to cart add?

Every item that can go straight into the cart: in stock, and either a simple product or a saved variation. Items that need options chosen on their page, or are out of stock, are left out and named in the notice.

### Can the same product be added to a wishlist twice?

No. Before saving, the add route checks for an existing row with the same product and variation, so double clicks, retries or two open tabs cannot create duplicates.

## Works well with

[Quick View](/addons/quick-view) · [Product Compare](/addons/compare) · [Social Login](/addons/social-login) · [Recently Viewed](/addons/recently-viewed)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Wishlist is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
