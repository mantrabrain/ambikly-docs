---
title: "Affiliate System"
description: "Tracks referral links with a cookie window and records a commission on every qualifying order. Captures a referral code from the URL into a cookie and a de-duplicated visit…"
prev:
  text: "Advanced Variations"
  link: /addons/advanced-variations
next:
  text: "AI Product Descriptions"
  link: /addons/ai-descriptions
---

# Affiliate System <span class="pro-pill">PRO</span>

> Tracks referral links with a cookie window and records a commission on every qualifying order.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Affiliate System</span></p>

## What it does

Captures a referral code from the URL into a cookie and a de-duplicated visit log, snapshots it onto the order at creation, and writes a pending commission when the order is paid. Affiliates apply from a dashboard (with optional approval), then see their link, visits, referred orders and pending versus paid balances in an Affiliate tab in My Account or on any page with the shortcode. You record payouts against each affiliate — one currency at a time, once the minimum is reached — and the program's application, approval, commission and payout emails go out through the store's Emails screen.

## Capabilities

- Referral capture with a configurable link word (?ref=CODE by default), cookie window and visit log
- Referral snapshotted at order creation, so gateway webhooks and offline payments still credit it
- Commission on the goods after discounts (not shipping or tax); rate clamped 0–100%
- Self-referral blocked by matching the order email to the affiliate’s account
- Reversed on cancel, failure or full refund; prorated on partial refunds by the goods refunded
- Optional approval of new affiliates before their links count
- Affiliate tab in My Account for anyone enrolled, plus the dashboard shortcode for a public page
- Payouts recorded with method, reference and note, in one currency at a time, above a minimum payout
- Recording a payout requires the finance permission and is written to the Audit Log
- Application, approved, rejected, referral and payout emails on the store's Emails screen
- Per-affiliate status (active, pending, suspended, rejected) and rate override

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Affiliate System</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: [ambikly_affiliate_dashboard] shortcode — sign-up, link, rate, visits, orders, pending and paid totals.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Affiliate System</span>.

| Setting | What it controls |
| --- | --- |
| **Default commission** | The share of each referred sale paid to the affiliate, unless that affiliate has a rate of their own. Default 10%. |
| **A referral lasts** | A sale counts for the affiliate when the customer buys within this many days of following their link. Default 30 days. |
| **Word used in referral links** | As in yourstore.com/?ref=anna. Changing it breaks links that are already shared. Default “ref”. |
| **Minimum payout** | An affiliate can be paid once their unpaid commission reaches this amount. Default 50. |
| **Approve new affiliates before their links count** | New sign-ups wait as pending until you approve them; their links earn nothing until then. Off by default. |

## Where it appears

**On the storefront**

- [ambikly_affiliate_dashboard] shortcode — sign-up, link, rate, visits, orders, pending and paid totals
- Affiliate tab in My Account for enrolled customers

**In the admin**

- Affiliates list with pending applications, balances and status
- Affiliate detail with commissions and payout history
- Record a payout; approve, reject or suspend an affiliate; set a per-affiliate rate

## For developers

**REST routes**

- `GET /ambikly-pro/v1/affiliate/dashboard`
- `POST /ambikly-pro/v1/affiliate/register`
- `POST /ambikly-pro/v1/affiliate/mark-paid`
- `POST /ambikly-pro/v1/affiliate/{id}`
- `GET /ambikly-pro/v1/affiliates`
- `GET /ambikly-pro/v1/affiliates/{id}`
- `POST /ambikly-pro/v1/affiliates/{id}/payout`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_created`
- `ambikly_order_paid`
- `ambikly_order_status_changed`
- `ambikly_order_refunded`
- `ambikly_account_tabs`
- `ambikly_account_tab_affiliate`
- `ambikly_store_emails`
- `ambikly_storefront_content_shortcodes`
- `init`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Does it pay affiliates for me?

No. It records what is owed and lets you record each payout, with its method and reference, once you have sent the money outside Ambikly. The affiliate gets an email when a payout is recorded.

### Do cash-on-delivery orders earn commission?

Yes. For payment methods that never report a payment, commission settles when you move the order to processing or completed.

### What happens on a partial refund?

The pending commission is recomputed in proportion to the goods refunded. A refund of shipping or tax alone does not reduce it.

### What if an affiliate is owed in more than one currency?

A payout is always in one currency: you choose which one, and only commission in that currency is settled.

## Works well with

[Multi-vendor](/addons/multi-vendor) · [Advanced Reports](/addons/advanced-reports) · [Store Credit Wallet](/addons/store-credit)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Affiliate System is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
