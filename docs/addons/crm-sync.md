---
title: "CRM Sync"
description: "Pushes new customers, paid orders and captured leads to Mailchimp or HubSpot. Listens for registrations, paid orders and popup leads, logs every event to an audit table and…"
prev:
  text: "Checkout Field Editor"
  link: /addons/checkout-field-editor
next:
  text: "Download Analytics"
  link: /addons/download-analytics
---

# CRM Sync <span class="pro-pill">PRO</span>

> Pushes new customers, paid orders and captured leads to Mailchimp or HubSpot.

<p><strong>Category:</strong> Admin · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → CRM Sync</span></p>

## What it does

Listens for registrations, paid orders and popup leads, logs every event to an audit table and dispatches it through Ambikly’s durable job queue with exponential backoff. Mailchimp gets an audience-member upsert with name, last order and lifetime spend merge fields, and new contacts join with the status you choose — subscribed, double opt-in or order history only. HubSpot gets a contact upsert by email with lifetime revenue. Lifetime spend is read from the store when the push is made, in the store currency, with canceled and failed orders left out and refunds taken off. The add-on panel shows sync counts by state and the log of recent pushes, where a failed one can be retried.

## Capabilities

- Three sync sources — customers, orders, popup leads — each independently toggleable
- Every attempt logged with status, attempts and last error
- Retries via the shared job queue: 5 attempts, 1m / 5m / 30m / 2h / 6h backoff
- Retry one failed push, or every failed push, from the log
- Order sync fires on both paid and checkout-completed, so offline-payment stores sync too
- Mailchimp contact status for new contacts: subscribed, double opt-in or not subscribed
- Lifetime spend sent as a true running total, not the last order's amount
- Mailchimp data center derived from the key; audience id validated
- HubSpot upsert by email so returning customers update their record

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>CRM Sync</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → CRM Sync</span>.

| Setting | What it controls |
| --- | --- |
| **Send to** | Choose Nothing (not connected), Mailchimp or HubSpot. Default “Nothing (not connected)”. |
| **API key** | Your Mailchimp or HubSpot private app key. Stored on your server and masked in the admin. |
| **Mailchimp audience ID** | In Mailchimp, Audience, then Settings, then Audience name and defaults. |
| **Mailchimp data center** | The part of your API key after the dash. |
| **Add new Mailchimp contacts as** | Buying something is not agreeing to marketing email. Choose "Ask them to confirm" to have Mailchimp send its own opt-in email, or "Not subscribed" to keep the contact for order history only. Contacts already in your audience keep the status they have. Default “Subscribed”. |
| **Completed orders** | Send each paid order, with the customer's lifetime spend. On by default. |
| **New customers** | Send each new customer account. On by default. |
| **Emails collected by popups** | Send emails captured by Popup Campaigns. On by default. |

## Where it appears

**In the admin**

- CRM sync status — counts by state
- Sync log with retry for failed pushes

## Third-party services

This add-on talks to:

- Mailchimp Marketing API
- HubSpot CRM API

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/crm-sync/status`
- `GET /ambikly-pro/v1/crm-sync/log`
- `POST /ambikly-pro/v1/crm-sync/log/{id}/retry`
- `POST /ambikly-pro/v1/crm-sync/log/retry-failed`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `user_register`
- `ambikly_order_paid`
- `ambikly_checkout_completed`
- `ambikly_popup_lead_captured`
- `ambikly_job_crm_sync_dispatch`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What happens if the CRM is down?

The audit row stays pending and the job queue retries with exponential backoff up to 5 attempts before marking it failed. A failed push can then be retried by hand from the log.

### Is there inbound sync from the CRM?

No — sync is one-way, from your store to the CRM.

### Will buyers be subscribed to my marketing emails?

You decide. In Mailchimp, new contacts can be added as subscribed, asked to confirm through Mailchimp's own opt-in email, or kept as not subscribed for order history only. A contact already in your audience keeps the status it has.

### Do I need to set the Mailchimp data center?

Usually not; it is derived from the API key. The setting is a fallback for unusual key formats.

## Works well with

[Popup Campaigns](/addons/popup-campaigns) · [Subscriptions](/addons/subscriptions) · [Integrations](/addons/integrations)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">CRM Sync is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
