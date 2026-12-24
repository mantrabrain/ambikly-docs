---
title: "Order Bumps"
description: "One-click add-on offers on the checkout page, variations included, to lift average order value. Bump offers carry targeting conditions and an optional schedule; the eligible…"
prev:
  text: "One Page Checkout"
  link: /addons/one-page-checkout
next:
  text: "Paddle Payments"
  link: /addons/gateway-paddle
---

# Order Bumps <span class="pro-pill">PRO</span>

> One-click add-on offers on the checkout page, variations included, to lift average order value.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Order Bumps</span></p>

## What it does

Bump offers carry targeting conditions and an optional schedule; the eligible ones for the current cart are shown above the order summary on the checkout page. An offer can be a simple product or one chosen variation of a variable product. Accepting adds the product to the cart at a server-resolved price, so it flows through totals, tax, payment and fulfillment like any other line. Eligibility is re-checked at accept time and again on every cart change: a bump line the cart no longer earns is taken back, and the discounted price applies to one unit only.

## Capabilities

- Discount types: percent off, fixed amount off, or a fixed bump price
- Offer a simple product or one chosen variation of a variable product
- Targeting by subtotal range and by product or category, with a start and end
- Hides bumps whose product is already in the cart; priority ordered
- Price always resolved server-side; the client never supplies it
- Eligibility re-validated at accept time and on every cart change
- Bump lines held to one unit at the bump price
- Configurable number of offers shown at checkout
- Accept is idempotent; decline removes the line
- No offers in catalog mode, where prices are hidden

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Order Bumps</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: bump offers above the checkout order summary.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Order Bumps</span>.

| Setting | What it controls |
| --- | --- |
| **Offers shown at checkout** | The most order bumps one customer is shown at a time. Default 3. |

## Where it appears

**On the storefront**

- Bump offers above the checkout order summary

**In the admin**

- Order bumps, list, create, edit, delete, with product or variation, discount, conditions, schedule and priority

## For developers

**REST routes**

- `GET /ambikly-pro/v1/order-bumps`
- `POST /ambikly-pro/v1/order-bumps`
- `GET /ambikly-pro/v1/order-bumps/{id}`
- `PUT /ambikly-pro/v1/order-bumps/{id}`
- `DELETE /ambikly-pro/v1/order-bumps/{id}`
- `GET /ambikly-pro/v1/checkout/order-bumps`
- `POST /ambikly-pro/v1/checkout/order-bumps/{id}/accept`
- `DELETE /ambikly-pro/v1/checkout/order-bumps/{id}/decline`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_cart_totals`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Can I offer a variation of a variable product?

Yes. A bump on a variable product names the variation it offers, and its price, stock and name are what the shopper sees and buys. Saving a variable-product bump without a variation is refused.

### Can a buyer tamper with the bump price?

No. The accept endpoint refuses a client-supplied price and resolves it server-side from the bump record.

### What if the cart changes after a bump was accepted?

Every cart change re-checks the bump. If the cart no longer meets its conditions, the bump line is taken back, and a quantity above one is held to one unit at the bump price.

### Is this a second checkout step?

No. Accepting adds the product to the existing cart, so it flows through the same totals, tax and payment.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Post-purchase Upsells](/addons/post-purchase-upsells) · [Dynamic Pricing](/addons/dynamic-pricing)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Order Bumps is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
