---
title: "Authorize.Net Payments"
description: "Card payments on Authorize.Net's Accept Hosted page, with refunds and voids from the order screen. Adds Authorize.Net to Settings → Payments as Credit card (Authorize.Net)."
prev:
  text: "AJAX Filters"
  link: /addons/ajax-filters
next:
  text: "Checkout Field Editor"
  link: /addons/checkout-field-editor
---

# Authorize.Net Payments <span class="pro-pill">PRO</span>

> Card payments on Authorize.Net's Accept Hosted page, with refunds and voids from the order screen.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Authorize.Net Payments</span></p>

## What it does

Adds Authorize.Net to Settings → Payments as Credit card (Authorize.Net). The card form is Authorize.Net's own Accept Hosted page, so no card number reaches the store; the buyer passes through a short page of the store's that posts the one-time token to Authorize.Net. Each attempt carries its own invoice number, and on return the transaction is looked up and read back from Authorize.Net before the order moves. Authorize.Net refunds only settled transactions (it settles once a day), so before settlement a refund of the whole amount voids the payment instead, and a partial refund waits until the payment settles. Your Authorize.Net account takes payments in one currency set by its processor, and the store currency must be that one.

## Capabilities

- Accept Hosted payment page, so no card number reaches your store
- Order settled only on the transaction as read back from Authorize.Net
- Refunds of settled payments, and voids of unsettled ones, from the order screen
- Signed webhooks (HMAC-SHA512) for captured payments, fraud-review outcomes, refunds and voids
- Sandbox and Production environments
- USD, CAD, GBP, EUR, AUD, NZD, CHF, DKK, NOK, PLN and SEK

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Authorize.Net Payments</strong> and switch it on. There is nothing else to install.</li>
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span> and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: a new payment option on the checkout page.</li>
</ol>

## Settings

After switching it on, set it up under <span class="screen-path">Ambikly → Settings → Payments</span>.

| Setting | What it controls |
| --- | --- |
| **Environment** | Under Settings → Payments, on the Authorize.Net card. Sandbox (test payments) or Production (real payments). |
| **API Login ID** | Required. Merchant Interface → Account → Settings → API Credentials & Keys. |
| **Transaction Key** | Required. 16 letters and digits, from the same page. Stored masked. |
| **Signature Key** | 128 hexadecimal characters, from the same page. Needed for webhooks; without it, refunds made in the Merchant Interface are not recorded in the store. Stored masked. |

## Where it appears

**On the storefront**

- a new payment option on the checkout page
- Credit card (Authorize.Net) option at checkout
- Authorize.Net's secure payment page, then back to the order-received page

**In the admin**

- Settings → Payments, Authorize.Net card — credentials, environment and the webhook URL to copy, with the events to subscribe to (net.authorize.payment.authcapture.created, net.authorize.payment.fraud.approved, net.authorize.payment.fraud.declined, net.authorize.payment.refund.created, net.authorize.payment.void.created)
- Refunds from the order screen, sent back through Authorize.Net

## Third-party services

This add-on talks to:

- Authorize.Net API

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly/v1/gateways/authorize_net/start`
- `GET /ambikly/v1/gateways/authorize_net/return`
- `POST /ambikly/v1/gateways/authorize_net/webhook`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_payment_gateways`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Why can I not refund part of a payment yet?

Authorize.Net only refunds a transaction once it has settled, which happens once a day. Before then you can refund the whole amount, which voids the payment, or wait for settlement to refund part of it.

### Can Authorize.Net renew subscriptions?

No. Renewals would need the card saved to an Authorize.Net customer profile, which Accept Hosted does not do on its own, so Authorize.Net is not offered for subscription products.

### Do I need the Signature Key?

It is needed for webhooks. Without it, refunds made in the Merchant Interface are not recorded in the store.

### Where do I enter the credentials?

Under Settings → Payments, on the Authorize.Net card, not in the add-on's own panel. Switch the add-on on under Ambikly → Add-ons first; the card then appears there with its fields, its webhook URL and a switch to turn the payment method on.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Authorize.Net Payments is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
