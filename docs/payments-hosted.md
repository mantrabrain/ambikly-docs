---
title: Hosted gateways
description: Set up Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz in Ambikly. The keys each one needs, the webhook URL to paste, the currencies it takes, refunds, and which ones renew subscriptions.
prev:
  text: PayPal
  link: /payments-paypal
next:
  text: Offline payment methods
  link: /payments-offline
---

# Hosted gateways

Ambikly 1.2.0 adds six online gateways to the free plugin: **Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz**. Each one sends the buyer to the provider's own payment page. The card or wallet is never entered on your site, and the provider shows whatever local methods your account has switched on, such as iDEAL, UPI, M-Pesa, Pix or bKash.

All six work the same way. This page covers the shared flow first, then the setup for each provider.

## How a hosted payment works

<ol class="step-list">
  <li>The buyer chooses the gateway and places the order. Ambikly checks that the provider takes the order's currency and amount, asks the provider for a payment page, and sends the buyer there. The order waits in <code>pending</code>, and the buyer's cart is kept.</li>
  <li>The buyer pays on the provider's page.</li>
  <li>The provider sends the buyer back to your store. Ambikly does not trust anything in that return address. It asks the provider how the payment stands, and only the provider's answer can change the order.</li>
  <li>The provider also reports the payment to your store's webhook. Each webhook is checked the way that provider documents, then goes through the same lookup. A buyer who closes the tab before coming back still ends up with a paid order.</li>
  <li>Once the provider confirms the payment, the order is marked paid, one time only. The amount and currency the provider reports must match what the order owes. If they do not, the order goes on hold with a note telling you to check the payment in the provider's dashboard before you fulfill anything.</li>
</ol>

Some payments take a while to settle, such as bank payments and payments under review. Until the provider confirms one, the order notes say that the provider is still processing it, with the line "Do not fulfill the order until it is confirmed."

### When the buyer does not pay

A buyer who cancels on the provider's page, or whose payment fails or expires, comes back to the cart. The cart is still there, and a notice at the top explains what happened:

| What happened | Notice in the cart |
|---|---|
| Cancelled | Payment was cancelled. Your cart is still here, so you can try again or choose another payment method. |
| Failed | Your payment did not go through. Please try again or choose another payment method. |

The order is marked `failed` and its stock is put back, with a note such as "The customer cancelled the Mollie payment." or "Razorpay declined the payment."

::: tip Mollie's and Paystack's own cancel links
Mollie's and Paystack's payment pages have their own cancel link, and it takes the buyer straight to your cart page. The cart is still there, but no notice appears, because the buyer never passed through Ambikly's return address. The order is closed when the provider reports the cancellation, or by the unpaid-order check below.
:::

**Orders that are never paid** are checked every hour. A hosted-gateway order still unpaid after 24 hours is failed and its stock released, but only after Ambikly has asked the provider. While the provider says the buyer can still pay, or has paid, the order is kept. If the provider cannot be reached, Ambikly tries again on later runs for up to three days. Developers can change the 24 hours with the `ambikly_pending_gateway_order_ttl` filter.

### Refunds and disputes

- **Refunds from the order screen** go back through the provider, in full or in part. See [Refunds & cancellations](/refunds).
- **Refunds made in the provider's dashboard** are reported to your store's webhook and recorded on the order. Each one is recorded once, under the provider's refund ID. This works for Mollie, Razorpay, Paystack, Mercado Pago and Flutterwave. SSLCommerz does not report refunds to the store, so make SSLCommerz refunds from the order screen.
- **Chargebacks and disputes** reported by Mollie, Razorpay, Paystack and Mercado Pago are added to the order notes and emailed to the store's admins under the subject "Payment problem on order …".

### Subscriptions

Mollie, Paystack and Flutterwave can renew subscriptions. The first payment saves what the provider needs to charge the buyer again, and each renewal is charged automatically. Razorpay, Mercado Pago and SSLCommerz cannot renew, so a cart with a subscription in it does not offer them. Renewals are scheduled by the [Subscriptions](/addons/subscriptions) add-on in Ambikly Pro.

None of the six can take an order with nothing to pay today, such as a free trial. The buyer sees "Mollie needs an amount to pay" (with that gateway's name), and has to choose Stripe or PayPal for that order instead.

## Setting one up

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span>. The six gateways are listed under <strong>Online payments</strong>.</li>
  <li>Click <strong>Set up</strong> on the gateway's row. The row shows <strong>Manage</strong> once its keys are saved.</li>
  <li>Enter the keys. <strong>Where to find the keys in …</strong> links to the right page of the provider's dashboard, and each field explains where its value comes from.</li>
  <li>Where the panel shows a <strong>Webhook URL</strong>, copy it into the provider's dashboard and send the events listed under it.</li>
  <li>Switch on <strong>Offer at checkout</strong>.</li>
  <li>Click <strong>Save</strong>.</li>
</ol>

When you save, each key is checked against the provider's format, so a key pasted into the wrong field is caught at once. Saved secrets come back masked. Saving again without retyping a secret keeps the stored value.

**Test or live is set by the keys.** For most providers, a test key means test payments. SSLCommerz has an **Environment** field instead. When the keys are saved, the panel shows <strong>Test mode: no real money moves</strong> or <strong>Live mode: real payments</strong>, and the gateway's row says <strong>Test mode</strong> while test keys are in use. Ambikly has no store-wide test mode.

**A gateway is offered at checkout only when** it is switched on, every required field is filled in, and it takes the currency the shopper is paying in. The panel tells you when one of these is missing. For example: "Your store sells in USD, which Mercado Pago does not accept, so it is not offered at checkout."

### The webhook URL

Every hosted gateway gets the same three addresses on your site, with its own ID in the path:

| Address | What it is for |
|---|---|
| `/wp-json/ambikly/v1/gateways/{id}/return` | Where the provider sends the buyer back. Ambikly includes it in each payment, so you never paste it anywhere |
| `/wp-json/ambikly/v1/gateways/{id}/webhook` | Where the provider reports payments, refunds and disputes |
| `/wp-json/ambikly/v1/gateways/{id}/start` | A page on your own store that hands the buyer to the provider. None of these six uses it; some Pro gateways do |

The IDs are `mollie`, `razorpay`, `paystack`, `mercado_pago`, `flutterwave` and `sslcommerz`. Copy the exact webhook address from the gateway's panel. It already contains your own domain:

```
https://yourstore.example/wp-json/ambikly/v1/gateways/razorpay/webhook
```

## Mollie

Cards, iDEAL, Bancontact, SEPA and the other local methods your Mollie account offers.

| Field | Required | Notes |
|---|---|---|
| API key | Yes | Mollie dashboard → Developers → API keys. A `test_` key takes test payments, a `live_` key real ones |

- **Webhook:** nothing to paste. Ambikly gives Mollie the webhook address with every payment. If Mollie cannot reach your site from the internet, as with a local or `.test` address, payments are still confirmed when the buyer comes back.
- **Currencies:** AED, AUD, BGN, BRL, CAD, CHF, CZK, DKK, EUR, GBP, HKD, HUF, ILS, ISK, JPY, MXN, MYR, NOK, NZD, PHP, PLN, RON, RUB, SEK, SGD, THB, TWD, UAH, USD, ZAR.
- **Subscriptions:** yes.
- **Default title and description:** "Mollie" and "Pay with iDEAL, cards, Bancontact, SEPA and other local methods through Mollie."

## Razorpay

UPI, cards, netbanking and wallets.

| Field | Required | Notes |
|---|---|---|
| Key ID | Yes | Razorpay dashboard → Account & Settings → API Keys. Starts with `rzp_live_`, or `rzp_test_` for test payments |
| Key secret | Yes | From the same page |
| Webhook secret | No | The secret you type when you add the webhook in Razorpay. Without it, refunds and disputes made in Razorpay are not recorded in Ambikly |

- **Webhook:** in Razorpay, open Account & Settings → Webhooks, add the webhook URL with a secret of your choice, and type the same secret into Ambikly. Events: `payment_link.paid`, `payment_link.expired`, `payment_link.cancelled`, `refund.processed`, `refund.failed`, `payment.dispute.created`, `payment.dispute.won`, `payment.dispute.lost`, `payment.dispute.closed`. Until the secret is saved, Ambikly refuses every webhook. Payments are still confirmed when the buyer comes back.
- **Currencies:** 128 currencies, INR among them. Your Razorpay account needs International Payments switched on to take any currency other than INR. Payments in INR must be at least ₹1.00.
- **Subscriptions:** no.
- **Default title and description:** "Razorpay" and "Pay with UPI, cards, netbanking or wallets through Razorpay."

## Paystack

Cards, bank transfer, USSD and mobile money.

| Field | Required | Notes |
|---|---|---|
| Secret key | Yes | Paystack dashboard → Settings → API Keys & Webhooks. Starts with `sk_live_`, or `sk_test_` for test payments |
| Webhook signing secret | No | Starts with `whsec_`. Once it is saved, Ambikly accepts only webhooks signed with it in the last five minutes. Without it, webhooks are checked with your secret key |

- **Webhook:** in Paystack, open Settings → API Keys & Webhooks and paste the webhook URL as the Webhook URL for the mode you use. Test and live each have their own. Events: `charge.success`, `charge.failed`, `refund.processed`, `refund.failed`, `refund.needs-attention`, `charge.dispute.create`, `charge.dispute.remind`, `charge.dispute.resolve`.
- **Currencies:** NGN, USD, GHS, ZAR, KES, XOF, EGP, RWF, each only if your Paystack account is set up for it. Paystack's smallest payments are NGN 50, USD 2, GHS 0.10, ZAR 1, KES 3 and XOF 1.
- **Subscriptions:** yes.
- **Default title and description:** "Paystack" and "Pay with card, bank transfer, USSD or mobile money through Paystack."

## Mercado Pago

Cards, Pix, boleto, OXXO and Mercado Pago account balances.

| Field | Required | Notes |
|---|---|---|
| Access token | Yes | Mercado Pago → Your integrations → your application. Production credentials start with `APP_USR-`, test credentials with `TEST-` |
| Webhook secret signature | No | Your integrations → Webhooks → Configure notifications. Reveal the secret signature once the URL is saved, and paste it here |

- **Webhook:** in Mercado Pago, open Your integrations → your application → Webhooks, paste the webhook URL for the mode you use, tick **Payments**, save, then copy the secret signature into Ambikly. Without the secret, a notification only prompts Ambikly to ask Mercado Pago again. Mercado Pago's own record decides either way.
- **Currencies:** ARS, BRL, CLP, COP, MXN, PEN, UYU. A Mercado Pago account takes only the currency of its own country, so BRL needs a Brazilian account, MXN a Mexican one, and so on.
- **HTTPS:** Mercado Pago ignores return and notification addresses that are not HTTPS. On a plain-HTTP site, buyers are not sent back automatically and no notifications arrive.
- **Subscriptions:** no.
- **Default title and description:** "Mercado Pago" and "Pay with card, Pix, boleto, OXXO or your Mercado Pago account."

## Flutterwave

Cards, bank transfer, USSD and mobile money.

| Field | Required | Notes |
|---|---|---|
| Secret key | Yes | Flutterwave dashboard → Settings → API Keys. Starts with `FLWSECK-`, or `FLWSECK_TEST-` for test payments, and ends with `-X` |
| Webhook secret hash | No | A long random value, at least 16 characters, typed both here and under Settings → Webhooks in Flutterwave |

- **Webhook:** in Flutterwave, open Settings → Webhooks, paste the webhook URL, set the secret hash, tick the charge and refund events (`charge.completed`, `refund.completed`), and save. Ambikly refuses every webhook until the secret hash is set. Until then, payments are confirmed only when the buyer comes back, and refunds made in Flutterwave are not recorded.
- **Currencies:** NGN, GHS, KES, USD, EUR, GBP, XAF, XOF, EGP, RWF, SLL, ZAR, TZS, UGX, ZMW.
- **Subscriptions:** yes.
- **Default title and description:** "Flutterwave" and "Pay with card, bank transfer, USSD or mobile money through Flutterwave."

## SSLCommerz

Cards, bKash, Nagad, Rocket and internet banking.

| Field | Required | Notes |
|---|---|---|
| Environment | No | **Sandbox (test payments)**, the default, or **Live (real payments)** |
| Store ID | Yes | From the email SSLCommerz sent when your store was approved. Sandbox stores get their own at developer.sslcommerz.com |
| Store password | Yes | The API store password, not the password you use to sign in to the merchant panel |

- **Webhook (IPN):** nothing to set. Ambikly gives SSLCommerz the IPN address with every payment. You can also save it under My Stores → IPN Settings as a fallback.
- **Currencies:** BDT, USD, EUR, GBP, AUD, CAD, SGD, INR, MYR. SSLCommerz charges buyers in BDT and converts other currencies at its own rate on the day. A refund is converted back at the rate of the original payment. Payments in BDT must be at least 10.00 BDT.
- **Refunds:** from the order screen only. Refunds made in the SSLCommerz panel are not reported to the store.
- **Subscriptions:** no.
- **Default title and description:** "SSLCommerz" and "Pay with card, bKash, Nagad, Rocket or internet banking through SSLCommerz."

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| The gateway is missing at checkout | It is off, a required field is empty, or the shopper's currency is not one it takes | Open its panel and read the notice at the top |
| The order was paid but stays `pending` | The buyer did not come back, and the webhook is not set up or is refused | Paste the webhook URL at the provider and save the webhook secret where the gateway has one |
| The provider's webhook log shows 503 | Razorpay without a Webhook secret, or Flutterwave without a Webhook secret hash | Save the secret in Ambikly |
| The provider's webhook log shows 401 or 400 | The secret saved in Ambikly is not the one set at the provider, or test and live are mixed up | Copy the secret again from the webhook you registered |
| An order is on hold with "does not match what this order owes" | The provider reported a different amount or currency | Check the payment in the provider's dashboard before fulfilling |
| A refund made at the provider is missing from the order | No webhook, no webhook secret, or SSLCommerz | Set up the webhook, or refund from the order screen |
| "… cannot take a payment smaller than …" | The order is below the provider's minimum | Offer another method for small orders |
| A subscription cart does not offer the gateway | Razorpay, Mercado Pago and SSLCommerz cannot renew | Use Stripe, PayPal, Mollie, Paystack or Flutterwave for subscriptions |

## Next

[Offline payment methods](/payments-offline) covers cash on delivery, bank transfer, check, manual payment and company billing.
