---
title: "Checkout Field Editor"
description: "Hide, rename, reorder and require the checkout's own fields, and add your own to billing, shipping or the order — answers are saved on the order. Builds on the free plugin's…"
prev:
  text: "Authorize.Net Payments"
  link: /addons/gateway-authorize-net
next:
  text: "CRM Sync"
  link: /addons/crm-sync
---

# Checkout Field Editor <span class="pro-pill">PRO</span>

> Hide, rename, reorder and require the checkout's own fields, and add your own to billing, shipping or the order — answers are saved on the order.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Checkout Field Editor</span></p>

## What it does

Builds on the free plugin's checkout field list under Settings → Checkout. The checkout's built-in fields (name, email, company, address, phone, order note) are set there — hidden, optional or required, renamed and moved — and this add-on adds the store's own custom fields to the same list, so editing in either screen changes the same thing. Each custom field declares a section (billing, shipping or order), a label, a type, a placeholder, options for a select, a position and a required flag. The live checkout renders every field in its section, validates required ones, and saves the answers on the order with the labels they were asked under. The answers show in the admin order view under Additional details, in the order emails and on the shopper's own order page in My Account. A layout saved before 1.2.0 is moved over to the shared list once, unchanged.

## Capabilities

- Custom fields added to the free plugin's Settings → Checkout field list
- Field types: text, textarea, email, phone, number, select, checkbox and country
- Billing, shipping or order section, with a position in one numbering alongside built-in fields
- Required custom fields validated at checkout
- Answers saved on the order with the label the shopper saw
- Answers shown in the admin order view, the order emails and My Account's order page
- Option to ask for a billing address on orders that do not ship
- Ids that clash with the checkout's own field names are rejected on save
- Labels, placeholders and options sanitized on save; read needs view-store, write needs manage-store
- Email, billing country and the address lines an order needs stay on and required whatever is saved

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Checkout Field Editor</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: custom fields on the checkout form, in billing, shipping or order details.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Checkout Field Editor</span>.

| Setting | What it controls |
| --- | --- |
| **Checkout fields** | The field list edited in the panel, shared with Settings → Checkout. Only your custom fields are stored by the add-on. |
| **Ask for a billing address on orders that do not ship** | Downloads and services ask only for a name, email and country unless this is on. Turn it on when your invoices need a full address. Off by default. |

## Where it appears

**On the storefront**

- Custom fields on the checkout form, in billing, shipping or order details
- Additional details section on the shopper's order page in My Account

**In the admin**

- Field list in the add-on settings panel, shared with Settings → Checkout
- Additional details on each order in the admin order view

## When to use it

### A B2B checkout

A wholesale supplier adds a required Company VAT number field to the billing section. Buyers fill it in at checkout, and the answer appears on the order in the admin, in the order confirmation email and on the buyer's own order page.

### Simplifying checkout for digital goods

A store selling only downloads hides the phone and company fields and leaves the billing address off for orders that do not ship, so buyers give a name, email and country and are done.

### Delivery instructions

A florist adds a select field in the order section asking for a delivery window, and a textarea for a card message. Both answers are saved on the order, so whoever packs it sees them under Additional details.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/checkout-fields`
- `POST /ambikly-pro/v1/checkout-fields`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_checkout_fields`
- `ambikly_checkout_core_fields`
- `ambikly_checkout_billing_address_always`
- `ambikly_checkout_order_saved`
- `ambikly_all_smart_tags`
- `ambikly_account_order_detail_after`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Where do I change the built-in checkout fields?

Under Settings → Checkout in the free plugin, or in this add-on's editor — both show one list. The built-in fields are stored by the free plugin; the add-on keeps only your own custom fields and adds them to that list.

### Where do the customer's answers go?

Onto the order, with the label the shopper saw. They show in the admin order view under Additional details, in the order emails beside the order details, and on the shopper's own order page in My Account.

### Can I remove the email or country field?

No. The email, the billing country, the billing street when the order ships and the shipping street and country always stay on and required, because an order cannot be fulfilled without them. Every other built-in field can be hidden or made optional.

### Who can edit the checkout fields?

Reading requires the ambikly_view_store capability and saving requires ambikly_manage_store, or manage_options for either. Because Store Managers can save, every label, placeholder and option is sanitized before it is stored.

## Works well with

[One Page Checkout](/addons/one-page-checkout) · [Subscriptions](/addons/subscriptions)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Checkout Field Editor is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
