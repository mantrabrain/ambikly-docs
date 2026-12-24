---
title: "Recently Viewed"
description: "Keeps a list of the products a visitor has already looked at and brings them back as they browse. A small tracker script runs on storefront pages."
prev:
  text: "Quick View"
  link: /addons/quick-view
next:
  text: "Shipment Tracking"
  link: /addons/shipment-tracking
---

# Recently Viewed <span class="pro-pill">PRO</span>

> Keeps a list of the products a visitor has already looked at and brings them back as they browse.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Recently Viewed</span></p>

## What it does

A small tracker script runs on storefront pages. On a product page it moves the current product to the front of an ambikly_recent cookie that lasts 30 days and holds up to your maximum. Nothing is stored on the server. Because the page itself is the same for every visitor, a full-page cache can keep it: the server prints an empty, hidden section, a few bytes of inline script read the cookie as the page loads and reserve space with one placeholder card per product, so nothing below it moves, and the cards are then fetched from the public GET /ambikly-pro/v1/recently-viewed route and drawn with the storefront's own product card. The product being viewed is left out of its own list. The section appears at the foot of product pages, through the [ambikly_recently_viewed] shortcode, or wherever a theme calls the ambikly_recently_viewed action. Signing out deletes the cookie.

## Capabilities

- History kept in a 30-day first-party cookie, never on the server
- Separate limits for how many products are remembered and how many are shown
- Works with full-page caching; space is reserved before the cards arrive, so the page does not jump
- Cards use the storefront's own product card, with prices, ratings and price ranges
- Current product excluded from its own page
- Full-width section at the foot of product pages, up to four cards, or placed by hand
- Shortcode attributes for count, heading and columns (1 to 6)
- Cookie cleared on sign-out for shared computers
- Only published products are shown, in the order they were viewed

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Recently Viewed</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: recently viewed section at the foot of product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Recently Viewed</span>.

| Setting | What it controls |
| --- | --- |
| **Products remembered per visitor** | How many product ids the cookie keeps, newest first. Default 12. |
| **Products shown** | How many cards the shortcode shows by default. The product-page section shows at most four. Default 6. |
| **Show on product pages** | Adds the section under every product. Turn off to place it yourself with the [ambikly_recently_viewed] shortcode. On by default. |
| **Section heading** | The title above the section. Leave empty for no heading. Default “Recently viewed”. |

## Where it appears

**On the storefront**

- Recently viewed section at the foot of product pages
- [ambikly_recently_viewed] shortcode with count, heading and columns attributes
- do_action('ambikly_recently_viewed') for theme templates

**In the admin**

- Limits, heading and the product-page switch in the add-on settings panel

## When to use it

### Comparison shoppers on fashion stores

A clothing store's visitors open several dresses before deciding. At the foot of each product page the Recently viewed row brings back the earlier options in order, letting them return to a favorite without pressing back repeatedly.

### Returning visitors within a month

A gift store's shoppers browse, leave and come back a week later. Because the cookie lasts 30 days, the shortcode on the home page shows what they looked at last time, picking up where they stopped.

### Theme templates with custom layouts

A store with a custom theme calls do_action('ambikly_recently_viewed') in its footer template. The section appears with the configured heading and column count, styled by the theme, with no template logic of its own.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/recently-viewed`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_recently_viewed`
- `ambikly_storefront_content_shortcodes`
- `wp_logout`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Is browsing history stored on the server?

No. Product ids live in an ambikly_recent cookie in the shopper's browser, capped at your maximum and expiring after 30 days. The server is only asked for the cards of those ids, and nothing is written to your database.

### Does it work with a page cache?

Yes. Every visitor gets the same page, with an empty section that is filled in the browser from the visitor's own cookie. The space is reserved as the page loads, so the layout does not shift when the cards arrive.

### What happens on a shared or kiosk computer?

The add-on deletes the cookie when a customer signs out, so the next person does not inherit their history. Guests who never sign in keep the cookie until it expires after 30 days or they clear it.

### Can I control how many products are shown and in how many columns?

Yes. The shortcode accepts count, heading and columns attributes, with columns between 1 and 6, and the settings set the defaults. The section under product pages shows at most four cards in one row, to match the related-products row above it.

## Works well with

[Frequently Bought Together](/addons/ai-recommendations) · [Wishlist](/addons/wishlist) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Recently Viewed is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
