---
title: "Popup Campaigns"
description: "One email-capture popup with delay, scroll or exit-intent triggers, audience targeting and an optional coupon reveal. A single configurable modal, driven by the trigger you…"
prev:
  text: "PDF Stamping"
  link: /addons/pdf-stamping
next:
  text: "Post-purchase Upsells"
  link: /addons/post-purchase-upsells
---

# Popup Campaigns <span class="pro-pill">PRO</span>

> One email-capture popup with delay, scroll or exit-intent triggers, audience targeting and an optional coupon reveal.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Popup Campaigns</span></p>

## What it does

A single configurable modal, driven by the trigger you choose, shown to the audience you pick (visitors who have not ordered yet, guests, or everyone) and suppressed for a set number of days once seen. It never opens on the cart, checkout, order-received or account pages, right after something is added to the cart, or, if you like, for shoppers who already have something in their cart. Submissions are rate limited per IP, de-duplicated into a leads table you can search, export and delete, and fire an event other add-ons act on: CRM Sync forwards them to Mailchimp or HubSpot.

## Capabilities

- Three triggers: time delay, scroll depth, exit intent
- Audience: visitors who have not ordered yet (default), visitors who are not signed in, or everyone
- Never shown on the cart, checkout, pay, order-received or account pages, or right after an add to cart
- Optionally skips shoppers who already have something in their cart
- Frequency capping for N days after being seen
- Coupon code revealed only after a submission, never in the page HTML
- Per-IP limit of 10 submissions per 5 minutes; no page nonce, so cached pages keep working
- Emails de-duplicated in a leads table
- Fires ambikly_popup_lead_captured for downstream syncing
- Editable heading, text, button label and success message; pause switch keeps the settings

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Popup Campaigns</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: popup modal with email capture form.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Popup Campaigns</span>.

| Setting | What it controls |
| --- | --- |
| **Show the popup** | Turn off to pause the campaign and keep its settings. On by default. |
| **Heading** | The popup's headline. Default “Get 10% off your first order”. |
| **Text under the heading** | A line of supporting text under the headline. Default “Subscribe to our newsletter for the welcome discount.” |
| **Button text** | The label on the sign-up button. Default “Subscribe”. |
| **Message after signing up** | Shown in place of the form once the visitor signs up. Default “Thanks for subscribing!” |
| **Coupon code to show after signing up** | Optional. Shown together with the message above. |
| **When to show it** | The trigger that opens the popup. Default “After a delay”. |
| **Delay** | Google times a page by when its largest element appears. A popup that opens before the visitor scrolls or taps is usually that element, so a short delay makes the store look slow in PageSpeed and Search Console. Showing it after scrolling never does. Default 5 seconds. |
| **Scroll depth** | How far down the page the visitor scrolls before the popup opens, when the trigger is scrolling. Default 40 % of the page. |
| **Once seen, do not show it again for** | 0 shows it on every visit. Default 1 day. |
| **Skip shoppers who already have something in their cart** | A shopper who is already buying is not interrupted. The popup never opens on the cart, checkout, order or account pages, or right after something is added to the cart. On by default. |
| **Who sees it** | The audience the popup is shown to. Default “Visitors who have not ordered yet”. |

## Where it appears

**On the storefront**

- Popup modal with email capture form

**In the admin**

- Popup leads list with search
- CSV export of leads
- Delete a lead or bulk delete

## For developers

**REST routes**

- `POST /ambikly-pro/v1/popup-leads`
- `GET /ambikly-pro/v1/popup-leads`
- `GET /ambikly-pro/v1/popup-leads/export`
- `DELETE /ambikly-pro/v1/popup-leads/{id}`
- `POST /ambikly-pro/v1/popup-leads/bulk-delete`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `wp_footer`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Will existing customers see the welcome-discount popup?

Not by default. The audience is visitors who have not ordered yet, so a signed-in customer with an order is skipped. You can switch the audience to guests only or to everyone.

### Can someone read the coupon code without signing up?

No. It is returned only in the response to a form submission.

### Can the capture endpoint be spammed?

It is limited to 10 submissions per IP per 5 minutes. It deliberately carries no nonce, because a nonce baked into a cached or long-open page goes stale and would block real sign-ups.

### Does a quick popup hurt my PageSpeed score?

It can. A popup that opens before the visitor scrolls or taps is often the largest element Google measures, so a short delay makes the store look slow. A longer delay, scroll or exit intent avoids that.

### Can I run several campaigns at once?

No. This is deliberately the one-popup, one-goal version.

## Works well with

[CRM Sync](/addons/crm-sync) · [Dynamic Pricing](/addons/dynamic-pricing)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Popup Campaigns is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
