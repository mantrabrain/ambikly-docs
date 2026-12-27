---
title: Stripe
description: Configure Stripe in Ambikly. API keys, the Checkout Session redirect, the signed webhook that confirms the order, refunds, disputes, saved cards and common failures.
prev:
  text: Store test mode
  link: /test-mode
next:
  text: PayPal
  link: /payments-paypal
---

# Stripe

Stripe is the card gateway in the free plugin. It uses Stripe Checkout: the customer is redirected to a page hosted by Stripe, pays there, and a signed webhook back to your site confirms the order. Stripe saves the card for later, so it can renew subscriptions, and it is the only Ambikly gateway that can charge a post-purchase upsell.

## Before you start

You need a Stripe account and its API keys. The webhook is not optional: without it, a paid order never leaves `pending`.

## Getting your keys

<ol class="step-list">
  <li>Sign in to the Stripe Dashboard.</li>
  <li>Open <strong>Developers → API keys</strong>.</li>
  <li>Copy the <strong>Publishable key</strong> (<code>pk_live_…</code> or <code>pk_test_…</code>).</li>
  <li>Reveal and copy the <strong>Secret key</strong> (<code>sk_live_…</code> or <code>sk_test_…</code>). Stripe shows a live secret key once — store it somewhere safe.</li>
</ol>

Test keys point at Stripe's test mode, and live keys move real money. Stripe's own settings have no mode switch: **the key you paste decides whether real money moves**, unless [store test mode](/test-mode) is on, which uses the test keys whatever the main keys are. While the publishable key starts with `pk_test_`, Stripe's row on the Payments screen says **Test mode**.

## Entering the keys

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span>.</li>
  <li>Click <strong>Set up</strong> on the <strong>Credit / Debit Card</strong> row, under <strong>Online payments</strong>.</li>
  <li>Paste the publishable key and the secret key. Add the webhook signing secret once you have registered the webhook (see below).</li>
  <li>Change the title and description if you want. The defaults are "Credit / Debit Card" and "Pay securely via Stripe — cards, Apple Pay, Google Pay, Link." What you save is what the shopper sees at checkout and what the order records.</li>
  <li>Switch on <strong>Offer at checkout</strong> and click <strong>Save</strong>.</li>
</ol>

| Field | Required | Notes |
|---|---|---|
| Publishable key | No | Starts with `pk_live_` or `pk_test_`. Stored and used to show **Test mode**, but never sent anywhere, because Stripe Checkout starts on the server |
| Secret key | Yes | Starts with `sk_live_`, `sk_test_` or, for a restricted key, `rk_`. Used for every API call. Stripe is hidden at checkout until it is saved |
| Webhook signing secret | Yes, for the webhook | Starts with `whsec_`. Without it, no webhook is accepted and no order is marked paid by a webhook |

A key in the wrong format is refused when you save, with a message naming the prefix it should have. Saved keys come back masked, showing only their last four characters. Saving again without retyping a key keeps the stored value. See [Payments overview](/payments#how-credentials-are-masked).

::: warning There is no capture-mode field
Stripe supports authorizing a card now and capturing the funds later. Ambikly requests **automatic** capture unless a `capture_manual` flag is set in the stored settings, and that flag has no field anywhere in the admin. Nothing in the free plugin calls Stripe's capture endpoint either, so treat capture as always automatic.
:::

### Smallest amounts

Stripe will not charge less than a set amount per currency, for example 0.50 in USD or EUR, 0.30 in GBP and 50 in JPY. Ambikly checks this before it contacts Stripe and tells the buyer in plain words: "This payment of … is below the smallest amount a card can be charged (…). Please contact the store." Developers can correct a figure with the `ambikly_stripe_minimum_charge` filter.

## What the customer experiences

<ol class="step-list">
  <li>The customer picks <strong>Credit / Debit Card</strong> and places the order.</li>
  <li>Ambikly creates the order in <code>pending</code> and builds a Stripe Checkout Session from it.</li>
  <li>The browser is redirected to the Stripe-hosted checkout page, where the customer pays with a card, Apple Pay, Google Pay or Link depending on what your Stripe account has enabled.</li>
  <li>Stripe returns the customer to your thank-you page, and separately sends a signed webhook event to your site.</li>
  <li>The webhook is what marks the order paid, issues downloads and licenses, and sends the confirmation email.</li>
</ol>

The cart is not cleared when the redirect starts, only once a paid order reaches the thank-you page. A customer who leaves the Stripe page goes back to the cart, which is still there.

An order with nothing to pay today, such as a subscription's free trial, opens Stripe Checkout in setup mode instead. The card is saved for the renewals and nothing is charged.

### How the Checkout Session is built

| Part of the session | Value |
|---|---|
| Mode | `payment` |
| Line items | One per order item, at its unit price and quantity |
| Shipping | Added as its own line item, titled with the shipping method, when the shipping total is above zero |
| Tax | Added as its own line item titled "Tax", when the tax total is above zero |
| Discounts | A one-time Stripe coupon for the gap between those lines and the order total |
| Customer email | The billing email, pre-filled on the Stripe page |
| Metadata | `ambikly_order_id` and `ambikly_order_number`, on both the session and the payment intent |
| Success URL | Your thank-you page with `order_id`, the order's signed key and Stripe's session ID |
| Cancel URL | Your cart page |

The discount is computed as the difference between the reconstructed line total and the order total rather than from the coupon discount alone. That way gift cards, store credit and any other adjustment that lowers the order total are reflected in what Stripe charges. If Stripe rejects the coupon creation, the checkout fails with `Unable to apply this order's discount at checkout. Please try again or contact support.` rather than charging the undiscounted amount.

The Checkout Session ID is stored in a WordPress option named `ambikly_stripe_session_{order_id}`.

### Saved cards

Every Checkout Session requests `setup_future_usage: off_session` on its payment intent. This asks Stripe to save the payment method against a customer so it can be charged again without the customer present. Ambikly stores the resulting Stripe customer ID and payment method ID when the webhook arrives, which is what makes two things possible:

- **Subscription renewals**, charged off-session by the Pro Subscriptions add-on. The free plugin never schedules a renewal by itself.
- **Post-purchase upsells**, which re-charge the card on file instead of running a second checkout.

This is requested on every order, not only subscription orders, so an upsell offered after a one-off purchase still has a card to charge.

### Pinned API version

Every request sends `Stripe-Version: 2024-06-20`. Pinning means a Stripe API upgrade cannot change response shapes under you. Requests time out after 20 seconds.

## Express buttons: Apple Pay, Google Pay and Link

Since Ambikly 1.2.2, Stripe also draws express buttons, Stripe's Express Checkout Element, so a shopper can pay with one tap from the wallet they already have. Set them up under <span class="screen-path">Ambikly → Settings → Payments → Stripe</span>, in **Express buttons: Apple Pay, Google Pay and Link**.

| Setting | Options | Default |
|---|---|---|
| Places | **Product page (buy that product now)**, **Cart page**, **Mini cart**, **Top of checkout** | All but the mini cart |
| **Button words** | **Buy with**, **Check out with**, **Logo only** | Buy with |
| **Button color** | **Black**, **White**, **White with outline** | Black |
| **Button height** | 40 to 55 px | 48 px |

How they work:

- **The store prices everything.** As the shopper changes the address in their wallet, Ambikly works out the shipping rates, tax, coupons and total with your own rules, on a copy of the cart, so nothing the wallet does changes the shopper's cart until they pay.
- **The order goes through the same checks as checkout**: stock, coupon limits, the store's rules, add-ons, emails and webhooks.
- **The card is kept** (since 1.2.3), so a subscription paid with a wallet renews on it, and Ambikly Pro's one-click post-purchase offers work after it. A free trial with nothing to pay today starts at checkout instead.
- **The buttons show only where they can finish the sale**: to shoppers whose browser has a wallet, on pages served over HTTPS, with Stripe set up. They are hidden when checkout requires a field a wallet cannot fill in (a company or a custom field, for example; the settings name it), when there is less to charge than Stripe can take, and in catalog mode.

### The Apple Pay domain

Saving the Stripe settings registers your domain with Stripe for Apple Pay, Google Pay and Link. There is no file to upload. The **Apple Pay domain** line says where it stands: **Apple Pay ready**, **Waiting for Apple**, **Not registered**, **Needs HTTPS** or **Add your keys first**, with **Check again** to ask Stripe once more. Stripe registers a domain only on a public HTTPS address, so wallets will not show on a local or staging site without one.

## Test keys for store test mode

Under **Test keys for test mode**, enter a **Test publishable key** and **Test secret key** beside the live ones. They are used instead of the main keys while [store test mode](/test-mode) is on, and are not needed when the main keys already are test keys. Without test keys of either kind, Stripe is hidden at checkout in test mode. An order is always refunded with the keys of the mode it was placed in.

## Registering the webhook

The order is confirmed by the webhook, not by the customer's return trip. Register the endpoint before taking a live payment.

**Endpoint URL:**

```
https://yourstore.example/wp-json/ambikly/v1/stripe/webhook
```

<ol class="step-list">
  <li>In the Stripe Dashboard open <strong>Developers → Webhooks</strong> and click <strong>Add endpoint</strong>.</li>
  <li>Paste the URL above, substituting your own domain.</li>
  <li>Select the events listed in the table below.</li>
  <li>Save, then copy the endpoint's <strong>Signing secret</strong> (<code>whsec_…</code>).</li>
  <li>Paste it into <strong>Webhook signing secret</strong> in Stripe's panel under <span class="screen-path">Ambikly → Settings → Payments</span>, and click <strong>Save</strong>.</li>
</ol>

The panel shows the **Webhook URL** with a **Copy** button, and lists the events to send under it.

### Events to subscribe to

| Event | What Ambikly does |
|---|---|
| `checkout.session.completed` | Marks paid, but only when the session's own payment status is already `paid` |
| `payment_intent.succeeded` | Marks paid, records the paid transaction row, and stores the customer and payment method IDs |
| `payment_intent.payment_failed` | Moves the order to `failed`, releasing its stock |
| `checkout.session.async_payment_succeeded` | Marks paid for delayed methods (ACH, SEPA, Klarna) |
| `checkout.session.async_payment_failed` | Fails the order if it is not already paid |
| `checkout.session.expired` | Fails an abandoned session's order, releasing its stock |
| `charge.refunded` | Records a refund that was issued on Stripe's side |
| `refund.failed` | Adds a note that the refund failed and the customer has not received it, and emails the store's admins |
| `charge.dispute.created` | Adds a note about the dispute and its deadline, and emails the store's admins |
| `charge.dispute.closed` | Adds a note with the dispute's outcome, and emails the store's admins |

`payment_intent.succeeded` is the important one. It is the only event that carries the customer and payment-method IDs, and the only one that writes the `paid` transaction row that refunds and card-on-file recharges look up. **Subscribe to it even if you subscribe to nothing else.**

A completed session whose payment status is not yet `paid` is deliberately ignored: for ACH, SEPA and Klarna the debit is still in flight at that moment, and confirming it would mark the order fulfillable before the money moved.

Dispute and failed-refund emails go out under the subject "Payment problem on order …".

### Signature checks

Signature verification is mandatory and fails closed. With no secret stored, the endpoint answers every request with HTTP 503 and `Webhook secret not configured`, and no order is ever marked paid. Verification is Stripe's v1 scheme — an HMAC-SHA256 over the timestamp and the raw body — with a five-minute timestamp tolerance.

## What gets recorded on the order

| When | What is written |
|---|---|
| At checkout | A transaction row with the gateway `stripe` and status `pending`, plus the order's own payment method and title |
| At checkout | The Checkout Session ID, in the option `ambikly_stripe_session_{order_id}` |
| On `payment_intent.succeeded` | A transaction row with status `paid`, the payment intent ID, and the full Stripe response — including the customer and payment-method IDs |
| On any successful settlement | An order note reading `Payment received (pi_…)` |
| On `payment_intent.succeeded` | The Stripe customer and payment-method IDs copied onto any subscription tied to the order |
| On failure or expiry | A status change to `failed` with the reason as the note, restoring stock |

If the order's notes show no `Payment received` line, Stripe never confirmed the payment to your site — go straight to the webhook rows in the troubleshooting table.

## Currency

The Checkout Session is created in the order's own currency, which is the store currency at the time the cart was created. Amounts are sent to Stripe in the smallest currency unit, rounded from the order's two-decimal values. Your Stripe account must support the currency you sell in — Stripe rejects the session outright otherwise, and the checkout fails with Stripe's own message.

## Refunds

Refund from the order screen; see [Refunds & cancellations](/refunds). Ambikly looks up the most recent `paid` Stripe transaction row for the order, takes its payment intent ID, and posts a refund to Stripe for the requested amount. Partial refunds are supported by passing a smaller amount. If no reason is given, Stripe records `requested_by_customer`.

A refund issued from the Stripe Dashboard instead arrives as `charge.refunded` and is recorded locally without a second refund being sent — the refund is not duplicated.

If the refund fails, the message is Stripe's own. The one message that is Ambikly's is `No paid Stripe charge found for this order.`, which means no `paid` transaction row exists — see the troubleshooting table.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Stripe does not appear at checkout | No secret key saved, or **Offer at checkout** is off | Save a secret key and switch the gateway on |
| `Stripe is not configured.` on submit | The secret key is empty when `process()` runs | Re-enter the secret key and save |
| Orders stay `pending` after a successful payment | The webhook is not registered, or points at the wrong URL | Register `/wp-json/ambikly/v1/stripe/webhook` and check Stripe's delivery log |
| Stripe's webhook log shows 503 | No webhook signing secret saved | Paste it into **Webhook signing secret** and save |
| Stripe's webhook log shows 400 `Invalid signature` | Wrong secret, or the endpoint's secret was rotated | Copy the signing secret again from the endpoint in Stripe |
| Webhooks arrive but nothing changes | The event's metadata has no `ambikly_order_id` | Only sessions Ambikly created carry it; a manual Stripe payment will not match an order |
| Refund fails with `No paid Stripe charge found for this order.` | `payment_intent.succeeded` is not subscribed, so no `paid` row was ever written | Add that event in Stripe; it cannot be backfilled for past orders |
| `Unable to apply this order's discount at checkout.` | Stripe rejected the one-time coupon, usually a key or currency problem | Check the Stripe logs for the `/v1/coupons` call |
| Customer abandons the Stripe page and the order sits `pending` | Stripe has not expired the session yet | Subscribe to `checkout.session.expired`. The hourly check also asks Stripe about orders unpaid after 24 hours, and fails them if the session expired |
| Stock looks wrong after failed payments | Stock is decremented at order creation and restored when the order fails | Confirm the failure events above are subscribed |
| Subscription renewals fail with `No saved payment method to charge.` | The customer and payment-method IDs were never captured | `payment_intent.succeeded` must be subscribed at the time of the original order |

::: tip Test with Stripe test keys first
Paste test keys, register a second webhook endpoint against the same URL from Stripe's test mode, and place a real order with a test card. Watch the Stripe webhook delivery log and the order's notes together — the note `Payment received (pi_…)` is written the moment the webhook lands.
:::

### Going-live checklist

<ol class="step-list">
  <li>Swap the test keys for live keys under <span class="screen-path">Ambikly → Settings → Payments</span> and save. The row stops saying <strong>Test mode</strong>.</li>
  <li>Register a webhook endpoint in Stripe's <strong>live</strong> mode, because a test-mode endpoint does not carry over, and subscribe to the events above.</li>
  <li>Paste that live endpoint's signing secret into <strong>Webhook signing secret</strong>, replacing the test one, and save.</li>
  <li>Place one small real order and confirm the order reaches <code>processing</code> / <code>paid</code> on its own.</li>
  <li>Refund that order from the admin and confirm it succeeds — this is the fastest way to prove the <code>paid</code> transaction row was written.</li>
</ol>

The general go-live steps are in the [Go-live checklist](/go-live).

## What Stripe does not do here

- **No embedded card form.** Ambikly uses Stripe's hosted Checkout page, so the card is never entered on your domain. The publishable key is stored but never sent to Stripe, because nothing in the browser talks to Stripe.
- **No manual capture.** See the warning above.
- **No Stripe Tax.** Tax is calculated by Ambikly from your own rate table and sent to Stripe as a line item. See [Tax](/tax).
- **No saved-card management for customers.** Cards are saved against the Stripe customer for renewals and upsells, but there is no storefront screen where a customer can view or remove them.
- **No renewals in the free plugin.** The off-session charging code is in the free plugin, but nothing schedules a renewal unless the Pro Subscriptions add-on is active. See [Subscriptions](/addons/subscriptions).

## Next

[PayPal](/payments-paypal): the Mode setting, the webhook, and subscriptions through saved PayPal accounts.
