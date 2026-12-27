---
title: "Advanced Reports"
description: "Cohort retention, RFM segmentation, top customers and CSV exports from your order history. Four read-only reports computed directly from your orders and customers — no new…"
prev:
  text: "Abandoned Cart Recovery"
  link: /addons/abandoned-cart
next:
  text: "Advanced Shipping"
  link: /addons/advanced-shipping
---

# Advanced Reports <span class="pro-pill">PRO</span>

> Cohort retention, RFM segmentation, top customers and CSV exports from your order history.

<p><strong>Category:</strong> Admin · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Advanced Reports</span></p>

## What it does

Four read-only reports computed directly from your orders and customers — no new tables, no background jobs. Cohort groups customers by first-purchase month and shows net revenue per month since; RFM scores every customer on recency, frequency and spend and buckets them into named segments; Top Customers ranks by net spend; Export returns orders or customers for a date range. A sale counts when the money arrives, by the same rule as the free plugin's Dashboard and Reports screen, and only orders in your store currency are added up.

## Capabilities

- Cohort grid: first-purchase month vs revenue month (3 to 36 months), netting refunds
- RFM segments: Champions, Loyal Customers, New Customers, At Risk, Hibernating, Promising
- Recency, frequency and spend steps you set; entered in any order, they are sorted before scoring
- Top-customers ranking by net spend (5–100 rows)
- CSV export for orders or customers, up to 366 days and 5,000 rows per request
- Counts a sale when the money is received, the same rule the rest of the store's reports use
- Adds up orders in the store currency only, so totals in different currencies are never mixed
- Readable by any staff role that can view the store, not just admins

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Advanced Reports</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Advanced Reports</span>.

| Setting | What it controls |
| --- | --- |
| **Recency steps** | Days since the last order at which a customer drops to the next recency score. Lowest first, separated by commas. Default “30,90,180,365”. |
| **Frequency steps** | Number of orders at which a customer moves up to the next frequency score. Default “1,3,6,12”. |
| **Spend steps** | Total spent, in your store currency, at which a customer moves up to the next spend score. Default “100,500,1000,5000”. |

## Where it appears

**In the admin**

- Cohort retention report
- RFM segments report
- Top customers report
- Orders / customers export

## For developers

**REST routes**

- `GET /ambikly-pro/v1/reports/cohort`
- `GET /ambikly-pro/v1/reports/rfm`
- `GET /ambikly-pro/v1/reports/top-customers`
- `GET /ambikly-pro/v1/reports/export`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Which orders count toward these reports?

Orders the store has been paid for, with refunds netted out — the same rule the free plugin’s Dashboard and Reports screen use. Pending, on-hold, canceled and failed orders are left out, and a part-paid order counts only its paid part.

### Can I change the RFM thresholds?

Yes. Recency, frequency and spend steps are each a comma-separated list in the add-on settings, lowest first.

### How large can an export be?

Up to 5,000 rows, with the date span clamped to 366 days so a single response stays bounded.

### What about orders in other currencies?

These reports add up orders in your store currency only, so 900 euros and 100 dollars are never summed into one figure. An order with no currency recorded counts in the store currency.

## Works well with

[Multi-vendor](/addons/multi-vendor) · [CRM Sync](/addons/crm-sync) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Advanced Reports is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
