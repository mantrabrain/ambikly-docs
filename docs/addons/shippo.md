---
title: "Live Shipping Rates & Labels"
description: "Real-time carrier rates at checkout and printable shipping labels from the order screen, through your own Shippo account. Add a “Live rates (Shippo)” method to any shipping…"
prev:
  text: "Integrations"
  link: /addons/integrations
next:
  text: "Loyalty Points"
  link: /addons/loyalty-points
---

# Live Shipping Rates & Labels <span class="pro-pill">PRO</span>

> Real-time carrier rates at checkout and printable shipping labels from the order screen, through your own Shippo account.

<p><strong>Category:</strong> Physical · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Live Shipping Rates & Labels</span></p>

## What it does

Add a “Live rates (Shippo)” method to any shipping zone and checkout shows one rate per carrier service Shippo returns for the cart and the address, cheapest first, with your markup, rounding and an optional delivery estimate on its own line. Rates are cached for ten minutes, and if Shippo is slow or down the zone's other methods still show, so checkout never stops. On a paid order (or a cash-on-delivery order being prepared), the Shipping label card quotes rates for up to 10 parcels, with the items you place in each, buys the labels after a confirm, stores each tracking number and lets you download or void each label. International parcels get a customs declaration built from each product's HS code and country of origin. Step-by-step setup, from the API token to the first label, is in [Live rates & labels (Shippo)](/shipping-labels).

## Capabilities

- Live rates for USPS, UPS, FedEx, DHL and the other carriers on your Shippo account
- Carrier and service allowlist, fixed or percent markup, and rounding (to the cent, up to a whole amount, the next half or .99)
- Optional delivery estimate on its own line under each rate
- Rates cached per parcel and address for ten minutes; checkout falls back to the zone's other methods on any error or a five-second timeout
- Separate test and live tokens, with a Test connection check that lists the account's carriers and catches a token in the wrong field
- Up to 10 parcels per order, each from a Packaging box or a size of its own, with the items and quantities placed in each; rates as one multi-piece shipment or a label per parcel (domestic orders, or abroad once the items are placed)
- Buy, download and void labels from the order screen (PDF 4 × 6 in or letter); a label bought in test mode can still be voided after the store goes live
- Customs declaration for international parcels from each product's and variant's HS code and country of origin, with a default HS code
- Tracking numbers added to Shipment Tracking, whose one shipped email lists every parcel's carrier, tracking number and link; without it, the customer's order page lists the labels in use
- Tracking updates through a secret webhook address mark a delivered order fulfilled, and can complete it
- A cash-on-delivery order being prepared can have its label before the money arrives

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Live Shipping Rates & Labels</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: live carrier rates in the checkout's shipping options.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Live Shipping Rates & Labels</span>.

- **Mode: test (test labels, nothing charged) or live**
- **Test API token and Live API token, with a Test connection button**
- **Ship-from address (each empty field uses the store address)**
- **Parcel size: the box from Settings → Shipping → Packaging, or one size entered here, an empty box weight and a weight for products with none**
- **Carriers and services to offer**
- **Markup (none, fixed or percent) and rounding**
- **Show the delivery estimate**
- **Label format: PDF 4 × 6 in or letter**
- **Default HS code for customs**
- **Update orders from Shippo tracking, and complete the order when the carrier delivers it**

## Where it appears

**On the storefront**

- Live carrier rates in the checkout's shipping options

**In the admin**

- “+ Live rates (Shippo)” method in Settings → Shipping zones
- Shipping label card on the order screen: parcels, rates, buy, download, void, buy another
- Test connection in the add-on settings

## Third-party services

This add-on talks to:

- Shippo API (your own account and token)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `POST /ambikly-pro/v1/shippo/orders/{id}/rates`
- `POST /ambikly-pro/v1/shippo/orders/{id}/labels`
- `POST /ambikly-pro/v1/shippo/orders/{id}/labels/{label}/void`
- `POST /ambikly-pro/v1/shippo/test`
- `POST /ambikly-pro/v1/shippo/webhook/{secret}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_shipping_method_types`
- `ambikly_admin_order_data`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need a Shippo account?

Yes. Rates and labels are bought through your own Shippo account at Shippo's prices; Ambikly adds no fee.

### What happens at checkout if Shippo is down?

Live rates are left out after a five-second timeout and the zone's other methods still show, so a shopper can always check out. The last error is shown in the add-on's settings.

### Can I ship one order in several boxes?

Yes, up to 10 parcels, and you choose which items go in each. Carriers that take multi-piece shipments quote them as one; the same service is also offered as a label per parcel, for a domestic order or abroad once each parcel's items are placed. Each parcel gets its own tracking number and customs declaration.

### Can I void a label?

Yes, from the order screen, until the carrier has the parcel. The void goes through the mode and provider the label was bought with, even after you switch from test to live.

### How do tracking updates reach the order?

Add the webhook address shown in the settings to Shippo for the Track updated event. The address carries a secret, and a delivered parcel marks the order fulfilled.

## Works well with

[Shipment Tracking](/addons/shipment-tracking) · [Advanced Shipping](/addons/advanced-shipping)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Live Shipping Rates & Labels is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
