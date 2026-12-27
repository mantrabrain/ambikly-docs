---
title: "Abandoned Cart Recovery"
description: "Automatically emails shoppers who left items in their cart, with a one-click link back to it, and counts the carts the reminders win back. A 15-minute scan looks at the…"
prev:
  text: "All add-ons"
  link: /addons/
next:
  text: "Advanced Reports"
  link: /addons/advanced-reports
---

# Abandoned Cart Recovery <span class="pro-pill">PRO</span>

> Automatically emails shoppers who left items in their cart, with a one-click link back to it, and counts the carts the reminders win back.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Abandoned Cart Recovery</span></p>

## What it does

A 15-minute scan looks at the store's own carts table for carts with items, a captured email and no matching order since the cart went idle. Up to three reminder emails go out at offsets you set, each with a resume link that restores the cart and lands the shopper on the cart page, and a signed link to stop cart reminders. The reminders are store emails, so their wording, switch, preview and test send live on the Emails screen. The Abandoned carts screen lists idle carts with the reminders each has had, and shows what the reminders brought back over a window of days: reminders sent, carts resumed, recovered orders and their revenue after refunds, and recovered orders still awaiting payment.

## Capabilities

- Recurring 15-minute scan over the core carts table — no separate copy of your carts
- Three reminder stages at offsets you set (the first no sooner than 15 minutes), with an optional coupon code in the third email
- Resume link restores the cart and redirects to the cart page
- Skips any cart whose email completed an order since the cart went idle
- Per-episode send log, so a resumed-then-reabandoned cart gets a fresh sequence
- Signed unsubscribe link and one-click List-Unsubscribe header in every reminder; an opt-out covers every later cart
- Recovery stats: reminders sent, carts resumed, recovered orders and recovered revenue after refunds
- An order counts as recovered when its cart was reminded in the previous 30 days; unpaid bank-transfer or check orders show as awaiting payment, not revenue
- Reminder wording, switches, preview and test send on the store's Emails screen
- Adds database indexes on activation so the scan stays fast at volume

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Abandoned Cart Recovery</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: reminder emails with the cart's line items and a button back to the cart.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Abandoned Cart Recovery</span>.

| Setting | What it controls |
| --- | --- |
| **First reminder** | How long after a cart is left before the first email goes out. 60 minutes is one hour; the shortest is 15. Default 60 minutes. |
| **Second reminder** | Counted from when the cart was left. 1440 minutes is one day. Default 1440 minutes. |
| **Third reminder** | Counted from when the cart was left. 4320 minutes is three days. Default 4320 minutes. |
| **Coupon code for the third email** | Optional. Enter the code of a coupon you have created; it is offered in the last reminder. |

## Where it appears

**On the storefront**

- Reminder emails with the cart's line items and a button back to the cart
- Resume-cart link handler
- Confirmation page for the stop-reminders link

**In the admin**

- Abandoned carts screen — email, items, subtotal, reminders sent, last update, filterable by reminder stage
- Recovery figures for a chosen number of days — reminders sent, carts resumed, carts recovered and recovered revenue
- The three reminders on the Emails screen, with wording, preview and test send

## For developers

**REST routes**

- `GET /ambikly-pro/v1/admin/abandoned-carts`
- `GET /ambikly-pro/v1/admin/abandoned-carts/stats`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_pro_abandoned_cart_scan`
- `ambikly_order_created`
- `ambikly_store_emails`
- `cron_schedules`
- `init`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### How does it know a cart was abandoned?

A cart needs items, a customer email and no update for the configured number of minutes. If that email completed an order since the cart went idle, no reminder is sent.

### Can a customer get the same reminder twice?

No. Each send is logged against the cart’s last update; the same stage never resends for the same abandonment episode. Resuming and re-abandoning starts a new sequence.

### How do I see whether the reminders work?

The Abandoned carts screen shows, for the number of days you pick, how many reminders went out, how many carts were resumed from a reminder link and how many orders came from reminded carts, with their revenue after refunds. An order placed within 30 days of a reminder counts once; an order still awaiting payment is shown separately.

### Can a shopper stop the reminders?

Yes. Every reminder carries a signed link to stop cart reminders, plus the one-click unsubscribe header mail apps use. Once a shopper opts out, no cart reminder goes to that address again.

## Works well with

[Dynamic Pricing](/addons/dynamic-pricing) · [CRM Sync](/addons/crm-sync) · [Popup Campaigns](/addons/popup-campaigns)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Abandoned Cart Recovery is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
