---
title: "Post-purchase Upsells"
description: "A one-click add-on offer on the order-received page, charged to the card already on file. When an order is paid, the first matching offer is cached with a single-use token…"
prev:
  text: "Popup Campaigns"
  link: /addons/popup-campaigns
next:
  text: "Product Badges"
  link: /addons/product-badges
---

# Post-purchase Upsells <span class="pro-pill">PRO</span>

> A one-click add-on offer on the order-received page, charged to the card already on file.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Post-purchase Upsells</span></p>

## What it does

When an order is paid, the first matching offer is cached with a single-use token and shown on the order-received page to the verified order owner. The offer places itself inside the store's own order-received page, so no shortcode is needed; switch that off to place it yourself with the [ambikly_upsell_offer] shortcode. Offers are made only for orders paid by card through Stripe, the one payment method that can add a charge with no new checkout. Accepting re-validates everything live, charges the card for the difference with an idempotency key, appends the line item to the same order, decrements stock and records the transaction. An offer can be a variable product's chosen variation.

## Capabilities

- Places itself on the order-received page, with no shortcode needed
- Triggers: always, order total minimum, or order contains a category
- An offer can name one variation of a variable product, with its own price, stock, image and name
- Single-use accept token with a countdown for how long the offer stays open
- Viewer verified as the order owner before the token is rendered
- Per-order lock plus a deterministic idempotency key, so no double charges
- Offer, product and price re-derived live at accept time
- Decline invalidates the token immediately
- Stock decremented atomically on accept
- Editable heading and text under it; a single switch pauses every offer

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Post-purchase Upsells</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: upsell offer on the order-received page, placed automatically.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Post-purchase Upsells</span>.

| Setting | What it controls |
| --- | --- |
| **Show upsell offers** | Turn off to pause every offer and keep them saved. On by default. |
| **An offer stays open for** | How long the customer has to accept before the offer's token expires. Default 15 minutes. |
| **Show the offer on the order received page** | Turn off to place it yourself with the [ambikly_upsell_offer] shortcode. Offers are made only for orders paid by card through Stripe, the one payment method that can add a charge with no new checkout. On by default. |
| **Offer heading** | The heading shown above the offer. Default “Wait! Add this to your order”. |
| **Text under the heading** | A short line under the offer heading. Default “One click. Same card on file. No new shipping.” |

## Where it appears

**On the storefront**

- Upsell offer on the order-received page, placed automatically
- [ambikly_upsell_offer] shortcode for placing it yourself

**In the admin**

- Upsell offers, product or variation, discount, trigger, priority, enabled

## Third-party services

This add-on talks to:

- Stripe additional charge on the saved card

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `POST /ambikly-pro/v1/upsell/accept`
- `POST /ambikly-pro/v1/upsell/decline`
- `GET /ambikly-pro/v1/upsell-offers`
- `POST /ambikly-pro/v1/upsell-offers`
- `GET /ambikly-pro/v1/upsell-offers/{id}`
- `PUT /ambikly-pro/v1/upsell-offers/{id}`
- `DELETE /ambikly-pro/v1/upsell-offers/{id}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_paid`
- `do_shortcode_tag`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need to add a shortcode to the order-received page?

No. The offer places itself on the store's order-received page. Turn "Show the offer on the order received page" off only if you want to position it yourself with [ambikly_upsell_offer].

### Which payment methods can take an upsell?

Orders paid by card through Stripe. It is the one payment method that can add a charge to the same order with no new checkout, so other orders are not shown an offer.

### Does the customer re-enter payment details?

No. Accepting charges the card on file for the difference and appends a line to the same order.

### Can a double-click charge twice?

No. The charge is serialized by a per-order lock and carries a deterministic idempotency key.

### Can someone see another customer's offer?

No. The viewer is authorized with the same check the order-received page uses.

## Works well with

[Order Bumps](/addons/order-bumps) · [Loyalty Points](/addons/loyalty-points)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Post-purchase Upsells is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
