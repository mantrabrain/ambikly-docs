---
title: "Store Credit Wallet"
description: "A per-customer wallet for refunds, goodwill and promotions, spendable at checkout. Every change to a customer's credit is a row in an append-only ledger, and the balance is…"
prev:
  text: "Sticky Add to Cart"
  link: /addons/sticky-add-to-cart
next:
  text: "Subscriptions"
  link: /addons/subscriptions
---

# Store Credit Wallet <span class="pro-pill">PRO</span>

> A per-customer wallet for refunds, goodwill and promotions, spendable at checkout.

<p><strong>Category:</strong> Customer · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Store Credit Wallet</span></p>

## What it does

Every change to a customer's credit is a row in an append-only ledger, and the balance is the running sum. Staff see a customer's balance and history on a Store credit tab of the customer's edit screen and can add or take away credit with a note; adjustments need the finance permission, cannot take a balance below zero, and are written to the Audit Log. Signed-in customers apply credit at checkout; the amount is noted on the order when it is created and taken from the wallet under a per-customer lock, checked again against the live balance, so the same credit cannot pay for two orders. Credit goes back to the wallet when an order is canceled, fails or is fully refunded. For orders paid by bank transfer or cash on delivery, a refund can be issued as store credit instead, and the refund email says so. Customers see their balance and history on a Store credit account tab, which appears once they have any credit activity.

## Capabilities

- Append-only ledger, so every grant and spend can be traced
- Apply and remove credit at checkout, for signed-in customers
- Per-customer lock and a fresh balance check before credit is taken
- Credit restored when an order is canceled, fails or is fully refunded
- A failed order that relied on credit no longer in the balance cannot be paid again
- Refund to store credit for payment methods that cannot send money back, with the refund email saying so
- Minimum balance before credit can be used at checkout
- Staff balance, history and adjustments on the customer's edit screen
- Adjustments need the finance permission, never go below zero, and are recorded in the Audit Log
- Kept and spent in the store currency; not offered while a shopper pays in another currency with Multi-Currency

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Store Credit Wallet</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: apply and remove store credit at checkout.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Store Credit Wallet</span>.

| Setting | What it controls |
| --- | --- |
| **Refund to store credit when the payment cannot be sent back** | Applies to orders paid by bank transfer or cash on delivery. Off by default. |
| **Smallest balance that can be used at checkout** | In your store currency. A customer with less credit than this cannot apply it yet. Default 1. |

## Where it appears

**On the storefront**

- Apply and remove store credit at checkout
- "Store credit applied" line in the cart totals
- Store credit tab in the customer account with balance and history, shown once there is activity
- [ambikly_store_credit_balance] shortcode

**In the admin**

- Store credit tab on the customer edit screen with balance, history and adjustments
- Refund to store credit on eligible orders

## For developers

**REST routes**

- `POST /ambikly-pro/v1/cart/store-credit`
- `DELETE /ambikly-pro/v1/cart/store-credit`
- `GET /ambikly-pro/v1/store-credit`
- `POST /ambikly-pro/v1/store-credit/adjust`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_cart_totals`
- `ambikly_order_created`
- `ambikly_order_paid`
- `ambikly_order_status_changed`
- `ambikly_order_refunded`
- `ambikly_order_pay_state`
- `ambikly_refund_smart_tags`
- `ambikly_account_tabs`
- `ambikly_account_tab_store-credit`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Will a refund pay the customer twice?

No. Refund to store credit is offered only for payment methods that cannot send the money back, such as bank transfer or cash on delivery, where crediting the wallet is the refund.

### Can the same balance be spent on two orders at once?

No. Before credit is taken it is checked again against the live balance inside a per-customer lock, so two checkouts at the same moment cannot both spend it.

### Where does credit come from?

Staff adjustments on the customer's edit screen, refunds on payment methods that cannot send money back, and any other add-on that writes a ledger row.

### Does store credit work with Multi-Currency?

Credit is a balance in your store currency, so it is used when the shopper pays in the store currency. While a shopper has chosen another currency, credit is not offered at checkout.

## Works well with

[Gift Cards](/addons/gift-cards) · [Loyalty Points](/addons/loyalty-points) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Store Credit Wallet is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
