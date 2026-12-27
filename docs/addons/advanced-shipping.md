---
title: "Advanced Shipping"
description: "Conditional shipping rates driven by cart subtotal, quantity, weight, destination or contents — several options at once. A rule engine that plugs into the core shipping-rates…"
prev:
  text: "Advanced Reports"
  link: /addons/advanced-reports
next:
  text: "Advanced Variations"
  link: /addons/advanced-variations
---

# Advanced Shipping <span class="pro-pill">PRO</span>

> Conditional shipping rates driven by cart subtotal, quantity, weight, destination or contents — several options at once.

<p><strong>Category:</strong> Physical · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Advanced Shipping</span></p>

## What it does

A rule engine that plugs into the core shipping-rates filter. Rules are checked in priority order, and every rule that matches is offered to the shopper as its own shipping option beside the zone's own methods, so "Standard" and "Express" can be two rules. A rule marked Stop here ends the check when it matches, which lets a "Free over 100" rule placed first hide the paid ones. Each rule carries its own tax status. If nothing matches and no zone method applies, an optional flat fallback is offered. Rules are created, edited and deleted from the admin over REST with full validation.

## Capabilities

- Conditions: cart subtotal, item quantity and weight ranges, destination country, state and postcode, product, category and shipping class
- Postcode lists with exact codes, wildcards (900*) and numeric ranges (90000...90299)
- State entries as a code for any country (CA) or country and state (US:CA)
- Category condition matches the product's category or any category above it
- Results: free, flat, percentage of subtotal, or per item
- Every matching rule offered as its own option; Stop here ends the check at a rule
- Tax status per rule: taxable under the store's shipping tax rules, or never taxed
- Priority ordering with a stable tie-break; up to 200 active rules
- Optional fallback flat rate when nothing else is offered
- Rejects invalid ranges, postcode ranges and unknown result types at save time; amounts floored at zero

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Advanced Shipping</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: one shipping option at checkout per matching rule, titled from the rule.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Advanced Shipping</span>.

| Setting | What it controls |
| --- | --- |
| **Fallback flat rate** | Offered only when no shipping zone method and no rule applies to the cart. 0 offers nothing. Default 0. |

## Where it appears

**On the storefront**

- One shipping option at checkout per matching rule, titled from the rule

**In the admin**

- Shipping rules list — create, edit, enable, delete

## For developers

**REST routes**

- `GET /ambikly-pro/v1/shipping-rules`
- `POST /ambikly-pro/v1/shipping-rules`
- `DELETE /ambikly-pro/v1/shipping-rules`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_shipping_rates`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What happens if two rules both match?

Both are offered, in priority order, as separate shipping options — unless the first has Stop here set, in which case nothing after it is offered. Rules saved before 1.2.0 behave as Stop here, so an existing checkout does not change on update.

### Can I charge shipping only to some states or postcodes?

Yes. A rule can list states (CA, or US:CA for one country) and postcodes, as exact codes, wildcards such as 900* or numeric ranges such as 90000...90299. Spaces and case are ignored, and a ZIP+4 code matches its five-digit range.

### Is shipping taxed?

Each rule has a tax status. Taxable, the default, follows the store's tax rules for shipping; None is never taxed.

### Does it talk to carrier APIs for live rates?

No. It is a rule engine evaluated against the cart. For real-time carrier rates, use [Live Shipping Rates & Labels](/addons/shippo), which can sit in the same zone.

## Works well with

[Shipment Tracking](/addons/shipment-tracking) · [Multi-vendor](/addons/multi-vendor) · [Live Shipping Rates & Labels](/addons/shippo)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Advanced Shipping is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
