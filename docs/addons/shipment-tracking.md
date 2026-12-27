---
title: "Shipment Tracking"
description: "Adds tracking numbers to orders with carrier links, the box each parcel went in, and an automatic customer email. One order can carry several tracking entries, for partial…"
prev:
  text: "Recently Viewed"
  link: /addons/recently-viewed
next:
  text: "Size Chart"
  link: /addons/size-chart
---

# Shipment Tracking <span class="pro-pill">PRO</span>

> Adds tracking numbers to orders with carrier links, the box each parcel went in, and an automatic customer email.

<p><strong>Category:</strong> Physical · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Shipment Tracking</span></p>

## What it does

One order can carry several tracking entries, for partial shipments. Six common carriers are pre-seeded with link templates that turn a number into a live tracking link; for any other carrier you choose Other and can paste the carrier's own tracking address. Each shipment also records the box, weight and size it went out in: by default what the free plugin's packaging settings work out for the order, or a box you pick, with the weight and size editable. Adding the first entry can set the order's fulfillment to shipped with an order note, and every entry can email the customer a shipped notice with the tracking link. Shipments show on the admin order screen and in the customer's account.

## Capabilities

- Multiple tracking entries per order, for partial shipments
- Six pre-seeded carriers (UPS, FedEx, USPS, DHL, Royal Mail, Australia Post) plus Other with your own tracking link
- Box, weight and size per shipment, suggested from the store's packaging settings
- Optional automatic shipped fulfillment status on the first entry, with an order note
- Optional "Your order has shipped" email with carrier, number and tracking link
- Adding the same carrier and number twice returns the existing entry instead of emailing again
- Customers see only their own shipments
- Deleting the last shipment sets the order back to unfulfilled

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Shipment Tracking</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: shipments with tracking links on the customer's account order view.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Shipment Tracking</span>.

| Setting | What it controls |
| --- | --- |
| **Email the customer when tracking is added** | On by default. |
| **Mark the order as shipped when its first tracking number is added** | On by default. |

## Where it appears

**On the storefront**

- Shipments with tracking links on the customer's account order view
- "Your order has shipped" email

**In the admin**

- Shipments panel on the order screen with carrier, number, link, box, weight and size
- Add and delete tracking entries

## Third-party services

This add-on talks to:

- Carrier tracking links (no carrier API calls)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/shipments`
- `POST /ambikly-pro/v1/shipments`
- `DELETE /ambikly-pro/v1/shipments/{id}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_detail_extras`
- `ambikly_account_order_extras`
- `ambikly_admin_order_data`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does it call carrier APIs for live status?

No. It stores the number and builds a link from the carrier's tracking-page template, or uses the link you paste for a carrier that is not on the list.

### Can one order have several tracking numbers?

Yes, that is what it is built for. Only the first entry changes the order's fulfillment to shipped, so the order history gets one shipped note, not one per parcel.

### Where do the box and weight come from?

From the boxes set in the free plugin's shipping packaging settings: the box the order is worked out to fit, and the items' weight plus the box's own. You can choose another box, or none, and change the weight and size before saving.

### Can a customer see someone else's tracking?

No. A customer can only read shipments on their own orders; anyone else is refused.

## Works well with

[Advanced Shipping](/addons/advanced-shipping) · [Multi-vendor](/addons/multi-vendor) · [Live Shipping Rates & Labels](/addons/shippo)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Shipment Tracking is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
