---
title: Live rates & labels (Shippo)
description: Set up Ambikly Pro's Live Shipping Rates & Labels with Shippo, step by step. API tokens, Test connection, the zone method, parcels, labels, customs, the tracking webhook and voiding.
prev:
  text: Shipping
  link: /shipping
next:
  text: Tax
  link: /tax
---

# Live rates & labels (Shippo) <span class="pro-pill">PRO</span>

The [Live Shipping Rates & Labels](/addons/shippo) add-on in Ambikly Pro connects your store to your own [Shippo](https://goshippo.com/) account. Checkout shows real-time carrier rates (USPS, UPS, FedEx, DHL and the other carriers on your Shippo account), and the order screen buys, prints and voids shipping labels. Rates and labels are bought at Shippo's prices on your Shippo account. Ambikly adds no fee.

This page takes you from an empty Shippo account to a label in your hand, and on to going live. It covers Ambikly Pro 1.2.5, which needs Ambikly 1.2.5 or newer.

## Before you start

You need:

- **Ambikly Pro** active, with your license activated under <span class="screen-path">Ambikly → Settings → License</span>. See [Install & activate a license](/pro-install).
- **A Shippo account**, with at least one carrier account switched on in Shippo (Shippo → Carriers).
- **Your ship-from address.** The store address under <span class="screen-path">Ambikly → Settings → Store details</span> is used unless you enter another one in the add-on.
- **Product weights**, ideally. Carriers price by weight. A product with no weight is quoted with the add-on's fallback weight, so rates are only as exact as your weights.
- **The store currency your carriers quote in.** A rate is used only when Shippo prices it in the store's currency, or in your Shippo account's local currency when that is the store's. Any other rate is dropped rather than charged at the wrong figure, and the settings show "Shippo quoted no rate in the store currency".

## Step 1: Turn on the add-on

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>.</li>
  <li>Find <strong>Live Shipping Rates &amp; Labels</strong> and switch it on.</li>
  <li>Open its settings. The settings are in five groups: <strong>Connection</strong>, <strong>Ship from</strong>, <strong>Parcel</strong>, <strong>Rates at checkout</strong> and <strong>Labels and tracking</strong>.</li>
</ol>

Switching the add-on on also makes the secret for its tracking webhook address. You need that address in [Step 8](#step-8-tracking-updates-webhook).

## Step 2: Add your API tokens

Shippo gives every account two API tokens: a test token that buys free test labels, and a live token that buys real ones. Find both in Shippo → Settings → API.

| Setting | What to enter |
|---|---|
| **Mode** | **Test: test labels, nothing charged** (the default) or **Live: real labels, charged by Shippo**. The mode decides which token is used for rates, labels and the connection check. |
| **Test API token** | The token that starts with `shippo_test_`. |
| **Live API token** | The token that starts with `shippo_live_`. Labels bought in live mode are charged to your Shippo account. |

Both tokens are stored as secrets: after saving, the fields show a mask, never the token. Stay in test mode until a test label prints correctly. The help line under **Mode** says so, and shows the last error Shippo returned (with its date and time) when there is one.

## Step 3: Test the connection

Click **Test connection** under the tokens. It checks the token for the mode you chose with Shippo, as typed in the field or as saved. Nothing is saved, quoted or bought.

| Answer | What it means |
|---|---|
| Connected to Shippo in test mode. Carriers: USPS, UPS. | The token works. The carriers listed are the ones active on that Shippo account. |
| Connected to Shippo in live mode, but no carrier account is active. Turn one on in Shippo → Carriers. | The token works, but Shippo will offer no rates until a carrier is on. |
| This is a live token in the test token field. Move it to Live API token, or set Mode to Live. | Caught before any call to Shippo. The reverse (a test token in the live field) is caught the same way. |
| No test API token is entered. Paste the token that starts with shippo_test_. | The field for the chosen mode is empty. |
| Any other message | Shippo's own answer, such as a refused token. |

## Step 4: Set the ship-from address

The **Ship from** group holds the name, company, street, apartment, city, state or province code, postcode, country code, phone and email that print on the label as the sender.

- **Leave any field empty to use the store address** in Store details. The placeholders show what will be used.
- Codes are cleaned when saved: the country becomes a two-letter code and the state a short code, both upper case.
- **Enter a phone.** Most carriers print it on the label, and international parcels need it.

Without a street, a country, and a city or postcode, there is nothing to ship from. Checkout then offers no live rates, and the label card says "Enter the address you ship from first."

## Step 5: Set the parcel size

Carriers price by size as well as weight, so each quote needs a parcel.

| Setting | Default | What it does |
|---|---|---|
| **Parcel size** | The box from Settings → Shipping → Packaging | **Packaging** picks each order's box from its products, using the boxes you set up under [Packaging](/shipping#packaging). **One size, entered below** always uses the size below. Orders with no box set use the size below either way. |
| **Length**, **Width**, **Height** | 25 × 20 × 10, in the store's dimension unit | The size used when there is no box. |
| **Empty box weight** | 0 | Added to the items' weight when the size above is used. |
| **Weight when products have none** | 0.5, in the store's weight unit | Used when the items weigh nothing. "Carriers price by weight. Enter each product's weight for exact rates." |

With a Packaging box, the parcel weighs the items plus the box's own weight.

## Step 6: Choose what checkout offers

The **Rates at checkout** group decides which rates a shopper sees and what they pay.

| Setting | Default | What it does |
|---|---|---|
| **Carriers and services to offer** | Empty: every service your Shippo account returns | Carrier names or Shippo service tokens, separated by commas, such as `usps_priority, usps_ground_advantage, ups`. A carrier name offers all of that carrier's services. A token offers that one service. |
| **Markup** | No markup | **Fixed amount** adds an amount in your store currency. **Percent of the rate** adds a percent. |
| **Markup amount** | 0 | The amount or percent, up to 1000. Shown once a markup type is chosen. |
| **Rounding** | To the cent | **Up to a whole amount** (7.20 → 8.00), **Up to the next half** (7.20 → 7.50) or **Up to .99** (7.20 → 7.99). Rounding never goes below the price itself. |
| **Show the delivery estimate** | On | "3 business days", on its own line under the rate, when the carrier gives one. |

The markup is applied first, then the rounding.

## Step 7: Add live rates to a shipping zone

Live rates are a shipping method, so they go in a zone like any other.

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Shipping</span> and open the zone, such as your domestic zone.</li>
  <li>Click <strong>+ Live rates (Shippo)</strong>: "One rate per carrier service, priced by Shippo for the cart and address at checkout."</li>
  <li>Keep or remove the zone's other methods. A flat rate left beside live rates is what shoppers get if Shippo cannot answer.</li>
</ol>

### What the shopper sees

Once the address is complete enough to price (a country plus a postcode or city), checkout shows one rate per allowed carrier service, cheapest first, such as "USPS Priority Mail", with the delivery estimate under it. The quote uses one parcel for the whole cart, sized as in Step 5.

- **Quotes are cached for ten minutes** for the same parcel and addresses, so a shopper changing payment method does not ask Shippo again.
- **A slow or failed carrier never blocks checkout.** Shippo is given five seconds. If it fails or times out, live rates are left out and the zone's other methods stay on offer. A failed quote is not asked again for a minute, and the error is logged at most once an hour and shown under **Mode** in the settings.
- **Bots cannot run up your Shippo usage.** Each visitor can cause 30 fresh (uncached) quotes in ten minutes. Staff are not counted.
- Without a token for the current mode, the method offers nothing.

## Step 8: Tracking updates (webhook)

Shippo can tell the store when a parcel moves. The **Labels and tracking** group shows the address to give Shippo.

<ol class="step-list">
  <li>Leave <strong>Update orders from Shippo tracking</strong> on (the default). Its help line shows your webhook address, <code>https://example.com/wp-json/ambikly-pro/v1/shippo/webhook/&lt;secret&gt;</code>.</li>
  <li>In Shippo → Settings → Webhooks, add that address for the <strong>Track updated</strong> event.</li>
  <li>Optionally turn on <strong>Complete the order when the carrier delivers it</strong>.</li>
</ol>

Shippo does not sign its webhooks, so the 32-character secret in the address is the credential. Ambikly compares it in constant time, and a wrong secret gets a 404. Keep the address private. One IP address may call it 120 times a minute.

What an update does:

| Carrier status | Shown as | What happens |
|---|---|---|
| Pre-transit | Waiting for the carrier | A note on the order |
| Transit | In transit | A note on the order |
| Delivered | Delivered | A note, and the order's fulfillment becomes **fulfilled**. With **Complete the order when the carrier delivers it** on, a processing order becomes **completed** ("Delivered, as the carrier reports.") |
| Returned | Returned to sender | A note on the order |
| Failure | Delivery problem | A note on the order |
| Anything else | Status unknown | A note on the order |

The same status at the same time again changes nothing and writes no note, so Shippo's retries are harmless. When the order is busy elsewhere, the webhook answers 503 and Shippo retries. With **Update orders from Shippo tracking** off, the address still answers, but every update is ignored.

## Step 9: Buy your first label

Go to <span class="screen-path">Ambikly → Orders</span> and open a test order with physical products. The **Shipping label** card is on the order screen, with a **Test mode** pill while the add-on is in test mode.

### When an order can have a label

The card explains when it cannot:

| The card says | Why |
|---|---|
| A label can be bought once the order is paid. | The order is not paid, part-refunded or invoiced on net terms. A processing cash-on-delivery order is the exception: it ships before its money comes. |
| This order is closed, so it does not ship. | The order is cancelled, refunded or failed. |
| This order is collected at the store, so it needs no label. | The shopper chose local pickup. |
| Nothing in this order is shipped. | Only digital items, fees or items that do not need shipping. |
| The order has no shipping address to send a label to. | No shipping address (or billing address) with a street. |

### Get rates and buy

<ol class="step-list">
  <li>Check the parcel. It starts from the order's box and weight. Pick another <strong>Box</strong> from your Packaging boxes, or <strong>A size of its own</strong>, and adjust the length, width, height and weight. Each must be above zero.</li>
  <li>Click <strong>Get rates</strong>. The rates for the order's address and parcels are listed cheapest first, with the delivery estimate. The service the shopper chose at checkout is marked <strong>The shopper chose this</strong>.</li>
  <li>Choose a rate and click <strong>Buy label</strong>. A confirm says what it costs and either "Test mode: nothing is charged." or "Charged to your Shippo account."</li>
  <li>Click <strong>Download label</strong> and print it. The format is set by <strong>Label format</strong>: <strong>PDF, 4 × 6 in (label printer)</strong> (the default) or <strong>PDF, letter (office printer)</strong>.</li>
</ol>

The rates are kept for 30 minutes and the price is always the server's, never one sent by the browser. Past that, buying says "That rate has expired. Get rates again and choose one." A double click buys one label: the order is locked while a label is bought.

After the purchase:

- **The order gets a note**, such as "Shipping label bought: USPS Priority Mail, tracking 9400…, $8.15 (test label)." A refused purchase leaves a note with the carrier's reason.
- **The tracking number goes to the shopper.** With the [Shipment Tracking](/addons/shipment-tracking) add-on on, the number is added to the order's shipments, and Shipment Tracking's own settings (both on by default) mark the order shipped and email the customer. Without it, the order is marked shipped and the number is noted on it, and the customer's order page lists the labels still in use with their tracking state.
- **Buy another label** buys more for the same order, for a second shipment, say.

## Several parcels

An order can go out in up to 10 parcels. On the card, click **Add parcel**. Each parcel starts from a Packaging box or a size of its own.

**Choose what goes in each parcel.** Under **Items in this parcel**, set how many of each order line the parcel holds. Each parcel then weighs what it holds plus its packing, unless you type a weight of your own. Every unit must be in exactly one parcel and every parcel must hold something, or rates are refused with the reason ("Every item needs a parcel: 1 × Blue Mug is in none.", "Parcel 2 holds no items. Put something in it, or remove it.").

Rates for several parcels come two ways:

| Shown as | How it is bought | Carriers |
|---|---|---|
| **One shipment, 3 labels** | One multi-piece shipment, bought once. Each parcel still gets its own label and tracking number. | Carriers that take multi-piece shipments, such as FedEx, UPS and DHL Express |
| **3 separate labels** | The same service bought for each parcel on its own, priced as the sum and as slow as the slowest. Offered for a domestic order, and abroad once each parcel's items are placed. | Any carrier, USPS among them |

Each parcel's label is listed as "Parcel 1 of 3", and is tracked and voided on its own. If one of several separate labels fails, the card says how many were bought and why the next one failed: void the ones bought, or buy the rest again. With Shipment Tracking on, the shopper gets one shipped email that lists every parcel's carrier, tracking number and link.

## Customs for international parcels

When the ship-from country and the destination country differ, each parcel gets a customs declaration built from the order's items (or, with items placed in parcels, from what that parcel holds). There is nothing to fill in on the order screen. Each item line carries:

| Field | Where it comes from |
|---|---|
| Description | The item's name, up to 45 characters (Shippo's limit), or "Merchandise" |
| Quantity, weight and value | The order line: its quantity, weight and price |
| HS code | The variant's or product's **HS code** (product → Shipping → Customs), else the add-on's **Default HS code for customs** |
| Country of origin | The variant's or product's **Country of origin**, else the ship-from country |

The declaration uses incoterm **DDU** (the recipient pays duties), is signed with the ship-from name, and is in the store currency.

<div class="ui-tip"><strong>Tip:</strong> Set an HS code on every product you ship abroad. The default HS code is a fallback for products without one, not a replacement: customs classify each item by its own code. HS codes and country of origin are set on the product, and per variant where a variant differs. See <a href="/products#customs">Products → Customs</a>.</div>

## Voiding a label

A label you will not use can be voided from the order screen until the carrier has the parcel.

<ol class="step-list">
  <li>On the label, click <strong>Void label</strong>.</li>
  <li>Confirm: "Label 9400… can no longer be used. The carrier refunds its cost, usually within a few days."</li>
</ol>

The label then shows **Voided** when the carrier refunded it at once, or **Void requested** while the carrier confirms the refund, which takes a few days. Either way the order gets a note, and with Shipment Tracking on the number comes off the order's shipments.

- **Once the parcel is moving** (its tracking says in transit, delivered or later), the void is refused: "This parcel is already with the carrier, so its label can no longer be voided."
- **Every label remembers the mode and provider it was bought with.** A label bought in test mode can still be voided after the store goes live, through the test token. If that token was removed, the card says "Save the Shippo test token again to void this test label." (or the live one for a live label).

## Going live

<ol class="step-list">
  <li>In test mode, buy a test label for a domestic order and, if you ship abroad, an international one. Print them on your real printer and check the label format.</li>
  <li>Check a checkout: the rates, the markup and rounding, and the delivery estimate.</li>
  <li>Enter the <strong>Live API token</strong>, set <strong>Mode</strong> to <strong>Live</strong>, save, and click <strong>Test connection</strong>.</li>
  <li>Make sure the webhook from Step 8 is on your live Shippo account too.</li>
  <li>Place a real order, buy its label, and void it if you do not ship it.</li>
</ol>

Ambikly's [store test mode](/test-mode) and the add-on's own Mode are separate switches: store test mode puts payment gateways on their test keys, while the add-on's Mode decides whether labels are real.

## Troubleshooting

| Symptom or message | What to do |
|---|---|
| No live rates at checkout | Check the token for the current mode, the ship-from address and the zone's **Live rates (Shippo)** method. Then read the last error under **Mode**. |
| No carrier offered a rate for this parcel and address. | Check the address, the parcel size and the carriers connected in Shippo. |
| Shippo quoted no rate in the store currency (EUR). | Your carriers quote in another currency. See [Before you start](#before-you-start). |
| Add your Shippo API token under Add-ons → Live Shipping Rates & Labels first. | There is no token for the current mode. |
| This order is being updated elsewhere right now. Try again in a moment. | Another label purchase or a tracking update holds the order. Try again. |
| Orders do not move to delivered | Check the webhook address is added in Shippo for **Track updated**, and that **Update orders from Shippo tracking** is on. |

## For developers

The add-on's REST routes are under `ambikly-pro/v1/shippo/` (rates, labels, void, test and the webhook). See [Endpoint reference](/developers/endpoints). Its hooks:

| Hook | Type | Use |
|---|---|---|
| `ambikly_pro_shipping_provider` | Filter | Swap Shippo for another rates and labels provider implementing the add-on's `Provider` interface |
| `ambikly_shipping_label_created` | Action | A label was bought: the order and the label |
| `ambikly_shipping_label_tracking` | Action | A label's tracking status changed: the order, the label and the status before |
| `ambikly_shippo_log` | Filter | Return `false` to keep Shippo errors out of the PHP error log |

The checkout method is registered with the free plugin's `ambikly_shipping_method_types` filter. See [Hooks & filters](/developers/hooks).

## Next

- [Live Shipping Rates & Labels](/addons/shippo) add-on reference
- [Shipping](/shipping): zones, methods, packaging and pickup locations
- [Tax](/tax)
