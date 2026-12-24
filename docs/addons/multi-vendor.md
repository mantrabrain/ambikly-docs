---
title: "Multi-vendor"
description: "Vendor signups, per-vendor dashboards and recorded earnings on every sale they make. Vendors apply through a shortcode form, you approve, reject or suspend them, and each…"
prev:
  text: "Multi-Currency"
  link: /addons/multi-currency
next:
  text: "One Page Checkout"
  link: /addons/one-page-checkout
---

# Multi-vendor <span class="pro-pill">PRO</span>

> Vendor signups, per-vendor dashboards and recorded earnings on every sale they make.

<p><strong>Category:</strong> Physical · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Multi-vendor</span></p>

## What it does

Vendors apply through a shortcode form, you approve, reject or suspend them, and each paid order writes one earnings row per vendor line (gross, platform commission and vendor net) with coupon discounts prorated. Product pages say "Sold by" the vendor, linking to the shop filtered to their products. Vendors see their status, orders and pending versus paid earnings in a dashboard, on a shortcode page or in their own My Account tab. You assign products, set per-vendor rates and mark earnings paid, which needs the finance permission. Applications, approvals, rejections, vendor orders and payouts each send an email to the vendor and to you, editable on the Emails screen.

## Capabilities

- Application and approval flow, with optional auto-approve and a switch to close applications
- "Sold by" line on product pages, linking to the vendor's products
- Vendor dashboard on a shortcode page and as a My Account tab for anyone who applied
- Per-vendor earnings rows: gross, platform commission, vendor net
- Coupon discounts prorated so vendors aren't paid on revenue never collected
- Vendor share clamped 0-100%; self-purchase earnings blocked
- Earnings reversed on cancel or full refund; recomputed on partial refunds
- Mark-paid settles a vendor's pending earnings and needs the finance permission
- Emails for applications, approvals, rejections, new vendor orders and payouts
- Payout details hidden from read-only staff

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Multi-vendor</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: [ambikly_vendor_dashboard] shortcode.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Multi-vendor</span>.

| Setting | What it controls |
| --- | --- |
| **Vendor's share of each sale** | The store keeps the rest. A vendor can be given a share of their own. Default 80%. |
| **Approve vendor applications automatically** | When off, each application waits for you under Vendors. Off by default. |
| **Let people apply to become a vendor** | On by default. |

## Where it appears

**On the storefront**

- [ambikly_vendor_dashboard] shortcode
- [ambikly_vendor_signup] shortcode
- Vendor dashboard tab in My Account
- "Sold by" line on product pages

**In the admin**

- Vendor list
- Approve, reject or suspend
- Per-vendor commission rate and payout details
- Assign a product to a vendor
- Mark pending earnings paid
- Vendor emails under Emails

## For developers

**REST routes**

- `GET /ambikly-pro/v1/vendors/me`
- `POST /ambikly-pro/v1/vendors/signup`
- `GET /ambikly-pro/v1/vendors`
- `POST /ambikly-pro/v1/vendors/{id}/approve`
- `POST /ambikly-pro/v1/vendors/{id}/reject`
- `POST /ambikly-pro/v1/vendors/{id}/suspend`
- `POST /ambikly-pro/v1/vendors/{id}`
- `POST /ambikly-pro/v1/products/{id}/vendor`
- `POST /ambikly-pro/v1/vendors/{id}/mark-paid`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_paid`
- `ambikly_order_status_changed`
- `ambikly_order_refunded`
- `ambikly_product_query_filters`
- `ambikly_product_detail_body`
- `ambikly_account_tabs`
- `ambikly_store_emails`
- `ambikly_storefront_content_shortcodes`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Is the commission setting the platform's cut or the vendor's?

The vendor's share, 80% by default. The vendor keeps that share and the platform keeps the remainder. A vendor can be given a share of their own.

### Do cash-on-delivery orders credit vendors?

Yes. Earnings are recorded when you move the order to processing or completed.

### Where do vendors find their dashboard?

On any page with the [ambikly_vendor_dashboard] shortcode, and in a Vendor dashboard tab in My Account that appears for anyone who has applied.

### Can a vendor set their own rate?

No. The rate is manager-only; a vendor may edit only their payout method and details.

## Works well with

[Affiliate System](/addons/affiliate) · [Advanced Reports](/addons/advanced-reports) · [Shipment Tracking](/addons/shipment-tracking)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Multi-vendor is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
