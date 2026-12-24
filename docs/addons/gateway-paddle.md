---
title: "Paddle Payments"
description: "Sell through Paddle as merchant of record: Paddle's checkout takes the payment and handles sales tax and VAT. Adds Paddle Billing to Settings → Payments."
prev:
  text: "Order Bumps"
  link: /addons/order-bumps
next:
  text: "PDF Stamping"
  link: /addons/pdf-stamping
---

# Paddle Payments <span class="pro-pill">PRO</span>

> Sell through Paddle as merchant of record: Paddle's checkout takes the payment and handles sales tax and VAT.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Paddle Payments</span></p>

## What it does

Adds Paddle Billing to Settings → Payments. A Paddle transaction is created through the API for exactly what the order owes, and the buyer pays it in Paddle's overlay checkout, opened by Paddle.js on a page of the store's own. Paddle is the merchant of record and sells with tax included in the price, so the buyer pays exactly what the order says and Paddle handles sales tax and VAT. The order only moves on the transaction as read back from Paddle's API. Refunds are Paddle adjustments, full or partial, which Paddle reviews before paying out; the order notes when a refund is pending review and you are told if Paddle rejects it. Paddle only opens its checkout on an approved website, so your store address must be approved in Paddle.

## Capabilities

- Paddle as merchant of record, handling sales tax and VAT
- Cards, PayPal, Apple Pay and Google Pay in Paddle's overlay checkout
- Order settled only on the transaction as read back from Paddle
- Full and partial refunds from the order screen, as Paddle adjustments
- Order note when Paddle reviews a refund, and a notice if it is rejected
- Signed webhooks (Paddle-Signature, HMAC-SHA256, checked within five seconds)
- Paddle's minimum charge per currency respected
- Sandbox and Live environments; over 30 currencies

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Paddle Payments</strong> and switch it on. There is nothing else to install.</li>
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span> and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: a new payment option on the checkout page.</li>
</ol>

## Settings

After switching it on, set it up under <span class="screen-path">Ambikly → Settings → Payments</span>.

| Setting | What it controls |
| --- | --- |
| **Environment** | Under Settings → Payments, on the Paddle card. Sandbox (test payments) or Live (real payments). |
| **API key** | Required. Paddle → Developer tools → Authentication → API keys. It needs the transaction and adjustment permissions. Stored masked. |
| **Client-side token** | Required. Paddle → Developer tools → Authentication → Client-side tokens. Paddle.js opens the checkout with it; it starts with test_ or live_. |
| **Webhook secret key** | Shown on the notification destination once it is saved in Paddle (it starts with pdl_ntfset_). Stored masked. |

## Where it appears

**On the storefront**

- a new payment option on the checkout page
- Paddle option at checkout: Pay by card, PayPal, Apple Pay or Google Pay through Paddle
- Paddle overlay checkout on a store page, then the order-received page

**In the admin**

- Settings → Payments, Paddle card — credentials, environment and the webhook URL to copy, with the events to subscribe to (transaction.completed, transaction.paid, transaction.payment_failed, transaction.canceled, adjustment.created, adjustment.updated)
- Refunds from the order screen, sent back through Paddle

## Third-party services

This add-on talks to:

- Paddle API

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly/v1/gateways/paddle/start`
- `GET /ambikly/v1/gateways/paddle/return`
- `POST /ambikly/v1/gateways/paddle/webhook`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_payment_gateways`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What does merchant of record mean here?

Paddle is the seller of record for the transaction. Its checkout takes the payment with tax included in the price and Paddle handles sales tax and VAT.

### Why does Paddle's checkout not open?

Paddle only opens its checkout on an approved website. In Paddle, ask for your store address to be approved under Checkout → Website approval and set it as the default payment link.

### Can Paddle renew Ambikly subscriptions?

No. Renewals of Paddle's own subscriptions are charged by Paddle, not by the store, so Paddle is not offered for subscription products.

### Where do I enter the credentials?

Under Settings → Payments, on the Paddle card, not in the add-on's own panel. Switch the add-on on under Ambikly → Add-ons first; the card then appears there with its fields, its webhook URL and a switch to turn the payment method on.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Paddle Payments is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
