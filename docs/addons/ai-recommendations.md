---
title: "Frequently Bought Together"
description: "“Customers who bought this also bought” companions from real purchase co-occurrence. A scheduled job builds a pairs table from your own order history — counted in orders…"
prev:
  text: "Flash Sales"
  link: /addons/flash-sales
next:
  text: "Gift Cards"
  link: /addons/gift-cards
---

# Frequently Bought Together <span class="pro-pill">PRO</span>

> “Customers who bought this also bought” companions from real purchase co-occurrence.

<p><strong>Category:</strong> AI · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Frequently Bought Together</span></p>

## What it does

A scheduled job builds a pairs table from your own order history — counted in orders, over a lookback window you set — keeps pairs bought together at least a minimum number of times and scores them by lift. Product pages show the top companions automatically under the product, or you place them with a shortcode; a public REST route serves the same data. Rebuilds overwrite pairs in place and then drop stale ones, so the storefront never shows an empty gap, and the add-on's panel shows when the last rebuild ran, from how many orders, and a sample of the strongest pairs.

## Capabilities

- Rebuild on an N-day schedule with a rolling lookback window
- Minimum number of shared orders before a pair is suggested, so one-off coincidences don’t surface
- Ranked by lift; canceled and failed orders left out of both sides of the score
- Score is overridable via the ambikly_recommendation_score filter
- Companions filtered to published products that are in stock, variations included
- Renders on product pages, via [ambikly_recommendations], and over REST
- Manual “Rebuild now” for store managers, guarded against two runs at once
- Last-rebuild status — when, trigger, orders read, pairs found — and a preview of the strongest pairs

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Frequently Bought Together</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: automatic section under the product on product detail pages, with your own heading.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Frequently Bought Together</span>.

| Setting | What it controls |
| --- | --- |
| **Products shown** | How many companions appear under each product. Default 4. |
| **Suggest a pair once it was bought together** | How many separate orders must contain both products before they are suggested together. Default 2 times. |
| **Refresh the suggestions every** | How often the scheduled rebuild runs. Default 1 day. |
| **Section heading** | Title above the recommendations on product pages. Default “Frequently bought together”. |
| **Use orders from the last** | Lookback window of orders the pairs are computed from. Default 365 days. |

## Where it appears

**On the storefront**

- Automatic section under the product on product detail pages, with your own heading
- [ambikly_recommendations] shortcode

**In the admin**

- Rebuild now action and last-rebuild status in the add-on panel
- Preview of the strongest product pairs

## For developers

**REST routes**

- `GET /ambikly-pro/v1/recommendations`
- `POST /ambikly-pro/v1/recommendations/rebuild`
- `GET /ambikly-pro/v1/recommendations/status`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_pro_reco_rebuild`
- `ambikly_product_detail_after`
- `ambikly_recommendation_score`
- `ambikly_storefront_content_shortcodes`
- `cron_schedules`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does this use an AI model?

No. It is a market-basket co-occurrence query over your real orders — not a language model. The score filter is the hook for swapping in a different similarity measure.

### Will out-of-stock products be recommended?

No. Only published, in-stock products are returned; a variable product counts as in stock when one of its variations is.

### How often are suggestions updated?

On the schedule you set, every day by default, from orders in the lookback window. A store manager can also rebuild on demand from the add-on panel.

## Works well with

[Product Bundles](/addons/bundles) · [Product Badges](/addons/product-badges) · [Order Bumps](/addons/order-bumps)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Frequently Bought Together is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
