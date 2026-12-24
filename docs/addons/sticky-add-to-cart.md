---
title: "Sticky Add to Cart"
description: "Pins an Add to cart bar to the screen once the real button scrolls out of view. On the single-product page the add-on loads a small script and stylesheet and nothing else…"
prev:
  text: "Square Payments"
  link: /addons/gateway-square
next:
  text: "Store Credit Wallet"
  link: /addons/store-credit
---

# Sticky Add to Cart <span class="pro-pill">PRO</span>

> Pins an Add to cart bar to the screen once the real button scrolls out of view.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Sticky Add to Cart</span></p>

## What it does

On the single-product page the add-on loads a small script and stylesheet and nothing else; there are no REST routes and no database writes. The script finds the page's real Add to cart button, reads the title and price from the page, and builds a bar fixed to the top or bottom of the screen. An IntersectionObserver shows the bar once the original button scrolls out of view, and MutationObservers keep the bar's price and state matched to the page as the shopper picks options. While options are still to be chosen the bar says Select options and takes the shopper to the first one left; once the product can be bought, clicking the bar scrolls to and clicks the real button, so every existing cart rule and hook still runs.

## Capabilities

- Bar fixed to the top or bottom of the screen
- Appears only when the real button scrolls off screen
- Phones-only mode for screens up to 767 px wide
- Optional live price mirrored from the page as variations change
- Select options state that scrolls to and focuses the first option not yet chosen
- Disabled state when the chosen combination cannot be bought
- Click forwards to the original button, so cart rules and hooks run
- Loads only on single-product pages; the ambikly_is_product_context filter opts other pages in
- Uses the storefront's primary button styling

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Sticky Add to Cart</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: pinned bar with product title, price and add to cart or select options on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Sticky Add to Cart</span>.

| Setting | What it controls |
| --- | --- |
| **Where the bar sits** | Top or bottom of the screen. Default “Bottom of the screen”. |
| **Show on phones only** | Hides the bar on screens wider than 767 px. Off by default. |
| **Show the price in the bar** | Mirrors the product page's current price, following the chosen variation. On by default. |

## Where it appears

**On the storefront**

- Pinned bar with product title, price and Add to cart or Select options on product pages

## When to use it

### Long-form product pages

A skincare store writes detailed ingredient and usage sections below the fold. Once the shopper scrolls past the buy box, the bar keeps the price and Add to cart in view, so finishing the article does not mean scrolling back up to buy.

### Mobile shoppers on variable products

A footwear store turns on phones only. A shopper reading reviews taps the bar at the bottom of the screen before choosing a size; the page scrolls to the size picker, and after a size is chosen the bar shows its price and adds it.

### Stores with tall image galleries

A furniture store's product pages open with several large photos. The bar appears as soon as the original button leaves the screen, so a shopper who has decided from the images can buy without hunting for the button.

## For developers

**Core hooks it listens to**

- `wp_enqueue_scripts`
- `ambikly_is_product_context`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Can I show the sticky bar only on phones?

Yes. Turn on Show on phones only and the script does nothing on screens wider than 767 px, so desktop visitors see the normal page with no bar markup added.

### What does the bar do before a size or color is picked?

It reads Select options. Clicking it scrolls to the first option the shopper has not chosen yet and puts the keyboard focus there. Once every option is chosen it turns back into Add to cart, with that variation's price.

### Will the sticky bar appear on my custom product template?

By default it loads only on the store's single-product page. Return true from the ambikly_is_product_context filter to load it elsewhere; the script still needs the storefront's Add to cart button on the page, otherwise it does nothing.

### Does clicking the bar bypass any cart logic?

No. The bar scrolls the original Add to cart button into view and clicks it 200 ms later, so quantity, variation choice, stock checks and any analytics on that button behave exactly as if it had been clicked directly.

## Works well with

[Advanced Variations](/addons/advanced-variations) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Sticky Add to Cart is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
