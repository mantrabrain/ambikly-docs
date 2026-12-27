---
title: "Loyalty Points"
description: "Customers earn points on paid orders, for signing up and for reviews, and redeem them as a cart discount. An append-only ledger makes every credit and debit auditable, with…"
prev:
  text: "Live Shipping Rates & Labels"
  link: /addons/shippo
next:
  text: "Multi-Currency"
  link: /addons/multi-currency
---

# Loyalty Points <span class="pro-pill">PRO</span>

> Customers earn points on paid orders, for signing up and for reviews, and redeem them as a cart discount.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Loyalty Points</span></p>

## What it does

An append-only ledger makes every credit and debit auditable, with balances derived by walking batches oldest-first so expiry only removes genuinely expired points. Points are awarded when an order is paid, on the goods after discounts by default (not tax, shipping or fees), or on the whole order total if you prefer. Optional welcome points for creating an account and points for a published product review are each awarded once. Product pages can show how many points a purchase earns. Redemption is applied through the cart totals and the points are taken as soon as the order exists, under a per-customer lock. Refunds and cancellations reverse both earning and redemption, once.

## Capabilities

- Append-only ledger with oldest-first batch expiry
- Earn rate per 1.00 spent, on the goods only by default or on the whole order total
- Points for creating an account, given once per account
- Points for a published product review, once per product per customer, optionally only for verified buyers
- "Earn N points" line under the price on product pages
- Value per point, a minimum to spend at once and a maximum share of the order points may cover
- Points taken when the order is created, under a per-customer lock, so they can't be spent twice
- An accepted post-purchase upsell tops up the order's points
- Refunds and cancellations reverse earnings and credit redeemed points back, idempotently
- Points account tab with balance, its value and every movement; manual adjustment needs the finance permission

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Loyalty Points</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: "earn n points" line on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Loyalty Points</span>.

| Setting | What it controls |
| --- | --- |
| **Points earned for each 1.00 spent** | At 1, an order of 50.00 earns 50 points. Default 1. |
| **Points are earned on** | Tax and shipping are not something a customer chose to buy, so most stores give points on the goods only. Default “The goods, after discounts (not tax or shipping)”. |
| **Show "Earn N points" on product pages** | On by default. |
| **Points for creating an account** | Given once per account. 0 turns this off. Default 0 points. |
| **Points for a product review** | Given when the review is published, once per product for each customer. 0 turns this off. Default 0 points. |
| **Only for reviews of products the customer bought** | On by default. |
| **Value of one point** | In your store currency. At 0.01, 100 points take 1.00 off an order. Default 0.01. |
| **Fewest points that can be spent at once** | Default 100 points. |
| **Most of an order that points can pay for** | 0 means no limit. Default 50%. |
| **Points expire after** | 0 means they never expire. Default 365 days. |

## Where it appears

**On the storefront**

- "Earn N points" line on product pages
- Points tab in My Account
- [ambikly_loyalty_balance] shortcode
- Apply or remove points in the cart and checkout, with a redemption line in the totals

**In the admin**

- Manual points adjustment, limited to staff with the finance permission
- Per-customer balance and history

## For developers

**REST routes**

- `POST /ambikly-pro/v1/cart/loyalty`
- `DELETE /ambikly-pro/v1/cart/loyalty`
- `GET /ambikly-pro/v1/loyalty/balance`
- `GET /ambikly-pro/v1/loyalty/history`
- `POST /ambikly-pro/v1/loyalty/adjust`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_created`
- `ambikly_order_paid`
- `ambikly_order_status_changed`
- `ambikly_order_refunded`
- `ambikly_order_pay_state`
- `ambikly_cart_totals`
- `ambikly_review_submitted`
- `ambikly_review_approved`
- `ambikly_product_detail_body`
- `ambikly_upsell_accepted`
- `ambikly_account_tabs`
- `ambikly_storefront_content_shortcodes`
- `user_register`
- `init`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Are points earned on shipping and tax?

Not by default. Points are earned on the goods after discounts, not on tax, shipping or fees. You can switch to the whole order total in the settings.

### Can I reward sign-ups and reviews?

Yes. Set a number of points for creating an account and for a product review; 0 turns either off. Review points are given when the review is published, once per product for each customer, and by default only for products the customer bought.

### Do points expire?

Optionally, after the number of days you set. Expiry is applied per earn batch, oldest first, so spending old points never wrongly expires newer ones.

### Can a customer redeem the same points on two orders?

No. Points are taken as soon as the order is created, inside a per-customer lock, so a second unpaid order can't spend them again.

### How much of an order can points cover?

Up to the maximum share you set (default 50%), and never more than the cart total. 0 means no limit.

## Works well with

[Store Credit Wallet](/addons/store-credit) · [Gift Cards](/addons/gift-cards) · [Post-purchase Upsells](/addons/post-purchase-upsells)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Loyalty Points is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
