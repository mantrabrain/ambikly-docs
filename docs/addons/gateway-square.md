---
title: "Square Payments"
description: "Card, Apple Pay, Google Pay and Cash App Pay payments on a Square-hosted page. Adds Square to Settings → Payments."
prev:
  text: "Software Licensing Pro"
  link: /addons/license-pro
next:
  text: "Sticky Add to Cart"
  link: /addons/sticky-add-to-cart
---

# Square Payments <span class="pro-pill">PRO</span>

> Card, Apple Pay, Google Pay and Cash App Pay payments on a Square-hosted page.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Square Payments</span></p>

## What it does

Adds Square to Settings → Payments. At checkout the buyer is sent to a Square payment link that carries a Square order for exactly what is owed. When they come back, the store reads the order from Square and its payment from the Payments API; only a completed payment for the right amount settles the order, and nothing in the return address decides the outcome. Square takes payments in the currency of the location, so the store currency must be the location's currency. Refunds go back through Square from the order screen, and with the webhook signature key set, refunds and disputes made in Square are recorded on the order.

## Capabilities

- Square-hosted payment page, so no card number reaches your store
- Cards, Apple Pay, Google Pay and Cash App Pay
- Order settled only on a completed Square payment for the right amount
- Full and partial refunds from the order screen
- Signed webhooks (HMAC-SHA256) record refunds and disputes made in Square
- Sandbox and Production environments
- Currencies of the countries Square takes cards in: USD, CAD, GBP, AUD, JPY and EUR

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Square Payments</strong> and switch it on. There is nothing else to install.</li>
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span> and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: a new payment option on the checkout page.</li>
</ol>

## Settings

After switching it on, set it up under <span class="screen-path">Ambikly → Settings → Payments</span>.

| Setting | What it controls |
| --- | --- |
| **Environment** | Under Settings → Payments, on the Square card. Sandbox (test payments) or Production (real payments). |
| **Access token** | Required. In the Square Developer Console, your application → Credentials. Use the sandbox token with Sandbox and the production token with Production. Stored masked. |
| **Location ID** | Required. In the Square Developer Console → Locations. Payments are made to this location, in its currency. |
| **Webhook signature key** | Shown on the webhook subscription in the Developer Console. Without it, refunds and disputes made in Square are not recorded in the store. Stored masked. |

## Where it appears

**On the storefront**

- a new payment option on the checkout page
- Square option at checkout: Pay by card, Apple Pay, Google Pay or Cash App Pay through Square
- Square-hosted payment page, then back to the order-received page

**In the admin**

- Settings → Payments, Square card — credentials, environment and the webhook URL to copy, with the events to subscribe to (payment.updated, refund.updated, dispute.created, dispute.state.updated)
- Refunds from the order screen, sent back through Square

## Third-party services

This add-on talks to:

- Square API

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly/v1/gateways/square/return`
- `POST /ambikly/v1/gateways/square/webhook`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_payment_gateways`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Can Square renew subscriptions?

No. A Square payment link does not keep the card on file for later charges, so Square is not offered for subscription products. Use a payment method that can renew, such as Stripe or PayPal, for those.

### Which currency does Square charge in?

The currency of the Square location you enter. Set your store currency to match it.

### Do I need the webhook?

Payments are confirmed when the buyer returns either way. Without the webhook signature key, refunds and disputes made in Square's own dashboard are not recorded in the store.

### Where do I enter the credentials?

Under Settings → Payments, on the Square card, not in the add-on's own panel. Switch the add-on on under Ambikly → Add-ons first; the card then appears there with its fields, its webhook URL and a switch to turn the payment method on.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Square Payments is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
