---
title: "Dynamic Pricing"
description: "Rule-based discounts and fees: tiered, role-based, by payment method, coupon or country, BOGO and scheduled. A rule engine over the cart."
prev:
  text: "Download Analytics"
  link: /addons/download-analytics
next:
  text: "Flash Sales"
  link: /addons/flash-sales
---

# Dynamic Pricing <span class="pro-pill">PRO</span>

> Rule-based discounts and fees: tiered, role-based, by payment method, coupon or country, BOGO and scheduled.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Dynamic Pricing</span></p>

## What it does

A rule engine over the cart. Active rules that are inside their date window and under their usage limit are checked in priority order against the cart, the customer, the address and the payment method. Discount rules reduce the price before tax, so only the discounted lines' tax goes down; fee rules add a charge instead, such as a payment-method surcharge or a small-order fee, kept as its own order line and taxed when the rule says so. Rules target everything, specific products, categories, tags or brands, and are either combinable or exclusive. Product pages can list the offers a product qualifies for, including a buy-more-save-more table. Usage limits are enforced atomically when the order is saved.

## Capabilities

- Discount types: percent, fixed amount, fixed price and buy X get Y
- Fee types: fixed fee, percentage fee and per-item fee, optionally taxed with a tax class
- Conditions: subtotal range, minimum quantity, user roles, signed in, exclude sale items
- Conditions on payment method, applied coupon codes, billing or shipping country and particular customer emails
- Targets: whole cart, products, categories, tags or brands, with exclusions
- Discounts are pre-tax and attributed to the lines they came off
- Tier rules on the same target keep only the best qualifying tier; only covered items count toward a rule's quantity
- Exclusive rules take the largest discount; combinable rules keep the best per scope
- Usage limit enforced atomically, so a rule can't be over-redeemed by concurrent checkouts
- Offers listed under the price on product pages, with a buy-more-save-more table
- Respects Flash Sales windows when excluding sale items

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Dynamic Pricing</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: offers and quantity tiers under the price on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Dynamic Pricing</span>.

| Setting | What it controls |
| --- | --- |
| **Show offers on product pages** | Lists the rules that cover the product, such as 10% off or a buy-more-save-more table, under its price. Rules that depend on the cart total, a coupon, the address or the payment method are not shown. On by default. |
| **Work out discounts on** | Decides what a percentage is taken from when a rule covers some products only. Default “Only the items a rule matches”. |

## Where it appears

**On the storefront**

- Offers and quantity tiers under the price on product pages
- Discount line in cart and checkout totals, labeled with the rule name
- Fee line in cart and checkout totals for fee rules

**In the admin**

- Pricing rules list, create, edit, delete
- Activate or deactivate a rule
- Rule-builder metadata (discount types, statuses, user roles)

## For developers

**REST routes**

- `GET /ambikly-pro/v1/pricing-rules`
- `POST /ambikly-pro/v1/pricing-rules`
- `GET /ambikly-pro/v1/pricing-rules/meta`
- `GET /ambikly-pro/v1/pricing-rules/{id}`
- `PUT /ambikly-pro/v1/pricing-rules/{id}`
- `DELETE /ambikly-pro/v1/pricing-rules/{id}`
- `POST /ambikly-pro/v1/pricing-rules/{id}/activate`
- `POST /ambikly-pro/v1/pricing-rules/{id}/deactivate`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_cart_discount`
- `ambikly_cart_line_discounts`
- `ambikly_cart_totals`
- `ambikly_cart_fees`
- `ambikly_product_detail_body`
- `ambikly_order_created`
- `ambikly_checkout_order_saved`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### How do stacked tier rules behave?

Rules on the same target keep only the single best discount rather than summing, so a customer who qualifies for both a 5+ and a 10+ tier gets the 10+ tier. Rules with different scopes still stack.

### Can a rule add a charge instead of a discount?

Yes. Fee rules add a fixed, percentage or per-item charge, for example a surcharge for one payment method or a fee on small orders. The fee is its own order line, taxed when the rule says so, and refunded like any other line.

### What does making a rule exclusive do?

If an exclusive rule matches, no other rule applies; among several exclusive matches, the largest discount wins.

### Which offers show on the product page?

Rules that cover the product and depend only on it, such as 10% off or quantity tiers. Rules that depend on the cart total, a coupon, the address, the payment method or a customer email are not shown there.

### Can a usage limit be exceeded by concurrent checkouts?

No. The increment is guarded by the limit; if it was exhausted in between, the order is stopped and the customer asked to review their cart.

## Works well with

[Flash Sales](/addons/flash-sales) · [Gift Cards](/addons/gift-cards) · [Store Credit Wallet](/addons/store-credit) · [Order Bumps](/addons/order-bumps)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Dynamic Pricing is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
