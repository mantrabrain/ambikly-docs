---
title: "Integrations"
description: "Purchases open courses, memberships, community spaces and roles in the plugins you already run, and tag buyers in FluentCRM. A product can grant LearnDash courses and groups…"
prev:
  text: "Gift Cards"
  link: /addons/gift-cards
next:
  text: "Live Shipping Rates & Labels"
  link: /addons/shippo
---

# Integrations <span class="pro-pill">PRO</span>

> Purchases open courses, memberships, community spaces and roles in the plugins you already run, and tag buyers in FluentCRM.

<p><strong>Category:</strong> Admin · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Integrations</span></p>

## What it does

A product can grant LearnDash courses and groups, Tutor LMS, LearnPress and MasterStudy courses, LifterLMS courses and memberships, FluentCommunity spaces and courses, or a WordPress role. Access is granted when the order is paid, in the same request, so a buyer who clicks through from the thank-you page is already enrolled, and it is taken back on a full refund, a refunded line, a cancel or the end of the subscription that pays for it. A ledger records every grant, so a repeated payment notice grants nothing twice and a refund never removes access the customer had before or still has through another purchase. FluentCRM gets the buyer as a contact with store-wide and per-product tags and lists, nine automation triggers, a purchase history tab and If/else conditions. Fluent Support shows the customer's orders and subscriptions beside each ticket. Each part runs only when its plugin is active.

## Capabilities

- Course and membership access in LearnDash, Tutor LMS, LifterLMS, LearnPress and MasterStudy
- FluentCommunity spaces and courses
- WordPress role granted next to the account's existing roles; roles that can edit content or run the store cannot be sold
- Granted on payment and removed on full refund, refunded line, cancel or subscription end
- Access the customer already had, or still has through another purchase, is never taken away
- Guest buyers get an account with their order email and a set-password email
- Failed grants and removals logged with the reason and retried by the job queue with backoff
- FluentCRM contact created or updated with the order's name, phone and billing address
- Store-wide and per-product FluentCRM tags and lists, with optional removal on refund, cancel or subscription end
- New FluentCRM contacts added as subscribed, pending (double opt-in) or transactional
- Nine FluentCRM automation triggers: order paid, completed, refunded and canceled; subscription started, renewed, renewal failed, canceled and expired
- Ambikly purchase history tab on the FluentCRM contact
- FluentCRM If/else conditions: is a customer, lifetime value, paid orders, purchased products, active subscription
- Fluent Support widget with the customer's orders and subscriptions beside each ticket
- Each connector runs only while its plugin is active; ambikly_integrations_connectors adds your own

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Integrations</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: courses, spaces, memberships and roles open as soon as the order is paid.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Integrations</span>.

| Setting | What it controls |
| --- | --- |
| **Create an account for guest buyers** | Courses need a WordPress account. A guest who buys one gets an account with their order email, and WordPress emails them a link to set a password. On by default. |
| **Remove access when an order is refunded or canceled** | A full refund, a cancel, or a refund of the whole line. Access the customer had before, or still has through another purchase, is kept. On by default. |
| **When a subscription ends** | A canceled subscription keeps access until the end of the period that was paid for. Default “Remove its access”. |
| **Add buyers to FluentCRM** | Creates or updates the contact with the order’s name, phone and billing address, and adds the tags and lists below and those set on each product. On by default. |
| **Add new contacts as** | Buying something is not agreeing to marketing email. "Pending" has FluentCRM send its double opt-in email; "Transactional" keeps the contact for order email only. A contact already in FluentCRM keeps its status. Default “Subscribed”. Shown when “Add buyers to FluentCRM” is on. |
| **Tags for every paying customer** | Shown when “Add buyers to FluentCRM” is on. |
| **Lists for every paying customer** | Shown when “Add buyers to FluentCRM” is on. |
| **Tags when an order is refunded** | Shown when “Add buyers to FluentCRM” is on. |
| **Tags when an order is canceled** | Shown when “Add buyers to FluentCRM” is on. |
| **Tags when a subscription ends** | Shown when “Add buyers to FluentCRM” is on. |
| **Remove a product’s tags and lists when it is refunded, canceled or its subscription ends** | Tags the customer still earns through another paid order stay. On by default. Shown when “Add buyers to FluentCRM” is on. |
| **Show the customer’s orders beside each ticket** | On by default. |

## Where it appears

**On the storefront**

- Courses, spaces, memberships and roles open as soon as the order is paid
- Account created for guest buyers of courses, with a set-password email from WordPress

**In the admin**

- Supported plugins list showing which are active, with a link to find the others in Add Plugins
- Access history: every course, space, membership and role granted or taken back, with Retry for those that need attention
- Access and CRM section on each product's edit screen
- Order activity feed lines for every grant and removal
- FluentCRM triggers, conditions and purchase history tab inside FluentCRM
- Customer orders and subscriptions beside each Fluent Support ticket

## Third-party services

This add-on talks to:

- LearnDash
- Tutor LMS
- LifterLMS
- LearnPress
- MasterStudy LMS
- FluentCommunity
- FluentCRM
- Fluent Support

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/integrations/status`
- `GET /ambikly-pro/v1/integrations/targets`
- `GET /ambikly-pro/v1/integrations/crm/tags`
- `GET /ambikly-pro/v1/integrations/crm/lists`
- `GET /ambikly-pro/v1/integrations/products/{id}`
- `POST /ambikly-pro/v1/integrations/products/{id}`
- `GET /ambikly-pro/v1/integrations/log`
- `POST /ambikly-pro/v1/integrations/log/{id}/retry`
- `POST /ambikly-pro/v1/integrations/orders/{id}/grant`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_paid`
- `ambikly_order_refunded`
- `ambikly_order_items_refunded`
- `ambikly_order_status_changed`
- `ambikly_subscription_created`
- `ambikly_subscription_renewed`
- `ambikly_subscription_resumed`
- `ambikly_subscription_renewal_failed`
- `ambikly_subscription_cancelled`
- `ambikly_subscription_expired`
- `fluent_crm/purchase_history_providers`
- `fluentcrm_automation_condition_groups`
- `fluentcrm_ajax_options_ambikly_products`
- `fluent_support/customer_extra_widgets`
- `init`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need every LMS installed?

No. Each connector only runs when its plugin is active, so the add-on can stay on while you use one LMS, or none and only FluentCRM.

### What happens on a refund?

A full refund, a refund of the whole line, a cancel or the end of the subscription takes back what that order granted. Access the customer had before the order, or still has through another purchase, is kept. The refund setting can be turned off.

### What if an LMS refuses an enrollment?

The failure is written to the access history with its reason and retried automatically with backoff. You can also retry it by hand from the add-on.

### Does buying add people to my marketing list?

Only as you choose. New FluentCRM contacts can be added as subscribed, as pending so FluentCRM sends its double opt-in email, or as transactional. A contact already in FluentCRM keeps its status.

### Does it send orders to Zapier or Make?

No. Outgoing webhooks are the free plugin's Settings → Webhooks; this add-on does not duplicate them.

## Works well with

[Subscriptions](/addons/subscriptions) · [CRM Sync](/addons/crm-sync) · [Software Licensing Pro](/addons/license-pro)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Integrations is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
