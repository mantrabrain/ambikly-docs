---
title: PayPal
description: Configure PayPal in Ambikly. Credentials, the Mode setting, the Orders v2 flow, the return URL, the webhook, refunds, and subscriptions paid with a saved PayPal account.
prev:
  text: Stripe
  link: /payments-stripe
next:
  text: Hosted gateways
  link: /payments-hosted
---

# PayPal

PayPal uses the Orders v2 API. The customer is sent to PayPal to approve the payment, and Ambikly captures it on the server when they come back. Refunds, disputes and other events that arrive without a browser are handled through a webhook. PayPal can also renew subscriptions, once PayPal allows your account to save buyers' PayPal accounts.

::: warning PayPal starts in Sandbox mode
PayPal's **Mode** setting defaults to **Sandbox (test payments)**. In Sandbox mode every transaction goes to PayPal's sandbox, and **no real money is taken**, although orders still complete as if paid. Set Mode to **Live (real payments)**, with live credentials, before you take real orders.
:::

## Credentials

<ol class="step-list">
  <li>Sign in to the PayPal Developer Dashboard and open <strong>Apps &amp; Credentials</strong>.</li>
  <li>Choose the <strong>Live</strong> tab for production, or <strong>Sandbox</strong> for testing.</li>
  <li>Create or open a REST API app and copy its <strong>Client ID</strong> and <strong>Secret</strong>.</li>
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span> and click <strong>Set up</strong> on the <strong>PayPal</strong> row.</li>
  <li>Paste the Client ID and the secret, and set <strong>Mode</strong> to match the tab you copied them from.</li>
  <li>Switch on <strong>Offer at checkout</strong> and click <strong>Save</strong>.</li>
</ol>

| Field | Required | Notes |
|---|---|---|
| Client ID | Yes | PayPal is hidden at checkout unless both this and the secret are saved |
| Client secret | Yes | Masked when shown again, with only the last four characters visible |
| Webhook ID | Yes, for the webhook | From the webhook you add in PayPal. See [The webhook](#the-webhook) |
| Mode | No | **Sandbox (test payments)**, the default, or **Live (real payments)**. Chooses PayPal's sandbox or live servers |

While Mode is Sandbox, PayPal's row on the Payments screen says **Test mode**.

Ambikly exchanges the Client ID and secret for an access token and caches it until shortly before it expires. Saving the PayPal panel clears the cached token, so new credentials or a new mode take effect at once.

::: danger Switching mode without switching credentials fails every payment
Sandbox credentials are rejected by the live servers, and live credentials by the sandbox. Change both together, or PayPal returns `no access token` and the gateway cannot take payments.
:::

## The Orders v2 flow

<ol class="step-list">
  <li>The customer chooses PayPal and places the order. Ambikly creates the order in <code>pending</code>.</li>
  <li>Ambikly creates a PayPal order with <code>intent: CAPTURE</code> and an amount breakdown, and stores PayPal's order ID in the option <code>ambikly_paypal_order_{order_id}</code>.</li>
  <li>The browser is redirected to PayPal's approval link. The button reads "Pay Now" rather than "Continue", because <code>user_action</code> is set to <code>PAY_NOW</code>.</li>
  <li>After approval PayPal returns the buyer to Ambikly's own capture endpoint, not to the thank-you page.</li>
  <li>That endpoint captures the payment, records it, marks the order paid, and then redirects to the thank-you page.</li>
</ol>

### The amount breakdown

PayPal rejects an order outright unless `item_total + shipping + tax_total − discount` equals the amount exactly. Ambikly sends:

| Breakdown field | Source |
|---|---|
| `item_total` | Order subtotal |
| `shipping` | Order shipping total |
| `tax_total` | Order tax total |
| `discount` | The gap between those three and the order total |

Computing the discount from the gap rather than from the coupon discount alone means gift cards, store credit and any other adjustment that lowers the order total are included, so the breakdown always balances.

Each line item is sent with its name (cut to 127 characters), quantity and unit price, and is categorized as `DIGITAL_GOODS` or `PHYSICAL_GOODS`. A cart with no shippable item sets `shipping_preference` to `NO_SHIPPING`, so PayPal does not ask for an address; otherwise PayPal supplies the address on file.

## The return URL

PayPal sends the buyer back to a REST endpoint, which performs the capture and then redirects onward:

```
https://yourstore.example/wp-json/ambikly/v1/paypal/return
```

You do not register this anywhere — Ambikly sets it on each PayPal order as the `return_url`, with the order ID appended. The endpoint:

- Requires both an `order_id` and PayPal's `token`, and refuses the request with HTTP 403 unless the token matches the one stored for that exact order. Without this, a token from a cheap order could be replayed against an expensive one.
- Is idempotent: revisiting it for an order already paid redirects to the thank-you page without a second capture.
- Captures the PayPal order, then compares the captured amount against the order total. A mismatch is refused with HTTP 409, logged to the PHP error log, and the order is left unpaid for manual review rather than trusted.
- Writes a `paid` transaction row — this is what refunds later look up — and marks the order paid.
- Redirects to the thank-you page with the order ID and the order's signed key, so a guest sees their order summary too.

### The cancel URL

If the buyer cancels on PayPal's page, they are returned to your cart page. Their cart is still there. PayPal sends no event for a cancellation, so the order stays `pending` for now. An hourly check fails PayPal orders that are still unpaid after 24 hours and puts their stock back.

## Express buttons: PayPal, Pay Later and Venmo

Since Ambikly 1.2.3, PayPal can draw express buttons beside Apple Pay, Google Pay and Link, in the same places: "Shoppers pay in PayPal's own window without filling in the checkout form; the delivery address and the shipping choice come from PayPal and are priced by your shipping and tax rules." Set them up in the PayPal panel under **Express buttons: PayPal, Pay Later and Venmo**.

| Setting | Options | Default |
|---|---|---|
| Places | **Product page (buy that product now)**, **Cart page**, **Mini cart**, **Top of checkout** | All but the mini cart |
| Funding | **Pay Later (pay in installments, where PayPal offers it)**, **Venmo (US shoppers, where PayPal offers it)** | Both on |
| **Button words** | **PayPal** logo only, **PayPal Checkout**, **PayPal Buy Now**, **Pay with PayPal** | Logo only |
| **Button color** | **Gold**, **Blue**, **Silver**, **White**, **Black** | Gold |
| **Button shape** | **Rounded corners**, **Pill**, **Square corners** | Rounded corners |
| **Button height** | 40 to 55 px | 48 px |

Use the same height as the Apple Pay and Google Pay buttons when both are on, so they line up as one group. Each button shows only where PayPal offers it to the buyer.

How they work:

- A press creates the PayPal order on the server from a copy of the cart, so nothing the buyer does in PayPal's window changes their cart until they pay. As they pick an address and a delivery option there, the store prices the cart with its own shipping and tax rules and updates the PayPal order.
- Once they approve, the order is placed through the same checks as checkout (stock, coupon limits, the store's rules, add-ons, emails and webhooks) and captured.
- The buttons are hidden when PayPal does not take the store's currency, when checkout requires something PayPal does not hand over (a company, a phone number or a custom field; the settings name it), when guests cannot check out, in catalog mode, and when there is nothing to pay. A subscription shows the PayPal button alone, and only once PayPal has approved the account for saving PayPal accounts, since renewals are charged to the saved one.

## Sandbox app for store test mode

Under **Sandbox app for test mode**, enter a **Sandbox client ID** and **Sandbox client secret**. They are used instead of the main app while [store test mode](/test-mode) is on, and are not needed when **Mode** is already Sandbox. An order is always refunded through the mode it was placed in.

## The webhook

The webhook handles events that arrive without a browser: refunds issued from PayPal's own dashboard, declines, reversals, disputes, captures that complete later, and saved PayPal accounts for subscriptions.

**Endpoint URL:**

```
https://yourstore.example/wp-json/ambikly/v1/paypal/webhook
```

<ol class="step-list">
  <li>In the PayPal Developer Dashboard open your app and add a webhook pointing at that URL.</li>
  <li>Subscribe to the events in the table below.</li>
  <li>Copy the resulting <strong>Webhook ID</strong>.</li>
  <li>Paste it into <strong>Webhook ID</strong> in PayPal's panel under <span class="screen-path">Ambikly → Settings → Payments</span>, and click <strong>Save</strong>.</li>
</ol>

The panel shows the **Webhook URL** with a **Copy** button, and lists the events to add.

Verification is mandatory and fails closed. With no webhook ID stored, the endpoint answers HTTP 503 with `Webhook ID not configured` and nothing is processed. When it is stored, each event is verified by calling PayPal's own `verify-webhook-signature` API before anything is acted on; an unverified event is rejected with HTTP 400.

### Events handled

| Event | What Ambikly does |
|---|---|
| `PAYMENT.CAPTURE.COMPLETED` | Marks the order paid and records a `paid` transaction row if one does not already exist |
| `PAYMENT.CAPTURE.DENIED` | Moves the order to `failed`, releasing its stock |
| `PAYMENT.CAPTURE.DECLINED` | Same as denied |
| `PAYMENT.CAPTURE.REFUNDED` | Records a refund that already happened on PayPal's side |
| `PAYMENT.CAPTURE.REVERSED` | Adds a note that PayPal took the money back, and emails the store's admins |
| `CUSTOMER.DISPUTE.CREATED` | Adds a note about the dispute, and emails the store's admins |
| `CUSTOMER.DISPUTE.RESOLVED` | Adds a note with the dispute's outcome, and emails the store's admins |
| `VAULT.PAYMENT-TOKEN.CREATED` | Saves the buyer's PayPal account for a subscription's renewals |
| `VAULT.PAYMENT-TOKEN.DELETED` | Forgets a saved PayPal account that was removed |

Ambikly matches an event to an order through the `custom_id` it set on the purchase unit (`ambikly_order_{id}`), falling back to the stored PayPal order ID mapping. An event that matches no order is acknowledged and ignored.

## Subscriptions

PayPal can renew subscriptions by saving the buyer's PayPal account at the first payment and charging each renewal to it. PayPal has to allow this for your account first, so Ambikly asks PayPal once the Client ID and secret are saved. The answer is shown in a **Subscriptions** box in PayPal's panel:

| Status | Meaning |
|---|---|
| Ready | Subscriptions can be paid with PayPal. A cart with a subscription offers PayPal |
| Not available yet | This PayPal account may not save a buyer's PayPal account yet, so PayPal is not offered for subscriptions. Everything else works as before |
| Not checked | PayPal has not been asked yet, or could not be reached |

When the status is **Not available yet**, the box lists the steps to follow:

<ol class="step-list">
  <li>Sign in to paypal.com with the business account. Open Account Settings, then Payment Preferences, and choose Get Started under "Save PayPal and Venmo payment methods". PayPal reviews the request.</li>
  <li>In the PayPal Developer Dashboard, open Apps &amp; Credentials, choose the app whose Client ID is entered in Ambikly, and turn on "Save payment methods". For a sandbox app, tick "Vault" under Accept payments → Advanced options.</li>
  <li>Add the events <code>VAULT.PAYMENT-TOKEN.CREATED</code> and <code>VAULT.PAYMENT-TOKEN.DELETED</code> to the webhook.</li>
  <li>Click <strong>Check again</strong> in the Subscriptions box.</li>
</ol>

Ambikly also asks again by itself: every hour while the answer is unknown, and once a day while PayPal says no. A subscription with nothing to pay today, such as a free trial, saves the buyer's PayPal account without charging anything. Renewals are scheduled by the Pro [Subscriptions](/addons/subscriptions) add-on.

## What gets recorded on the order

| When | What is written |
|---|---|
| At checkout | A transaction row with the gateway `paypal` and status `pending`, plus the order's payment method and title |
| At checkout | PayPal's order ID, in the option `ambikly_paypal_order_{order_id}` |
| On capture at the return endpoint | A transaction row with status `paid`, the capture ID and the full PayPal response |
| On `PAYMENT.CAPTURE.COMPLETED` | The same `paid` row, if the return endpoint did not already write one |
| On any successful settlement | An order note reading `Payment received ({capture id})` |
| On a decline | A status change to `failed`, restoring stock |

The two write paths both check for an existing `paid` row with the same capture ID first, so a capture confirmed by both the return trip and the webhook produces one row, not two.

## Testing in sandbox

Sandbox is the default Mode, so testing needs only sandbox credentials.

<ol class="step-list">
  <li>In the PayPal Developer Dashboard, create a sandbox business account and a sandbox personal account under <strong>Testing Tools → Sandbox Accounts</strong>.</li>
  <li>Take the sandbox app's Client ID and secret and save them in PayPal's panel, with Mode set to <strong>Sandbox (test payments)</strong>.</li>
  <li>Place an order on your storefront and approve it on PayPal's sandbox page using the personal account.</li>
  <li>Confirm the order reaches <code>processing</code> / <code>paid</code> and carries a <code>Payment received</code> note.</li>
  <li>Refund it from the admin to confirm the capture ID was recorded.</li>
</ol>

When the round trip works, go live:

<ol class="step-list">
  <li>Replace the sandbox Client ID and secret with the live ones, set Mode to <strong>Live (real payments)</strong>, and save.</li>
  <li>Add a webhook to the live app, and paste its Webhook ID. A sandbox webhook does not carry over to live.</li>
  <li>Place one small real order and refund it, to confirm the round trip.</li>
</ol>

## Refunds

Refund from the order screen; see [Refunds & cancellations](/refunds). Ambikly finds the most recent `paid` PayPal transaction row for the order, takes its capture ID, and posts a refund against it for the requested amount. Partial refunds work by passing a smaller amount. Your reason text is sent to PayPal as the note to payer.

A refund issued from PayPal's dashboard arrives as `PAYMENT.CAPTURE.REFUNDED` and is recorded locally without a second refund being sent.

`No PayPal capture found for this order.` means there is no `paid` transaction row — the order was never captured through the return endpoint or the webhook.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Payments succeed but no money arrives | Mode is still Sandbox | Set Mode to **Live (real payments)** with live credentials, and save |
| PayPal missing at checkout | Client ID or secret is empty, or **Offer at checkout** is off | Save both credentials and switch the gateway on |
| `PayPal is not configured.` | No access token could be obtained | Check the credentials match the Mode, and save again |
| `no access token` after switching mode | Sandbox credentials against the live servers, or the other way round | Enter credentials that match the Mode, and save |
| PayPal rejects the order creation | The amount breakdown did not balance | Check the order's subtotal, shipping, tax and total in the admin |
| `This PayPal order does not match the requested order.` | The return URL was tampered with or reused across orders | Expected behavior; have the customer check out again |
| HTTP 409 on return, order left unpaid | The captured amount differs from the order total | Check the PHP error log for the capture ID, then reconcile in PayPal manually |
| Webhook log shows 503 | No Webhook ID saved | Paste it into **Webhook ID** and save |
| Webhook log shows 400 `Invalid signature` | The stored webhook ID belongs to a different webhook, or to the wrong environment | Copy the ID from the webhook you actually registered |
| Buyer cancelled, order still `pending` | PayPal sends no cancellation event | The hourly check fails it after 24 hours. Cancel it from the Orders screen to release the stock sooner |
| PayPal is not offered for a subscription | The Subscriptions box says **Not available yet** or **Not checked** | Follow the steps in the box, then click **Check again** |
| Refund fails with `No PayPal capture found for this order.` | No `paid` transaction row exists for the order | Confirm the return endpoint or `PAYMENT.CAPTURE.COMPLETED` ran for it |

## Settings reference

| Setting | Field | Default | Purpose |
|---|---|---|---|
| `client_id` | Client ID | Empty | OAuth client ID |
| `client_secret` | Client secret | Empty | OAuth secret. Masked when shown again |
| `webhook_id` | Webhook ID | Empty | Required before any webhook event is processed |
| `mode` | Mode | `sandbox` | `live` or `sandbox`. Chooses PayPal's servers |

All four live under the `paypal` key of the `ambikly_settings_payments` option.

::: tip Check Mode before you go live
"PayPal worked in testing but no money arrived" almost always means Mode is still Sandbox. Make checking it part of your [Go-live checklist](/go-live).
:::

## Differences from Stripe

| | PayPal | Stripe |
|---|---|---|
| Confirmed by | The buyer's return trip, captured server-side | A signed webhook |
| Works if the buyer closes the tab mid-payment | No. The payment is captured when the buyer comes back | Yes, through the webhook |
| Abandonment is detectable | No event is sent. The hourly check fails the order after 24 hours | `checkout.session.expired` |
| Usable for subscriptions | Yes, once PayPal allows saving buyers' PayPal accounts | Yes |
| Post-purchase upsells | No | Yes |
| Live/test switch in the admin | The **Mode** field | Set by which keys you paste |
| Signature verification | Remote call to PayPal per event | Local HMAC over the raw body |

## Next

[Hosted gateways](/payments-hosted): Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz.
