---
title: Payments overview
description: The 13 payment methods built into Ambikly compared, the Pro gateways, how to set one up under Settings → Payments, how credentials are masked, and which gateways a subscription cart offers.
prev:
  text: Cart & checkout
  link: /cart-checkout
next:
  text: Store test mode
  link: /test-mode
---

# Payments overview

The free Ambikly plugin has 13 payment methods built in. Eight are online gateways that take the payment through a provider: Stripe, PayPal, and the six [hosted gateways](/payments-hosted). Five are offline methods that record how the customer will pay. Ambikly Pro adds four more gateways as add-ons. Ambikly takes no fee on any of them.

This page compares the methods, shows how to set one up, and explains which ones a customer sees at checkout.

## The 13 built-in methods

| Method | ID | Default title at checkout | Refunds from the order screen | Renews subscriptions | At checkout |
|---|---|---|---|---|---|
| [Stripe](/payments-stripe) | `stripe` | Credit / Debit Card | Yes | Yes | Redirects to a Stripe Checkout page |
| [PayPal](/payments-paypal) | `paypal` | PayPal | Yes | Yes, once PayPal allows your account to save buyers' PayPal accounts | Redirects to PayPal for approval |
| [Mollie](/payments-hosted#mollie) | `mollie` | Mollie | Yes | Yes | Redirects to Mollie's payment page |
| [Razorpay](/payments-hosted#razorpay) | `razorpay` | Razorpay | Yes | No | Redirects to a Razorpay payment link |
| [Paystack](/payments-hosted#paystack) | `paystack` | Paystack | Yes | Yes | Redirects to Paystack's checkout |
| [Mercado Pago](/payments-hosted#mercado-pago) | `mercado_pago` | Mercado Pago | Yes | No | Redirects to Mercado Pago's checkout |
| [Flutterwave](/payments-hosted#flutterwave) | `flutterwave` | Flutterwave | Yes | Yes | Redirects to Flutterwave's checkout |
| [SSLCommerz](/payments-hosted#sslcommerz) | `sslcommerz` | SSLCommerz | Yes | No | Redirects to SSLCommerz's payment page |
| [Cash on Delivery](/payments-offline#cash-on-delivery) | `cod` | Cash on Delivery | No | No | Places the order with nothing to collect now |
| [Direct Bank Transfer](/payments-offline#direct-bank-transfer) | `bank_transfer` | Direct Bank Transfer | No | No | Places the order and waits for the transfer |
| [Check Payments](/payments-offline#check-payments) | `cheque` | Check Payments | No | No | Places the order and waits for the check |
| [Net Terms](/payments-offline#bill-my-company-net-terms) | `net_terms` | Bill my company | Yes, releases the company's credit | No | Invoices the order to the buyer's company account |
| [Manual Payment](/payments-offline#manual-payment) | `manual` | Manual Payment | Yes, records the refund only | No | Marks the order paid at once. Staff only |

"Renews subscriptions" means the gateway can charge the buyer again later without them present, which a subscription renewal needs. Renewals are scheduled by the Pro [Subscriptions](/addons/subscriptions) add-on. Without Pro, a product with a billing period sells once and does not renew.

Only Stripe can charge a **post-purchase upsell** to the card already used, without a second checkout.

"Refunds from the order screen" means Ambikly sends the refund back through the provider. Manual Payment records the refund without contacting anything, and Net Terms releases the reserved company credit, because no money moved in the first place.

## Pro gateways

Ambikly Pro adds four more gateways. Each one is its own add-on and works like the hosted gateways: the buyer pays on the provider's page, and the order is marked paid only once the provider confirms the payment.

| Gateway | Add-on page |
|---|---|
| Square | [Square Payments](/addons/gateway-square) |
| Authorize.Net | [Authorize.Net Payments](/addons/gateway-authorize-net) |
| Paddle | [Paddle Payments](/addons/gateway-paddle) |
| Airwallex | [Airwallex Payments](/addons/gateway-airwallex) |

To use one, switch its add-on on under <span class="screen-path">Ambikly → Add-ons</span>. The gateway then appears under **Pro gateways** in <span class="screen-path">Ambikly → Settings → Payments</span>, where you enter its keys and switch it on. See [Managing add-ons](/addons-manage).

## The title and description customers see

The **Title shown at checkout** and **Description** you save for a method are what the shopper sees in the checkout payment list. The title is also what the order records as its payment method, so it appears on the order screen, in the order emails, on the order-pay page and in order lists. Leave either field empty to use the method's default wording.

Before 1.2.0, the checkout could show the default wording even after you had changed it. That is fixed.

### Default descriptions

| Method | Default description |
|---|---|
| Stripe | Pay securely via Stripe — cards, Apple Pay, Google Pay, Link. |
| PayPal | Pay with your PayPal balance, credit card, or local payment methods. |
| Mollie | Pay with iDEAL, cards, Bancontact, SEPA and other local methods through Mollie. |
| Razorpay | Pay with UPI, cards, netbanking or wallets through Razorpay. |
| Paystack | Pay with card, bank transfer, USSD or mobile money through Paystack. |
| Mercado Pago | Pay with card, Pix, boleto, OXXO or your Mercado Pago account. |
| Flutterwave | Pay with card, bank transfer, USSD or mobile money through Flutterwave. |
| SSLCommerz | Pay with card, bKash, Nagad, Rocket or internet banking through SSLCommerz. |
| Cash on Delivery | Pay with cash when your order is delivered. |
| Direct Bank Transfer | Place your order and pay via bank transfer using the details we send you. |
| Check Payments | Pay by check. Where to send it is shown after you place your order and in your order email. |
| Bill my company | Invoice this order against your company's account, payable per your agreed terms. |
| Manual Payment | Mark this order as paid immediately. Intended for admin / offline orders. |

A new store saves a title and description for Cash on Delivery and Direct Bank Transfer when it is installed. For bank transfer, the saved description is "Place your order and pay via bank transfer.", and that is what customers see until you change it.

### Instructions

The **Instructions** field is shown to the customer under **How to pay**, on the thank-you page and in the order-received email (the `{{payment_instructions}}` tag), for as long as the order is unpaid. Once the order is paid, cancelled, refunded or failed, the instructions disappear. Use the field for bank details, the address to mail a check to, or a payment reference.

If you leave it empty for Check Payments or Direct Bank Transfer, Ambikly writes instructions from your store details instead. See [Offline payment methods](/payments-offline#instructions-for-the-customer).

## What happens after a successful payment

Marking an order paid works the same way for every gateway. It is guarded against duplicates, so a retried webhook cannot run it twice:

<ol class="step-list">
  <li>Payment status becomes <code>paid</code> and <code>total_paid</code> is set to the order total.</li>
  <li>An order still in <code>pending</code> or <code>on-hold</code> moves to <code>processing</code>.</li>
  <li>An order note records the gateway transaction ID.</li>
  <li>Download grants and license keys are issued.</li>
  <li>An order whose contents are entirely digital completes automatically. A mixed cart stays in <code>processing</code>.</li>
</ol>

Cash on delivery, bank transfer and check never reach this point on their own. You mark the order paid from the order screen when the money arrives. See [Orders](/orders).

## What happens when a payment fails

When a gateway reports a failure, such as a declined card, a rejected request or an ineligible net-terms account, the order's payment status and order status both become `failed`, and the gateway's message is recorded as the reason. Moving the order to `failed` puts back the stock that was taken when the order was created, so a declined payment does not drain your inventory.

For a method that settles at checkout, the customer sees the message on the checkout form. Their cart is untouched, so they can fix the problem and try again.

### Coming back from a payment page without paying

A shopper who cancels on a provider's payment page, or whose payment fails or times out, comes back to the cart. The cart is still there. For the hosted gateways and the Pro gateways, a notice at the top of the cart says what happened, for example "Payment was cancelled. Your cart is still here, so you can try again or choose another payment method." See [Hosted gateways](/payments-hosted#when-the-buyer-does-not-pay).

Orders that were sent to Stripe, PayPal or a hosted gateway and never paid are checked every hour. After 24 hours they are failed and their stock is released. Before that happens, Ambikly asks Stripe or the hosted provider whether the buyer paid after all.

## Statuses a gateway can produce

Every order has two status fields. The order status drives your workflow, and the payment status tracks the money.

| Order status | Meaning |
|---|---|
| `pending` | Created, nothing settled yet. Redirect gateways sit here while the customer is away |
| `processing` | Work to do: pack it, ship it, or collect on delivery |
| `on-hold` | Do not ship. Waiting for money that arrives another way, or for you to check a payment |
| `completed` | Finished. Digital-only orders get here automatically once paid |
| `cancelled` | Called off. Stock is restored |
| `refunded` | Money returned |
| `failed` | The payment did not go through. Stock is restored |

| Payment status | Meaning |
|---|---|
| `pending` | Nothing collected yet |
| `paid` | Settled in full |
| `partially-paid` | Part of the total collected |
| `refunded` | Fully refunded |
| `partially-refunded` | Part of the total returned |
| `failed` | The gateway declined or errored |
| `invoiced` | Net terms: billed to a company account, not yet collected |

## Transaction records

Every payment writes a transaction row against the order. The row holds the gateway ID, the gateway's own transaction reference, the status the gateway reported, the amount, the currency and the gateway's response, with anything that looks like a credential removed.

These rows are more than an audit trail. A refund looks up the order's `paid` row to find the charge to reverse, and Stripe's card-on-file charges read the same row to find the saved customer and payment method. A gateway that never wrote a `paid` row cannot refund from the admin.

For Stripe and PayPal, a `pending` row is written at checkout, and a `paid` row is added when the webhook or the return confirms the money. The hosted gateways write their `paid` row when the provider confirms the payment. Every write path first checks for an existing `paid` row with the same reference, so a retried webhook does not create a duplicate.

## Setting up a payment method

Payment methods have their own settings screen. Only administrators can open it.

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Payments</span>. Methods are grouped under <strong>Online payments</strong>, <strong>Offline payments</strong> and, with Ambikly Pro, <strong>Pro gateways</strong>. Each row shows the method's title and description, its status (<strong>Active</strong>, <strong>Test mode</strong> or <strong>Off</strong>), and a <strong>Set up</strong> or <strong>Manage</strong> button. A search box appears above the list when there are more than six methods.</li>
  <li>Click <strong>Set up</strong> or <strong>Manage</strong> to open the method's panel.</li>
  <li>For an online gateway, enter its keys. Each gateway's page lists the fields.</li>
  <li>Change <strong>Title shown at checkout</strong>, <strong>Description</strong> and <strong>Instructions</strong> if you want to.</li>
  <li>Switch on <strong>Offer at checkout</strong>.</li>
  <li>Click <strong>Save</strong>. Changes take effect only after saving. If you close the panel with unsaved changes, Ambikly asks whether to discard them.</li>
</ol>

Each method is saved separately. There is no "save all" on this screen. Under the **Offer at checkout** switch, the panel says whether the method takes refunds from the order screen and whether it renews subscriptions.

### The fields every method has

| Field | Type | What it does |
|---|---|---|
| Offer at checkout | Switch | Whether the method is offered at all |
| Title shown at checkout | Text | The name the shopper sees and the order records |
| Description | Text | Shown under the title in the checkout payment list |
| Instructions | Text area | Shown under "How to pay" on the thank-you page and in the order-received email while the order is unpaid |
| Keys and settings | Text, password, select | Online gateways only. See [Stripe](/payments-stripe), [PayPal](/payments-paypal) and [Hosted gateways](/payments-hosted) |

### When a method is offered

Being switched on is necessary, but not always enough. Each method also checks the following:

| Method | Also needs |
|---|---|
| Stripe | A saved secret key |
| PayPal | A saved Client ID and Client secret |
| Hosted gateways | Every required field filled in, and a currency the provider takes |
| Manual Payment | A logged-in user with `ambikly_manage_store` (or `manage_options`) |
| Bill my company | A buyer on an active company account with net terms on and credit remaining. The switch does not matter for this one |

The other methods are offered whenever they are switched on.

If no method passes, the checkout page shows: `No payment methods are enabled. Enable one in admin → Settings → Payments.`

Whether a gateway takes test or real payments depends on its own keys or its own mode setting. A gateway in test mode shows **Test mode** on its row. To try the whole store at once, switch on [store test mode](/test-mode): every gateway then uses its test keys or sandbox, a gateway without them is hidden at checkout, and orders are marked Test and kept out of reports.

## How credentials are masked

Secret keys never leave the server in readable form once they are saved.

- When the Payments screen loads, each stored secret is masked with bullets, with only the **last four characters** visible, so you can tell which key is saved. A value of eight characters or fewer is masked completely.
- The same masking applies to the response after a save.
- When you save a panel without retyping a secret, the masked value is sent back. Ambikly recognizes it as unchanged and keeps the real secret.

In practice, **you can edit a method's title or description without re-entering its keys**. To change a key, type the new value in full.

For Stripe and PayPal, every credential field is masked. For the hosted gateways, only the secret fields are masked. Values that are not secret, such as Razorpay's Key ID or SSLCommerz's Store ID, are shown in full.

## Subscriptions limit the list

A cart with at least one subscription product offers only the gateways that can renew it: Stripe, Mollie, Paystack, Flutterwave, and PayPal once PayPal allows your account to save buyers' PayPal accounts. A subscription taken on a gateway that cannot renew would fail its first renewal and every one after it, so Ambikly does not offer that choice.

A subscription with nothing to pay today, such as a free trial, also needs a gateway that can save a payment method without charging. Stripe and PayPal can do that. The hosted gateways cannot.

If no gateway that can renew is set up, the checkout says: "The subscription in your cart needs a payment method that can charge each renewal, and none is available. Remove the subscription from your cart to check out the rest."

This is checked in two places. `GET /checkout/options` filters the list it offers, and the checkout checks again on submission, so a request that names a gateway that cannot renew is still refused. Eligibility for **Bill my company** is checked again in the same way, against the logged-in user.

## Gateway settings storage

All payment settings live in one WordPress option, `ambikly_settings_payments`, keyed by gateway ID. For each gateway, `enabled`, `title`, `description` and `instructions` sit at the top level, and the keys sit under a nested `credentials` key.

Three REST routes back the screen, all restricted to administrators:

| Method | Route | Notes |
|---|---|---|
| GET | `/payments/gateways` | Every registered gateway with its masked settings |
| POST | `/payments/gateways/{id}` | Save one gateway |
| POST | `/payments/gateways/paypal/recurring-check` | Ask PayPal again whether subscriptions can be paid with PayPal |

## Adding your own gateway

A third-party gateway registers through a filter:

```php
add_filter('ambikly_payment_gateways', function ($gateways) {
    $gateways[] = new My_Gateway();
    return $gateways;
});
```

The class must extend `Ambikly\Payments\PaymentGateway` and implement `process()`. Registered gateways appear on the Payments screen automatically, with the same title, description and instructions fields. A gateway that sends the buyer to a provider's page can extend `Ambikly\Payments\HostedGateway` instead. Its settings fields come from its `fields()` method, and it gets the shared return, webhook and start addresses.

What `process()` returns tells Ambikly how to update the order:

| Return | Effect |
|---|---|
| `PaymentResult::paid($transactionId)` | The order is marked paid, the cart is cleared, and the completion action fires |
| `PaymentResult::pending($message)` | The order is left in whatever state the gateway set, the cart is cleared, and the completion action fires |
| `PaymentResult::redirect($url)` | The browser is sent to `$url`. The cart is **not** cleared and no completion action fires. The gateway's own return or webhook handler confirms the payment later |
| `PaymentResult::failed($message)` | The order is moved to `failed`, its stock is restored, and `$message` is shown to the customer |

A gateway that stores a reusable payment method can also override `chargeRenewal()` for subscription renewals and `chargeAdditional()` for post-purchase upsells, and set `supportsRecurring` so subscription carts offer it. By default, the base class fails both. See [Payment gateway API](/developers/payment-gateways).

## Choosing what to enable

| Situation | Enable |
|---|---|
| Any store taking cards | Stripe |
| Customers who expect a PayPal button | PayPal, alongside Stripe |
| Selling in the Netherlands, Belgium or elsewhere in Europe with local methods | Mollie |
| Selling in India | Razorpay |
| Selling in Nigeria, Ghana, Kenya or South Africa | Paystack or Flutterwave |
| Selling in Latin America | Mercado Pago |
| Selling in Bangladesh | SSLCommerz |
| Selling subscriptions | Stripe, PayPal, Mollie, Paystack or Flutterwave |
| Offering post-purchase upsells | Stripe |
| Local delivery with payment on the doorstep | Cash on Delivery |
| Higher-value or B2B orders where card fees hurt | Direct Bank Transfer |
| Staff entering orders paid elsewhere | Manual Payment, which customers never see |
| Trade customers on account | Bill my company |

More methods are not always better. Every extra option is another decision at checkout. One or two online methods plus one offline method covers most stores.

## Where to go next

- [Stripe](/payments-stripe): keys, the Checkout Session flow, the webhook, refunds
- [PayPal](/payments-paypal): Orders v2, mode, the webhook, subscriptions
- [Hosted gateways](/payments-hosted): Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz
- [Offline payment methods](/payments-offline): the five methods that take no keys
