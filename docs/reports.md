---
title: Reports
description: The Reports screen and its twelve built-in reports, including Compare products and Order sources, how the date range and comparison work, and which orders count as sales.
prev:
  text: "B2B companies & Net Terms"
  link: /b2b-companies
next:
  text: "Blocks & store pages"
  link: /blocks
---

# Reports

Ambikly's reports are computed from the orders table when you open them. There are no rollup tables and nothing to rebuild, so the figures always reflect your orders as they are now.

## The Reports screen

Open <span class="screen-path">Ambikly → Reports</span>. The report list runs down the left (a **Report** menu on phones), and one set of controls at the top applies to every report:

| Control | Choices |
|---|---|
| **Date range** | Today, Last 7 days, Last 30 days, Last 90 days, This month, Last month, This quarter, Last quarter, This year, Custom range (**From** and **To**) |
| **Compare to** | Previous period, Same period last year, No comparison |
| **Currency** | Shown only when the store has orders in more than one currency. Amounts in different currencies are never added together |

The line under the controls prints the exact dates the report covers, the dates it is compared with, and the store's timezone. Presets are worked out in the store's timezone, not the browser's.

Each report is its own link (`?report=refunds&range=last_30_days`), so you can bookmark it, send it to someone or open it in a new tab. Every table has an **Export CSV** button, every chart can be switched to a table, and each report ends with a **How this is calculated** note.

## The reports

| Report | What it shows |
|---|---|
| **Overview** | Net sales, gross sales, awaiting payment, orders, average order value, new customers, repeat purchase rate and refund rate, each against the comparison period |
| **Orders** | How many orders, in what status, and when they come in |
| **Revenue** | Gross sales, discounts, refunds, shipping, tax and net, by day, week or month |
| **Refunds** | What was refunded, when, for which products and why, with the refund rate |
| **Products** | What sold, by product and by category, and what did not |
| **Compare products** | Two to five products side by side. See [below](#compare-products) |
| **Customers** | New and returning customers, orders per customer and average lifetime value |
| **Coupons** | Which coupons were used, the discount they gave and the revenue of those orders |
| **Payment methods** | Orders, revenue, failed orders and failed attempts for each way of paying |
| **Taxes** | Tax collected by country and rate, and the export an EU OSS VAT return needs. See [Tax](/tax) |
| **Order sources** | Which campaigns, sites and landing pages brought in the sales. See [below](#order-sources) |
| **Locations** | Where orders come from, by country and by state or region |

Pro add-ons add their own reports to the same list while they are switched on: **Subscriptions** (Subscriptions add-on), **Licenses** (Software Licensing Pro), **Currencies** (Multi-Currency) and **Customer insights** (Advanced Reports).

## Which orders count as sales

This is the most important thing to understand about the figures.

- **A sale is money the store received**: an order that was paid (even if it was refunded later), or the paid part of an order that is part paid.
- Orders still waiting for their money (pending, on hold, a bank transfer, check or cash on delivery not yet received, an unpaid company invoice) are not sales. They are shown as **Awaiting payment** and count once they are paid.
- Cancelled and failed orders never count.
- **Gross sales** is the order total after discounts, with shipping, tax and fees. **Net sales** is gross sales minus refunds.
- **Refunds are counted on the day the refund was made**, not the day of the order. An order sold in March and refunded in April lowers April. A partial refund counts for the amount refunded.

<div class="ui-tip"><strong>Tip:</strong> Product revenue is the total of a product's order lines after line discounts. Order-level shipping is not part of it, so the Products report total can be lower than gross sales. Refunds belong to the order, not to one line, so they are not taken off product figures; the Refunds report estimates them by product.</div>

## Compare products

<span class="screen-path">Ambikly → Reports → Compare products</span>

<ol class="step-list">
  <li>Under <strong>Products to compare</strong>, search by name or SKU and pick two to five products.</li>
  <li>The <strong>Side by side</strong> table lists, for each product: units sold, revenue, orders, average price, refunded, units refunded, refund rate and net revenue. The highest figure in each row is in bold.</li>
  <li>The chart below shows how each one sold over the period, by revenue or by units.</li>
</ol>

The chosen products are kept in the link, so a comparison can be bookmarked or sent. A deleted product still appears, marked "(deleted)".

## Order sources

<span class="screen-path">Ambikly → Reports → Order sources</span>

When a shopper arrives, Ambikly notes the campaign tags in the link (UTM), the referring site and the first page they landed on, and records them on the order when they buy. This report groups the sales by:

- **Sales by channel**: Campaign, Referral, Direct, and "Not a checkout order" for orders created by staff or imported.
- **Sales by source**, **campaign** or **landing page**, switched with the **Group by** control.

The cards at the top show the share of orders with a known source, the top source and gross sales in the period.

Recording is controlled by **Record where orders come from** under <span class="screen-path">Ambikly → Settings → Advanced</span>. It is on by default, kept in one first-party cookie for 90 days and sent nowhere else, and skipped for shoppers whose browser sends Do Not Track or Global Privacy Control. With it off, the report says so and new orders count as direct. Each order also shows its source on the order screen; see [Orders](/orders).

## The Dashboard

The Dashboard is a shorter view of the same figures for the last 7, 30 or 90 days or this year: gross sales, orders, awaiting payment and new customers, a **Sales over time** chart with refunds as their own red columns, best-selling products, recent orders and a **Recent activity** card. See [A tour of the admin](/admin-tour#dashboard).

## Permissions

Reports need the `ambikly_view_store` capability, so a Support Agent can read every report and change nothing. A custom role sees Reports only if its **Reports** area is set to View (reports have no Manage level). See [Roles & permissions](/roles).

## For developers

Every report is a `GET` route under `/wp-json/ambikly/v1/reports/`:

| Route | Report |
|---|---|
| `overview`, `orders`, `revenue`, `refunds`, `products`, `customers`, `coupons`, `payment-methods`, `taxes`, `sources`, `locations` | The report of the same name |
| `compare-products` | Compare products |
| `taxes/oss` | The EU OSS export |
| `dashboard` | The Dashboard's figures, chart and activity |
| `context` | The store's currencies and timezone, for the screen's controls |
| `summary`, `sales-by-day`, `top-products`, `status-breakdown`, `year-over-year` | Older single-figure routes, kept for integrations |

All of them need `ambikly_view_store`. See [Endpoint reference](/developers/endpoints). For anything the reports do not cover, query the `ambikly_orders` and `ambikly_order_items` tables directly ([Database schema](/developers/database)) or export with `wp ambikly export orders` ([WP-CLI](/developers/wp-cli)).

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Cohort retention and RFM segments</span></div>
  <p class="pro-callout__desc">Advanced Reports adds a Customer insights report: top customers by spend, cohort retention by first-order month, and RFM segments. It covers your whole order history, so the date range does not apply to it.</p>
  <a class="pro-callout__cta" href="/addons/advanced-reports">See Advanced Reports →</a>
</div>

## Where to go next

- [Orders](/orders): the statuses these reports count.
- [Refunds & cancellations](/refunds): how a refund moves gross and net.
- [Tax](/tax): the Taxes report and the OSS export.
- [Advanced Reports](/addons/advanced-reports): cohorts and RFM.
