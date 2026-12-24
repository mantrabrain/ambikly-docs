---
title: "Airwallex Payments"
description: "Cards, wallets and local payment methods in many currencies on Airwallex's hosted payment page. Adds Airwallex to Settings → Payments."
prev:
  text: "AI Product Descriptions"
  link: /addons/ai-descriptions
next:
  text: "AJAX Filters"
  link: /addons/ajax-filters
---

# Airwallex Payments <span class="pro-pill">PRO</span>

> Cards, wallets and local payment methods in many currencies on Airwallex's hosted payment page.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Airwallex Payments</span></p>

## What it does

Adds Airwallex to Settings → Payments. A PaymentIntent is created through the Airwallex API for what the order owes, and the buyer pays it on Airwallex's Hosted Payment Page, opened from a page of the store's own. The order only moves on the PaymentIntent as read back from the API. Refunds go back through Airwallex from the order screen. With the webhook secret set, payments are confirmed even if the buyer does not come back to the store, and refunds and disputes made in Airwallex are recorded on the order; until then the settings screen warns you.

## Capabilities

- Airwallex Hosted Payment Page, so no card number reaches your store
- Cards, Apple Pay, Google Pay and local payment methods
- Order settled only on the PaymentIntent as read back from Airwallex
- Full and partial refunds from the order screen
- Signed webhooks (HMAC-SHA256 of timestamp and body, refused when more than five minutes old) record payments, refunds and disputes
- Demo and Production environments
- 31 currencies, including AUD, USD, EUR, GBP, HKD, SGD, CNY, JPY, NZD, CAD and INR

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Airwallex Payments</strong> and switch it on. There is nothing else to install.</li>
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span> and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: a new payment option on the checkout page.</li>
</ol>

## Settings

After switching it on, set it up under <span class="screen-path">Ambikly → Settings → Payments</span>.

| Setting | What it controls |
| --- | --- |
| **Environment** | Under Settings → Payments, on the Airwallex card. Demo (test payments) or Production (real payments). |
| **Client ID** | Required. Airwallex web app → Settings → Developer → API keys. |
| **API key** | Required. From the same page. Stored masked. |
| **Webhook secret** | Shown for the notification URL once it is added under Settings → Developer → Webhooks. Stored masked. |

## Where it appears

**On the storefront**

- a new payment option on the checkout page
- Airwallex option at checkout: Pay by card, Apple Pay, Google Pay or a local payment method through Airwallex
- Airwallex hosted payment page, then back to the order-received page

**In the admin**

- Settings → Payments, Airwallex card — credentials, environment and the webhook URL to copy, with the events to subscribe to (payment_intent.succeeded, payment_intent.cancelled, refund.accepted, refund.settled, refund.failed, payment_dispute.requires_response, payment_dispute.won, payment_dispute.lost, payment_dispute.accepted)
- Refunds from the order screen, sent back through Airwallex

## Third-party services

This add-on talks to:

- Airwallex API

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly/v1/gateways/airwallex/start`
- `GET /ambikly/v1/gateways/airwallex/return`
- `POST /ambikly/v1/gateways/airwallex/webhook`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_payment_gateways`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need the webhook secret?

It is strongly advised. Until it is set, payments are only confirmed when the buyer comes back to the store, and refunds or disputes in Airwallex are not recorded.

### Can Airwallex renew subscriptions?

No. Renewals would need a payment consent for merchant-initiated charges, which this integration does not set up, so Airwallex is not offered for subscription products.

### Which currencies can I sell in?

Any of the 31 currencies the gateway lists, such as USD, EUR, GBP, AUD, HKD, SGD and JPY. With Multi-Currency you can allow Airwallex only for the currencies you choose.

### Where do I enter the credentials?

Under Settings → Payments, on the Airwallex card, not in the add-on's own panel. Switch the add-on on under Ambikly → Add-ons first; the card then appears there with its fields, its webhook URL and a switch to turn the payment method on.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Airwallex Payments is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
