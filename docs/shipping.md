---
title: Shipping
description: Ambikly shipping zones, regions, the method types (including add-on live rates), pickup locations, shipping classes and packaging presets, and how each method's cost is computed.
prev:
  text: Offline payment methods
  link: /payments-offline
next:
  text: Live rates & labels (Shippo)
  link: /shipping-labels
---

# Shipping

Ambikly calculates shipping from zones. A zone covers a set of regions and holds a set of methods. When a customer enters a destination address, Ambikly finds the zone that covers it and offers that zone's methods with their computed costs. This page covers the screen, the exact matching rules, the cost formula for each method type, shipping classes and packaging presets.

## Where shipping lives

Everything is on one screen: <span class="screen-path">Ambikly → Settings → Shipping</span>, in the Operations group. It holds the **Shipping zones**, **Shipping classes**, **Packaging** and **Pickup locations** cards.

The free core matches zones by **country and state** only. There are no postcode-based zones, and no weight-based rates: the three built-in method types below charge by a fixed cost, a per-item amount and shipping classes. Rate rules by cart total, weight, destination or products come with [Advanced Shipping](/addons/advanced-shipping) in Ambikly Pro, and real-time carrier rates with [Live Shipping Rates & Labels](/shipping-labels).

## What a fresh install starts with

Activation seeds one zone so a new store is not broken:

| Zone | Position | Regions | Methods |
|---|---|---|---|
| Rest of World | 100 | Any country, any state | Flat rate at $10.00; Free shipping (over 100) |

Currency examples on this page use $; your store's currency is set in <span class="screen-path">Ambikly → Settings → Store details</span>.

<div class="ui-warn"><strong>Careful:</strong> until a zone that covers the shopper's address has a method, orders with physical products cannot be completed. The screen says so on a zone with no methods.</div>

## Zones

A zone has a name, a position, and a list of regions.

| Field | What it does |
|---|---|
| Zone name | Label only. Shown in the admin, never to customers |
| Regions covered | One or more country/state pairs the zone covers |
| Position | Sort order. Lower positions are evaluated first |

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Shipping</span> and click <strong>Add zone</strong>.</li>
  <li>Type a name — "Europe", "US West", "Domestic" — and click <strong>Save</strong>.</li>
  <li>A new zone covers every country until you edit its regions. Expand it and press <strong>Edit</strong>.</li>
  <li>Remove the "Any country" region if you want the zone to be specific, then <strong>Add region</strong>: choose a country and, optionally, type a state code such as <code>CA</code>.</li>
  <li>Click <strong>Save</strong>.</li>
</ol>

### Regions

Each region is a country and an optional state.

| Field | Format | Notes |
|---|---|---|
| Country | Chosen from the country list, or "Any country" | Stored as a two-letter code such as `US`, `GB`, `DE`; matched case-insensitively |
| State code | A state or province code, or empty for any | Left blank, it is stored as `*` |

A zone with no regions matches no address, and the screen says so.

### Deleting a zone

Deleting a zone removes every shipping method under it. Orders already placed are not affected — an order stores its shipping method title as text, not a reference.

## The method types

Add a method from the buttons inside an expanded zone: **+ Flat rate**, **+ Free shipping**, **+ Local pickup**, plus a button for each method type an add-on registers (for example **+ Live rates (Shippo)** with Ambikly Pro's Live Shipping Rates & Labels on).

| Method | ID | Cost formula |
|---|---|---|
| Flat rate | `flat_rate` | `Cost + (per item × total units in the cart) + shipping class costs` |
| Free shipping | `free_shipping` | Always 0, but hidden entirely when the cart is below the method's minimum order |
| Local pickup | `local_pickup` | `Cost`, offered once per enabled [pickup location](#pickup-locations) |

A method that costs nothing reads **Free** at checkout. Checkout starts on the cheapest delivery method, not on a free Local pickup.

### Methods from add-ons

Since Ambikly 1.2.4 an add-on can register a method type of its own through the `ambikly_shipping_method_types` filter. Once added to a zone, the add-on prices it at checkout: it can offer nothing (the zone's other methods stay), one rate, or several rates, each with its own title and an optional line under it, such as a delivery estimate. The estimate shows on its own line under the rate at checkout. Each rate's key is the method key plus the rate, such as `shippo_live:12@usps_priority`, so the cart re-checks it like any other method.

A zone's method whose add-on is switched off is not offered at all. It never falls back to a flat rate. The developer side is in [Hooks & filters](/developers/hooks).

### The fields you can edit

Each method in a zone's **Shipping methods** list has these fields. A change saves when you leave the field.

| Field | Applies to | Notes |
|---|---|---|
| Method | All | Flat rate, Free shipping, Local pickup or an add-on's type. Set when you add the method and not changeable afterwards |
| Title at checkout | All | What the customer sees at checkout |
| Cost | Flat rate, Local pickup | The base cost. Cannot be negative |
| Plus per item | Flat rate | Added for every item in the cart |
| Costs by shipping class | Flat rate | See [Shipping classes](#shipping-classes) |
| Minimum order | Free shipping | Offered once the cart reaches this amount. 0 offers it always |
| Count the minimum before coupon discounts | Free shipping | Off: the cart counts what the shopper pays after their coupon. On: a coupon never costs the shopper free shipping |
| Offered at checkout | All | A method switched off is never offered at checkout |

Removing a method takes it out of checkout immediately. You can re-add it later; it gets a new ID, so any cart holding the old selection will be told to choose again.

One value still has no field: a method's `tax_status`, which defaults to `taxable`. Set it to `none` through the REST API to keep a method's cost out of the tax base.

## Pickup locations

Since Ambikly 1.2.2 you can list several places to collect an order, under <span class="screen-path">Ambikly → Settings → Shipping → Pickup locations</span>: "Where shoppers can collect an order they choose Local pickup for, with opening hours and instructions."

Each location has a **Name**, an **Address** (the country decides the tax of an order picked up there), **Opening hours**, **Pickup instructions** ("Shown at checkout and on the receipt") and an **Offer at checkout** switch. Off keeps the location for later without offering it. Up to 50 locations.

- **At checkout** a Local pickup method is offered once per location that is on, as its own choice ("Local pickup: Downtown store"), with the address, hours and instructions under it. Checkout then asks for a billing address instead of a delivery address.
- **Tax** for a pickup order is worked out at the chosen location's address.
- **The order keeps a copy** of the location it was placed for. The thank-you page, My account, the emails, the invoice, the packing slip and the admin order screen say "Pickup location" with its address, and a later edit to the location does not change what an old order says.
- **Until you save a list**, the store's address from Store details is the one place to pick up, and checkout offers Local pickup as one choice, "Pick up at" that address. Local pickup without a location list is taxed by the store's address.
- The screen warns when checkout would offer Local pickup with no address: every location off, and no store address.

To stop offering pickup altogether, remove the Local pickup method from the shipping zone.

## Shipping classes

A shipping class is a name you give a kind of product ("Heavy", "Fragile") so a flat rate can charge more for it.

<ol class="step-list">
  <li>Under <strong>Shipping classes</strong>, type a class name and click <strong>Add class</strong>. A new class costs nothing extra until you enter a cost for it on a flat rate.</li>
  <li>Give a product its class under <strong>Shipping class</strong> in the product editor.</li>
  <li>On each flat rate, open <strong>Costs by shipping class</strong> and enter what each class adds, plus an amount for <strong>Products with no class</strong> if you want one.</li>
  <li>Choose <strong>When a cart holds more than one class</strong>: <strong>Charge each class</strong> adds every class found in the cart, <strong>Charge only the most expensive class</strong> adds only the dearest.</li>
</ol>

A class cost is added once per class, however many items of that class are in the cart. A flat rate with no class costs charges exactly what it charged before.

## Packaging

Packaging presets are the boxes you ship in. Add them under **Packaging** on the same screen.

| Field | What it holds |
|---|---|
| Name | "Medium box", "Mailer" |
| Inside size | Length, width and height, each greater than zero |
| Empty weight | Added to the weight of what is packed in it |
| Carries up to | Optional: the most the packed box may weigh. A heavier order moves up to a bigger box. 0 for no limit |

<ol class="step-list">
  <li>Click <strong>Add box</strong>, fill in the fields and click <strong>Save box</strong>.</li>
  <li>Use <strong>Make default</strong> on the box that anything without a box of its own goes in.</li>
  <li>On a physical product, choose its box under <strong>Shipping</strong> in the product editor, or click <strong>Choose a box per variant</strong> to give each variant its own.</li>
</ol>

The order screen, the packing slip and each shipment then show the box, its size and the packed weight. Without any boxes, orders show only the weight of what is in them. Packaging does not change what shipping costs in the free core; it tells whoever packs the order what to use.

## How a zone is matched to an address

This is the exact algorithm. It runs every time the cart recalculates and every time the checkout page asks for methods.

<ol class="step-list">
  <li>Load every zone, ordered by <strong>position ascending</strong>, then by ID ascending.</li>
  <li>Walk them in that order. For each zone, walk its regions in the order they were added.</li>
  <li>A region matches when <strong>the country matches</strong> — the region's country is <code>*</code>, or it equals the address country — <strong>and the state matches</strong> — the region's state is <code>*</code>, or it equals the address state.</li>
  <li>The <strong>first zone with any matching region wins</strong>. No further zones are considered.</li>
  <li>If no zone matched, <strong>no shipping methods are offered</strong>, and checkout says no shipping is available for that address. There is no silent fallback to the last zone.</li>
</ol>

Two consequences follow:

- **Order your zones from most specific to least specific.** A zone covering "any country" placed at position 0 swallows every address, and no zone after it is ever reached.
- **Keep a catch-all zone if you ship everywhere.** Give your most general zone (`*`, any country) the highest position number so it sits last. The seeded "Rest of World" zone is at position 100 for exactly this reason. If you ship only to some countries, leave the catch-all out and other addresses get no shipping.

An address with **no state** does not match a region that names a state; it falls through to a broader zone covering the whole country, or to the catch-all.

Countries are compared case-insensitively; states are compared exactly as stored.

## How the customer chooses

At checkout, the shipping method selector appears only when at least one cart line requires shipping. As soon as a usable destination address is entered, the storefront posts it and renders the matching methods.

Each method is identified by a key of the form `{method_id}:{row id}` — `flat_rate:3`, for example. That key is stored on the cart. On every totals run Ambikly re-resolves it against the currently available methods:

- If it still resolves, its cost and title are used and the shipping is marked resolved.
- If it does not — the method was deleted, disabled, or the address changed zone — the total falls back to zero **but the cart is flagged as unresolved**, and checkout refuses the order with `Please select a valid shipping method before placing your order.` A stale or tampered method key can never produce free shipping by accident.

A coupon that grants free shipping forces the shipping total to 0 while keeping the chosen method's title, so the customer still sees which service they are getting.

## Worked examples

### A store shipping US domestic, EU, and everywhere else

| Position | Zone | Regions | Methods |
|---|---|---|---|
| 0 | US Domestic | `US / *` | Flat rate $6.00; Free shipping, minimum order 75 |
| 1 | Europe | `DE / *`, `FR / *`, `IT / *`, `ES / *` | Flat rate $18.00 |
| 100 | Rest of World | `* / *` | Flat rate $35.00 |

- An address in Texas hits **US Domestic** at position 0. Subtotal $40 → only the $6.00 flat rate is offered, because free shipping's minimum is not met. Subtotal $90 → both are offered, and the customer picks free.
- An address in Berlin skips US Domestic (country does not match) and hits **Europe** → one option at $18.00.
- An address in Japan matches only **Rest of World** → $35.00. Without that zone, Japan would get no shipping at all.
- If someone later adds a "Canada" zone at position 200, it sits after Rest of World and **is never reached** — Rest of World's wildcard matches first. Give it position 2 instead.

### Flat rate with a per-item amount and a class

A flat rate with a cost of $5.00, **Plus per item** of $2.00 and a "Heavy" class cost of $4.00, on a cart of 3 units, one of them Heavy:

```
5.00 + (2.00 × 3) + 4.00 = 15.00
```

### Local pickup

A local pickup method priced at $0.00 gives the customer a no-charge collection option, shown as **Free**. Priced at, say, $3.00, it becomes a handling fee. Its cost never varies with cart size.

## Shipping and tax

Whether shipping is taxed depends on the **shipping method's** own tax status, not on the tax rate table. A method whose tax status is `taxable` — every method created through the admin — has its cost added to the amount tax is calculated on. A method whose tax status is `none` is excluded. See [Tax](/tax).

## Shipping REST endpoints

| Method | Route | Notes |
|---|---|---|
| GET | `/shipping/zones` | Zones with decoded regions, ordered by position |
| POST | `/shipping/zones` | `name`, `regions`, `position` |
| PUT | `/shipping/zones/{id}` | Partial update |
| DELETE | `/shipping/zones/{id}` | Also deletes the zone's methods |
| GET | `/shipping/zones/{id}/methods` | Enabled and disabled methods for a zone |
| POST | `/shipping/zones/{id}/methods` | `method_id`, `title`, `cost`, `tax_status`, `settings`, `enabled` |
| PUT | `/shipping/methods/{id}` | Partial update |
| DELETE | `/shipping/methods/{id}` | Remove a method |
| GET, POST, PUT, DELETE | `/shipping/classes` | List, add, rename and delete shipping classes; the slug is sent as a field |
| GET, PUT | `/shipping/packaging` | The boxes and the default box |
| POST | `/shipping/quote` | What shipping would cost for a set of lines sent to an address (the New order screen uses it) |
| POST | `/checkout/shipping` | Public: methods and costs for an address |

Reading zones, methods, classes and packaging needs view permission; every change, and the quote, needs store-manage permission. Accepted method types are `flat_rate`, `free_shipping`, `local_pickup` and any type an add-on registers; anything else is rejected with `Unknown shipping method.` `GET` and `PUT /shipping/pickup-locations` read and save the pickup locations.

## Extending the rates

Add-ons can add methods to whatever the zone matching produced, through the `ambikly_shipping_rates` filter. Injected methods must use the same `{method_id}:{id}` key shape so the cart's selection matching works on them identically. The filter receives the cart subtotal, total quantity, total weight, the line items and the destination address.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">More than flat rates</span></div>
  <p class="pro-callout__desc">Advanced Shipping adds shipping rules by cart total, weight, destination or products on top of the zones you already have. Live Shipping Rates &amp; Labels adds real-time carrier rates at checkout and shipping labels through Shippo. Shipment Tracking adds tracking numbers, carrier links and customer emails.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>

- [Advanced shipping](/addons/advanced-shipping)
- [Live Shipping Rates & Labels](/addons/shippo), with its [setup guide](/shipping-labels)
- [Shipment tracking](/addons/shipment-tracking)

## Next

[Tax](/tax) — rate tables, matching rules, and how tax is applied to a cart.
