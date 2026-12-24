---
title: "Flash Sales"
description: "Schedules sales that start and end themselves, on one product, chosen products, whole categories or the entire store, with a live countdown. Two kinds of schedule share one…"
prev:
  text: "Dynamic Pricing"
  link: /addons/dynamic-pricing
next:
  text: "Frequently Bought Together"
  link: /addons/ai-recommendations
---

# Flash Sales <span class="pro-pill">PRO</span>

> Schedules sales that start and end themselves, on one product, chosen products, whole categories or the entire store, with a live countdown.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Flash Sales</span></p>

## What it does

Two kinds of schedule share one engine. A per-product schedule sets a start and end on one product, or on all or some of a variable product's variations. A campaign covers chosen products, whole categories (and every category below them) or the entire store, with its own start and end, and either sells each product at its own sale price or takes a percentage off everything it covers. The schedule hooks the core on-sale and price checks, so it decides whether a discount is honored at checkout, not just whether a banner shows. Countdowns render on product pages and shop-grid cards, the card's sale badge can read "Flash sale" while a sale runs, and a shortcode puts a countdown on any landing page. Times are entered in your site's timezone.

## Capabilities

- Per-product schedule, including all or chosen variations of a variable product
- Campaigns over chosen products, whole categories (subcategories included) or the entire store
- A campaign uses each product's own sale price, or takes 1% to 95% off everything it covers
- Percent-off pricing is computed live, so nothing is written to products and the regular price returns the moment the campaign ends
- Enforces the window on the real price, not just the banner: outside it the regular price is charged
- An ended campaign keeps its products at full price until you delete it, so the price never drops again unnoticed
- Countdowns on product pages and shop-grid cards, each toggleable, with urgency styling near the end
- Custom badge text on cards and product pages while a sale runs; variable products get a badge too
- [ambikly_flash_sale ends="..."] shortcode for landing pages
- Validates on save: a schedule needs a future end, and products or variations need a sale price below the regular price unless a percentage is set

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Flash Sales</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: countdown banner on product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Flash Sales</span>.

| Setting | What it controls |
| --- | --- |
| **Text before the countdown** | As in "Sale ends in 02:14:09". Default “Sale ends in”. |
| **Show the countdown on product cards** | On by default. |
| **Show the countdown on product pages** | On by default. |
| **Badge text during a flash sale** | Shown on product cards and pages while a flash sale runs, in place of "Sale". Leave empty to keep the usual sale badge. Default “Flash sale”. |
| **Highlight the countdown in the last** | The countdown stands out more once less than this is left. Default 60 minutes. |

## Where it appears

**On the storefront**

- Countdown banner on product pages
- Compact countdown on shop-grid cards
- Flash sale badge on cards and product pages while a sale runs
- [ambikly_flash_sale] shortcode with ends and label attributes

**In the admin**

- Per-product flash sale schedules, list, create, delete
- Flash sale campaigns, list, create, edit, delete, with scope (products, categories, store), start, end and optional percentage off

## For developers

**REST routes**

- `GET /ambikly-pro/v1/flash-sales`
- `POST /ambikly-pro/v1/flash-sales`
- `DELETE /ambikly-pro/v1/flash-sales`
- `GET /ambikly-pro/v1/flash-sales/campaigns`
- `POST /ambikly-pro/v1/flash-sales/campaigns`
- `DELETE /ambikly-pro/v1/flash-sales/campaigns`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_on_sale`
- `ambikly_variation_on_sale`
- `ambikly_product_campaign_price`
- `ambikly_variation_campaign_price`
- `ambikly_product_card_badges`
- `ambikly_product_card_actions`
- `ambikly_product_detail_body`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does the sale price actually stop when the timer runs out?

Yes. Outside the window the sale price, or the campaign's percentage, is not honored at checkout, so the timer and the charged price can't disagree. When a countdown ends on an open page, the script swaps in the regular price without a reload.

### Can I schedule a sale on a variable product?

Yes. A schedule can cover all of a product's variations or only the ones you choose. Each variation keeps its own sale price, and a covered variation is on sale only while the window is open. Variations the sale does not cover behave as before.

### What is the difference between a schedule and a campaign?

A schedule is one product. A campaign covers many at once, chosen products, whole categories or the whole store, with its own start and end. A product covered by several running schedules stays on sale while any of them runs, and its countdown shows the latest end.

### Do I have to set sale prices before a campaign?

Only if the campaign uses the products' own sale prices. A campaign with a percentage off applies to everything it covers, sale price or not, and a product's own lower sale price still wins.

### Do I need a cron job?

No. The countdown runs in the browser and the window check happens live on each price evaluation.

## Works well with

[Product Badges](/addons/product-badges) · [Dynamic Pricing](/addons/dynamic-pricing) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Flash Sales is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
