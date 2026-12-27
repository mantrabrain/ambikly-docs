---
title: "Subscriptions"
description: "Recurring billing for memberships, software and subscription boxes, with trials, sign-up fees, plan changes, renewal coupons and a self-service account page. Any product with…"
prev:
  text: "Store Credit Wallet"
  link: /addons/store-credit
next:
  text: "Wishlist"
  link: /addons/wishlist
---

# Subscriptions <span class="pro-pill">PRO</span>

> Recurring billing for memberships, software and subscription boxes, with trials, sign-up fees, plan changes, renewal coupons and a self-service account page.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Subscriptions</span></p>

## What it does

Any product with a billing period, or any of its pricing plans, sells as a subscription: when the order is paid a subscription is created for each line with its period, interval, number of payments, trial and next payment date. Free and paid trials and sign-up fees show what is due today on the product page, in the cart and at checkout. An hourly job claims due subscriptions atomically, creates a renewal order and charges it through the gateway's renewal method: the saved card with Stripe or the saved account with PayPal. Each renewal is taxed at that day's rates for the customer's address. Failed payments are retried on your schedule with emails at each step, then the subscription is canceled or left past due. Coupons can reach past the first payment, a plan with a fixed number of payments can be paid off in one charge, and customers change plans, pay a missed renewal, replace their card or PayPal account, and cancel from their account. Staff run the same actions, and more, from the subscription screen, and the Reports screen gets a Subscriptions section.

## Capabilities

- Recurring billing by day, week, month or year, with an interval and an optional number of payments
- Free and paid trials, sign-up fees, and a reminder email before a trial ends
- Automatic renewals with Stripe (saved card) and PayPal (saved PayPal account)
- Renewals on other payment methods wait for payment; the customer can pay from a link or move the subscription to a card
- Hourly renewal job with an atomic claim, so overlapping runs cannot charge twice
- Failed-payment retries with retry, last attempt, on hold and canceled emails
- Renewal coupons: the first payment only, the first payment and a set number of renewals, or every payment, copied onto the subscription at sign-up
- Pay off an installment plan in one charge: the remaining payments at the recurring amount, less any renewal coupon still running, taxed at today's rates
- Plan and variation switching: a higher price takes effect now for what is left of the period, a lower one at the next renewal
- Skip a payment or move its date; customers may pause, skip or move deliveries on subscriptions that ship
- Soft cancel (runs out the paid period), immediate cancel, pause and resume
- Billing day anchored to the start date, so a subscription that began on the 31st returns to it after short months
- Renewal tax at that day's rates, including the EU reverse charge for a valid VAT ID
- Staff change the recurring amount (finance permission), with an optional price-change email
- Pay link for a past-due renewal, copied or emailed by staff
- Software Licensing Pro keys follow the subscription: renewals extend them, failures suspend them
- With Multi-Currency, renewals are charged in the subscription's currency at the amount it was sold at
- Subscriptions section on the Reports screen: active, MRR, trials, churn, renewals
- A full refund of the first order cancels its subscriptions; deleting a customer cancels theirs

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Subscriptions</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: due-today and recurring terms on the product page, cart and checkout.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Subscriptions</span>.

| Setting | What it controls |
| --- | --- |
| **Payment attempts before giving up** | How many times a renewal is tried in all when the card or PayPal account is declined. Default 3. |
| **Wait between attempts** | Default 24 hours. |
| **Cancel the subscription when every attempt fails** | When off, the subscription stays past due and is not charged again until you charge it yourself. On by default. |
| **Email the customer when a renewal is paid** | On by default. |
| **Email the customer when a renewal fails** | On by default. |
| **Remind the customer before a free trial ends** | Set to 0 to send no reminder. Default 3 days before. |
| **Let customers pause, skip or move a delivery** | For subscriptions that ship. Customers do this from their account. On by default. |

## Where it appears

**On the storefront**

- Due-today and recurring terms on the product page, cart and checkout
- Subscriptions tab in the customer account, shown once the customer has a subscription: status, next payment, amount and coupons
- Customer actions: cancel, change plan, pay off the remaining balance, pay a past-due renewal, update the card or PayPal account, and pause, skip or move a delivery where allowed
- Emails for renewal paid, payment failed, last attempt, on hold, canceled, trial ending and price changed

**In the admin**

- Subscriptions list with status filters and search
- Subscription screen with renewal history and actions: charge now, change amount, change plan, change date, skip, pause, resume, cancel, pay link, charge the remaining balance
- Subscriptions section on the Reports screen

## Third-party services

This add-on talks to:

- Stripe off-session card charges
- PayPal saved accounts (vaulted payments)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/reports/subscriptions`
- `GET /ambikly-pro/v1/subscriptions`
- `GET /ambikly-pro/v1/subscriptions/{id}`
- `POST /ambikly-pro/v1/subscriptions/{id}/payment-method`
- `POST /ambikly-pro/v1/subscriptions/{id}/pay`
- `POST /ambikly-pro/v1/subscriptions/{id}/paypal`
- `POST /ambikly-pro/v1/subscriptions/{id}/amount`
- `POST /ambikly-pro/v1/subscriptions/{id}/pay-link`
- `POST /ambikly-pro/v1/subscriptions/{id}/plans`
- `POST /ambikly-pro/v1/subscriptions/{id}/switch`
- `GET /ambikly-pro/v1/subscriptions/{id}/pay-remaining`
- `POST /ambikly-pro/v1/subscriptions/{id}/pay-remaining`
- `POST /ambikly-pro/v1/subscriptions/{id}/start`
- `POST /ambikly-pro/v1/subscriptions/{id}/skip`
- `POST /ambikly-pro/v1/subscriptions/{id}/next-date`
- `POST /ambikly-pro/v1/subscriptions/{id}/cancel`
- `POST /ambikly-pro/v1/subscriptions/{id}/pause`
- `POST /ambikly-pro/v1/subscriptions/{id}/resume`
- `POST /ambikly-pro/v1/subscriptions/{id}/charge`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_pro_subscriptions_tick`
- `ambikly_order_paid`
- `ambikly_order_refunded`
- `ambikly_order_status_changed`
- `ambikly_customer_deleted`
- `ambikly_cart_totals`
- `ambikly_cart_discount`
- `ambikly_cart_line_today`
- `ambikly_checkout_order_item`
- `ambikly_checkout_needs_payment_method`
- `ambikly_order_pay_state`
- `ambikly_product_detail_body`
- `ambikly_stripe_checkout_body`
- `ambikly_stripe_order_settled`
- `ambikly_stripe_webhook_event`
- `ambikly_paypal_account_saved`
- `ambikly_paypal_account_removed`
- `ambikly_issue_licenses_for_order`
- `ambikly_account_tabs`
- `ambikly_account_tab_subscriptions`
- `template_redirect`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Who owns the renewal schedule?

Ambikly does. The schedule is driven by the plugin's own hourly job, and the gateway is only asked to charge, which keeps the add-on independent of any one payment provider.

### Which payment methods renew automatically?

Stripe, with the card saved at the first payment, and PayPal, with the PayPal account saved at the first payment. Renewals on bank transfer, cash on delivery or a manual order wait for payment: the customer gets a link to pay, and can move the subscription onto a card from their account.

### Can a coupon discount renewals as well as the first payment?

Yes. Each coupon is set to discount the first payment only, the first payment and a number of renewals, or every payment. The coupon is copied onto the subscription at sign-up, so editing or deleting it later does not change what the customer signed up for, and a declined renewal retried later is still discounted.

### Can a customer pay off an installment plan early?

Yes, on a plan with a fixed number of payments. The amount is what the remaining payments would have come to at the recurring amount, less any renewal coupon still running, taxed at today's rates, charged to the saved card or PayPal account. The customer pays it from their account; staff with the finance permission can charge it from the subscription screen. It is not offered on plans whose renewals carry a shipping charge.

### What happens when a customer changes plan?

A higher price takes effect now and the customer pays only for what is left of the current period. A lower or equal price takes effect at the next renewal and nothing is charged now. During a free trial the plan changes at once with no charge.

### What does Cancel do for the customer?

By default it is a soft cancel: access continues until the end of the period already paid for. Staff can also cancel immediately.

## Works well with

[Software Licensing Pro](/addons/license-pro) · [Multi-Currency](/addons/multi-currency) · [Integrations](/addons/integrations) · [Store Credit Wallet](/addons/store-credit) · [CRM Sync](/addons/crm-sync)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Subscriptions is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
