---
title: Store test mode
description: One switch that puts Stripe, PayPal and every other gateway on test keys or sandbox, marks orders as Test and keeps them out of reports. How to use it, what shoppers see, and what it changes.
prev:
  text: Payments overview
  link: /payments
next:
  text: Stripe
  link: /payments-stripe
---

# Store test mode

Since Ambikly 1.2.4, one switch lets you try the whole store, from the product page to the refund, without real money moving. It is under <span class="screen-path">Ambikly → Settings → Payments</span>: "Try the whole store without real money. Stripe and PayPal use their test keys, orders are marked Test and left out of reports, and shoppers see a test mode bar on the cart and checkout."

## Turn it on

<ol class="step-list">
  <li>For Stripe, enter <strong>Test keys for test mode</strong> (<strong>Test publishable key</strong> and <strong>Test secret key</strong>) beside the live keys. They are used instead of the keys above while store test mode is on, and are not needed when the main keys already are test keys. See <a href="/payments-stripe">Stripe</a>.</li>
  <li>For PayPal, enter a <strong>Sandbox app for test mode</strong> (<strong>Sandbox client ID</strong> and <strong>Sandbox client secret</strong>), not needed when PayPal's own mode is already Sandbox. See <a href="/payments-paypal">PayPal</a>.</li>
  <li>For a provider-page gateway (Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave, SSLCommerz and the Pro gateways), enter its test keys as its own keys.</li>
  <li>Switch on <strong>Store test mode</strong>.</li>
</ol>

The live keys stay where they are, so turning test mode off later is one click: **Turn off test mode**.

## What changes while it is on

| Area | In store test mode |
|---|---|
| **Stripe and PayPal** | Charge with their test (sandbox) credentials, whatever their own mode says: the test keys entered beside the live ones, or the main keys when they already are test keys. |
| **Other gateways** | A provider-page gateway is offered only while its own keys are test keys. |
| **Offline methods** | Cash on delivery, bank transfer, check and Net Terms invoices stay on: they never take money. |
| **A gateway that cannot test** | Hidden at checkout. The Payments list says why: "Hidden in test mode: no test keys." or "Hidden in test mode: its keys are live keys. Enter test keys to try it out." If nothing at all can be used, the screen says so: add test keys to a method, or switch on an offline method such as cash on delivery. |
| **Orders** | Every order placed is a test order with a **Test** badge wherever orders are listed, and the note "Placed in store test mode: no real payment was taken. Left out of reports." |
| **Dashboard, reports, digest** | Test orders are left out of the dashboard, the reports and the store digest. Once the store has test orders, Reports offers **Include test orders** to count them. |
| **Customers** | Since 1.2.5, test orders stay out of the Customers list, each customer's figures, the customers CSV and the dashboard's Recent activity. |

With Ambikly Pro, test orders also stay out of the AI recommendations' Frequently Bought Together, and out of a FluentCRM contact's orders, lifetime value and purchased products.

## An order keeps its mode

An order is refunded, renewed and confirmed by webhook in the mode it was placed in, whatever the switch says later:

- A refund of a live order while test mode is on goes through the live keys.
- A test order refunded after test mode is off goes through the test keys.

So you can leave test mode on for an afternoon on a live store without touching real orders, and clean up test orders after.

## What people see

| Who | Where | What |
|---|---|---|
| Staff | The WordPress toolbar, front and back | **Store test mode**, linking to the switch |
| Staff | The other store pages | "Test mode. Only staff see this. Shoppers see a test mode bar on the cart and checkout." |
| Shoppers | The cart and checkout only | "Test mode. No real payments are taken. Orders placed now are test orders." |

Nothing is drawn while test mode is off.

<div class="ui-warn"><strong>Careful:</strong> Shoppers can still place orders while test mode is on, and those orders are not paid. Turn it on when the store is not taking real orders, or for a short test on a quiet hour.</div>

## Test mode and shipping labels

Store test mode is about payments. Ambikly Pro's [Live Shipping Rates & Labels](/shipping-labels) has its own **Mode** (test or live) for labels, set in the add-on.

## For developers

- The switch is `test_mode` in the `payments` settings group, and a test order carries the order meta `test_mode`.
- `GET` and `POST /payments/test-mode` read and change it (administrators only).
- `ambikly_test_mode_changed` fires when it is switched; `ambikly_include_test_orders` counts test orders where they are left out; `ambikly_gateway_test_mode_ready` decides whether a gateway is offered in test mode.

See [Payment gateways](/developers/payment-gateways) for adding test mode support to your own gateway, and [Hooks & filters](/developers/hooks).

## Next

- [Payments overview](/payments)
- [Go-live checklist](/go-live)
