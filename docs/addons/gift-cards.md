---
title: "Gift Cards"
description: "Sell stored-value gift cards, send them to someone else, and let customers redeem the balance at checkout. Mark a product as a gift card (on its edit screen or by listing its…"
prev:
  text: "Frequently Bought Together"
  link: /addons/ai-recommendations
next:
  text: "Integrations"
  link: /addons/integrations
---

# Gift Cards <span class="pro-pill">PRO</span>

> Sell stored-value gift cards, send them to someone else, and let customers redeem the balance at checkout.

<p><strong>Category:</strong> Marketing · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Gift Cards</span></p>

## What it does

Mark a product as a gift card (on its edit screen or by listing its ID in the settings) and every paid unit mints a uniquely coded card worth the line's price. The product page can ask for a recipient's name and email, the sender's name and a short message; those show under the line in the cart, at checkout and in the order email, and the card is emailed to the recipient once the order is paid. Shoppers redeem a card in the store's one "Discount code or gift card" field. The deduction happens atomically when the order is created, with a compare-and-swap loop so a card can never be overdrawn. Refunds credit balances back in proportion, and a fully refunded gift-card purchase voids the card it issued.

## Capabilities

- Auto-issue on payment, one card per unit, with a code prefix and optional expiry
- Send to someone else: recipient name and email, sender name and message on the product page
- Recipient, sender and message shown under the line in the cart, at checkout and in emails
- The recipient gets their own gift card email, editable on the Emails screen
- Codes redeem through the shared discount code field on the cart and checkout
- Compare-and-swap redemption so concurrent use of one code can't overdraw it
- Gift card products are not taxed or discounted when bought, so a card always sells at its face value
- Proportional credit-back on partial refunds; full restore on an order that was never paid
- A fully refunded purchase voids the card it issued
- Cards keep the currency they were bought in and are spent only in it
- Dates follow the store's timezone; bulk cancel and extend expiry, with a per-card activity ledger

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Gift Cards</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: recipient fields on gift card product pages.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Gift Cards</span>.

| Setting | What it controls |
| --- | --- |
| **Gift card products** | Optional. The IDs of products sold as gift cards, separated by commas. A product can also be marked as a gift card on its own edit screen. |
| **Code prefix** | Starts every gift card code, as in GC-9F3A-04E1-22BB-7710. Default “GC”. |
| **Gift cards expire after** | 0 means they never expire. Default 0 days. |
| **Email the recipient when a card is issued** | The wording is on the Emails screen, under Gift cards. On by default. |
| **Let shoppers send a card to someone else** | Gift card product pages ask for the recipient's name and email, the sender's name and a short note. The card is emailed to the recipient once the order is paid. On by default. |

## Where it appears

**On the storefront**

- Recipient fields on gift card product pages
- Gift card redemption in the cart and checkout discount code field
- Gift cards account tab with code, balance, expiry and status, shown once the shopper bought or was sent a card
- Gift card email to the recipient, or to the buyer when no recipient is named

**In the admin**

- Gift cards list with status filter and search by code or recipient email
- Card detail with full activity ledger
- Manual issue, balance adjust, cancel
- Bulk cancel and bulk extend expiry
- Gift card email under Emails, with wording, preview and test send

## For developers

**REST routes**

- `POST /ambikly-pro/v1/cart/gift-cards`
- `POST /ambikly-pro/v1/gift-cards/lookup`
- `GET /ambikly-pro/v1/gift-cards`
- `POST /ambikly-pro/v1/gift-cards`
- `GET /ambikly-pro/v1/gift-cards/{id}`
- `POST /ambikly-pro/v1/gift-cards/{id}/adjust`
- `POST /ambikly-pro/v1/gift-cards/{id}/cancel`
- `POST /ambikly-pro/v1/gift-cards/bulk`
- `DELETE /ambikly-pro/v1/cart/gift-cards/{code}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_paid`
- `ambikly_order_created`
- `ambikly_order_status_changed`
- `ambikly_order_refunded`
- `ambikly_order_pay_state`
- `ambikly_cart_totals`
- `ambikly_cart_apply_other_code`
- `ambikly_cart_item_tax_status`
- `ambikly_cart_line_discountable`
- `ambikly_line_details`
- `ambikly_product_detail_body`
- `ambikly_store_emails`
- `ambikly_storefront_gift_cards`
- `ambikly_account_tabs`
- `rest_pre_dispatch`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Can a shopper buy a card for someone else?

Yes, when sending to someone else is on. The product page asks for the recipient's name and email, the sender's name and a short note. The card is emailed to the recipient once the order is paid. Leave the email empty and the buyer receives the card.

### Where does a customer enter a gift card code?

In the same "Discount code or gift card" field used for coupons, on the cart and the checkout. A code that is not a coupon is checked as a gift card.

### What if two people use the same code at once?

Redemption only writes if the balance is still exactly what was read, retrying against the fresh value, so a card can never be debited past its balance.

### Do cash-on-delivery gift card purchases issue a code?

Yes. For payment methods that can't refund, the card is issued when you move the order to processing or completed.

### What if I refund an order that bought a gift card?

On a full refund, any still-active card that order issued is canceled, so no live balance stays in circulation after the money goes back.

## Works well with

[Store Credit Wallet](/addons/store-credit) · [Loyalty Points](/addons/loyalty-points) · [Multi-Currency](/addons/multi-currency)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Gift Cards is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
