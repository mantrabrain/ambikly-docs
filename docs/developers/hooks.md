---
title: Hooks & filters
description: The ambikly_ actions and filters the Ambikly free core fires, with their arguments and where they fire, plus the dynamic hook patterns and the hooks the plugin's own docblock lists but does not emit.
prev:
  text: AI agents and MCP
  link: /developers/ai-agents
next:
  text: Webhooks
  link: /developers/webhooks
---

# Hooks & filters

The free core fires **269 named `ambikly_` hooks**: 63 actions and 206 filters. On top of those come four dynamic patterns whose name is built at runtime: `ambikly_account_tab_{tab}`, `ambikly_job_{hook}`, `ambikly_{$event}_subject_to_{$audience}` and `ambikly_{$event}_message_to_{$audience}`.

Register for them with plain `add_action()` and `add_filter()` from a small plugin of your own. Every hook on this page is available whether or not Ambikly Pro is installed. Hooks that only Pro fires are listed [at the end](#hooks-emitted-by-ambikly-pro).

::: tip How the count is made
The figure is the number of distinct literal hook names passed to `do_action()`, `apply_filters()` or their `_ref_array` variants in the free plugin's `src/` and `templates/` (Ambikly 1.2.5). A name with several call sites counts once. `ambikly_checkout_completed`, for example, has two call sites and the second passes `null` as the payment. See [the note below](#checkout-completed-can-fire-with-null).
:::

## Actions

All 63 actions in the free core.

### Orders and checkout

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_order_created` | `Order $order` | After an order row and its items are written, before payment is attempted (`OrderService::create()`) |
| `ambikly_order_paid` | `Order $order` | When an order becomes paid, from checkout or from a gateway callback |
| `ambikly_order_status_changed` | `Order $order`, `string $old`, `string $new` | Every status change, including ones made through `POST /orders/{id}/status` |
| `ambikly_order_refunded` | `Order $order`, `Refund $refund` | After any refund is written and the order totals are updated |
| `ambikly_order_items_refunded` | `Order $order`, `Refund $refund`, `array $refundedLines` | When particular lines were refunded, just before `ambikly_order_refunded`. One row per line: `order_item_id`, `product_id`, `variation_id`, `name`, `quantity`, `amount`, `restocked` |
| `ambikly_order_items_edited` | `Order $order`, `float $before`, `float $after`, `string[] $changes` | After an unpaid order's items were edited in the admin. `$before`/`$after` are the old and new totals |
| `ambikly_order_customer_changed` | `Order $order`, `int $oldCustomerId`, `int $newCustomerId` | After an order was moved to another customer. `0` means a guest order |
| `ambikly_order_disputed` | `Order $order`, `string $key`, `string $message` | When a gateway reports a dispute or chargeback; the order gets a note and the store's admins an email first |
| `ambikly_order_payment_started` | `Order $order`, `PaymentResult $payment`, `array $before` | When a payment for an existing order (the pay page) went through or was started. `$before` holds the previous `status`, `payment_method` and `payment_method_title` |
| `ambikly_checkout_before_totals` | `CartService $cart`, `WP_REST_Request $request` | During checkout, before totals are computed, for form input that changes the price (a VAT ID) |
| `ambikly_checkout_order_saved` | `Order $order`, `CartService $cart` | After checkout saved the order and its items |
| `ambikly_checkout_completed` | `Order $order`, `PaymentResult\|null $payment` | Once per order: from `CheckoutService` when the payment finished in the request, or on the thank-you page for a redirect gateway, where arg 2 is `null` |
| `ambikly_render_checkout` | none | Just before the checkout page renders |

### Payment gateways

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_hosted_payment_settled` | `Order $order`, `HostedGateway $gateway`, `array $result` | After a hosted gateway (Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave, SSLCommerz) confirmed the amount and the order was marked paid |
| `ambikly_stripe_order_settled` | `Order $order`, `string $intentId`, `object $object` | After Stripe settled an order |
| `ambikly_stripe_webhook_event` | `object $event`, `Stripe $gateway` | For every Stripe webhook, after the signature is verified. Useful for events with no order, such as card updates |
| `ambikly_paypal_webhook_event` | `array $event` | For every verified PayPal webhook |
| `ambikly_paypal_account_saved` | `array $ids`, `array $saved` | After a PayPal vaulted account was saved for a customer |
| `ambikly_paypal_account_removed` | `array $ids`, `string $reason` | After a PayPal vaulted account was removed |
| `ambikly_mollie_webhook_payment` | `array $payment`, `Order $order` | For a Mollie webhook, with the payment fetched from Mollie |
| `ambikly_razorpay_webhook_event` | `array $event` | For a verified Razorpay webhook |
| `ambikly_paystack_webhook_event` | `array $event` | For a verified Paystack webhook |
| `ambikly_mercado_pago_webhook_payment` | `array $payment` | For a Mercado Pago notification, with the payment fetched from Mercado Pago |
| `ambikly_test_mode_changed` | `bool $on` | When store test mode is switched on or off, after the change is written to the audit log |
| `ambikly_flutterwave_webhook_event` | `array $event` | For a verified Flutterwave webhook |
| `ambikly_sslcommerz_ipn` | `array $posted`, `Order $order` | For an SSLCommerz IPN that passed validation |

### Products, stock and reviews

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_product_saved` | `Product\|array $product` | After a product is saved: a `Product` from the product editor, a row array from bulk edit and from the Stock & prices grid |
| `ambikly_product_duplicated` | `int $newId`, `int $sourceId` | After a product was copied (the copy is a draft). Copy your own per-product data here |
| `ambikly_products_trashed` | `int[] $ids` | After products were moved to the trash |
| `ambikly_products_restored` | `int[] $ids` | After products were restored from the trash |
| `ambikly_before_products_deleted` | `int[] $ids` | Before products are deleted for good. Order lines keep their name, SKU and price |
| `ambikly_inventory_grid_saved` | `array $plans` | After rows were saved on the Stock & prices screen. Each plan: `product_id`, `variation_id`, `set` (columns written), `delta` (stock moved by) |
| `ambikly_inventory_alert_sent` | `string $event`, `Product $product`, `int $qty` | After a low-stock or out-of-stock email was sent. `$event` is `low_stock` or `out_of_stock` |
| `ambikly_stock_changed` | `int $productId`, `int $variationId`, `int\|null $before`, `int $after` | A tracked stock count changed, or tracking was turned on or off, by any route: orders, refunds, the editors, import, REST or WP-CLI. Fires whether or not the stock history is kept. `$variationId` is `0` for the product's own count, `$before` is `null` when it was not counted before. Back-in-stock alerts listen here |
| `ambikly_stock_alert_subscribed` | `int $id`, `string $status` | An address was put on a back-in-stock list. `$status` is `pending` (a guest, until the email is confirmed) or `active` |
| `ambikly_stock_alert_confirmed` | `int $id` | A guest clicked the confirm link in the email |
| `ambikly_stock_alert_unsubscribed` | `int $id` | A shopper used the one-click unsubscribe link |
| `ambikly_stock_alert_sent` | `int $id`, `array $row` | After a shopper was told a product is back in stock |
| `ambikly_review_submitted` | `Review $review` | After `POST /reviews` writes the row, whether or not it was auto-approved |
| `ambikly_review_approved` | `Review $review` | When a review is published, one at a time or in bulk |

### Customers and the account area

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_customer_created` | `Customer $customer` | When a customer record is created: at checkout, on a logged-in shopper's first use of the account area, from the admin, or by a company invite. Backs the `customer.created` webhook |
| `ambikly_customer_deleted` | `Customer $customer` | Inside `Customer::delete()`, before the row is removed |
| `ambikly_customer_registered` | `int $userId` | A shopper made an account on the store's own account page |
| `ambikly_account_dashboard_after` | `Customer $customer` | At the end of the account dashboard tab |
| `ambikly_account_order_detail_after` | `Order $order`, `array $context` | At the end of one order's page in the account area |

### Downloads

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_download_served` | `string $token`, `array $result`, `string $file_url` | After a digital download is authorized and the file URL resolved |
| `ambikly_download_refused` | `string $token`, `array $result`, `WP_Error $refusal` | When `ambikly_download_blocked` refused a download |
| `ambikly_download_file_protected` | `string $url`, `string $newUrl` | A digital product's file was moved into the protected folder (Tools, or `wp ambikly downloads protect`). Every product, order and media reference already points at `$newUrl` |

### Emails

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_email_send_before` | none | Immediately before `Mailer` calls `wp_mail()` |
| `ambikly_email_send_after` | none | Immediately after `wp_mail()` returns |
| `ambikly_store_email_sent` | `string $event`, `string $audience`, `bool $sent`, `array $log` | After one of the registered store emails (see `ambikly_store_emails`) was handed to the mailer |

### Templates, storefront and documents

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_before_template_part` | `string $template_name`, `string $located`, `array $args` | Before a template file is included, for both the storefront and the email templates |
| `ambikly_after_template_part` | `string $template_name`, `string $located`, `array $args` | After a template file is included |
| `ambikly_product_card_start` | `Product $product` | First thing inside `shop/product-card.php` |
| `ambikly_product_card_end` | `Product $product` | Last thing inside `shop/product-card.php` |
| `ambikly_product_detail_body` | `Product $product` | In the product page layout, below the main product body |
| `ambikly_page_marked_private` | `string $reason` | When a response is marked uncacheable (`cart-page`, `checkout-page`, `account-page`, `thank_you-page`, `mini-cart`, `cart-block`), for a page cache with its own switch |
| `ambikly_invoice_store` | `Order $order` | In the invoice's store block |
| `ambikly_invoice_party_billing` | `Order $order` | In the invoice's billing block |
| `ambikly_invoice_totals` | `Order $order` | In the invoice's totals block |
| `ambikly_invoice_notes` | `Order $order` | In the invoice's notes block |
| `ambikly_invoice_after` | `Order $order` | At the foot of the invoice |
| `ambikly_packing_slip_after` | `Order $order` | At the foot of the packing slip |

### Arguments and `add_action()`

WordPress passes only one argument by default. Declare the count you need:

```php
add_action('ambikly_order_status_changed', function ($order, $old, $new) {
    // ...
}, 10, 3);
```

Getting this wrong is the most common cause of "my hook fires but the variables are empty".

## Filters

206 filters. The ones a store integration reaches for most often are grouped first; the email subject and message filters have [their own section](#email-subject-and-message-filters).

### Cart and checkout

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_cart_totals` | `array $totals`, `CartService $cart` | The cart totals, every time they are computed (after tax) |
| `ambikly_cart_discount` | `float $discount`, `float $subtotal`, `CartService $cart`, `array $lineDiscounts` | A pre-tax reduction. Anything added here is treated like a coupon discount, so tax is computed on the discounted amount |
| `ambikly_cart_line_discounts` | `array $lineDiscounts`, `CartService $cart` | Which lines a pre-tax reduction came off (`[line key => amount]`) |
| `ambikly_cart_line_discountable` | `bool $discountable`, `array $line` | Whether a line may take a discount |
| `ambikly_cart_fees` | `array $fees`, `CartService $cart`, `array $context` | Extra charges (payment surcharge, small-order fee). Each fee is `{ id, label, amount, taxable, tax_class, source, meta }` and becomes its own order line |
| `ambikly_cart_line_today` | `null $today`, `array $item`, `CartService $cart` | What a line costs today when that differs from its price (free trial, sign-up fee). Return `['price' => float, 'subscription' => array]` |
| `ambikly_cart_item_requires_shipping` | `bool $requires`, `Product $product` | Whether a line needs shipping. Default: not downloadable |
| `ambikly_cart_item_tax_status` | `string $status`, `Product $product` | A line's tax status, whatever the product says |
| `ambikly_cart_reverse_charge` | `bool $reverse`, `CartService $cart` | Whether the buyer accounts for VAT themselves (EU reverse charge) |
| `ambikly_cart_apply_other_code` | `null $result`, `string $code`, `CartService $cart` | A code typed in the coupon field that is not a coupon (Pro gift cards). Return `null` to pass, `false` when it is not yours, a `WP_Error` to refuse, or an array when applied |
| `ambikly_max_line_quantity` | `int $max` | The largest quantity one cart line may hold |
| `ambikly_coupon_attempts_per_minute` | `int $max` | Coupon attempts per visitor per minute. Default `10` |
| `ambikly_stock_shortfalls` | `array $shortfalls`, `array $items` | After stock is checked at checkout or on the pay page, before the order is refused |
| `ambikly_stock_hold_applies` | `bool $applies`, `string $method` | Whether stock is held for an unpaid order placed with this payment method |
| `ambikly_checkout_core_fields` | `array $fields` | The checkout form's own fields as the store set them up (on/off, label, required, order) |
| `ambikly_checkout_fields` | `array $fields` | Merchant-added checkout fields. Empty unless the Pro Checkout Field Editor add-on supplies some |
| `ambikly_checkout_billing_address_always` | `bool $always` | Ask for a billing address even when the order needs no shipping. Default `false` |
| `ambikly_checkout_terms_required` | `bool $required` | Whether the shopper must accept the terms |
| `ambikly_checkout_order_item` | `array $item` | Each order line checkout is about to write |
| `ambikly_checkout_order_meta` | `array $meta`, `CartService $cart`, `array $totals` | Meta saved on the new order |
| `ambikly_checkout_needs_payment_method` | `bool $needs`, `Order $order`, `PaymentGateway $gateway`, `CartService $cart` | Whether a payment method must be collected when nothing is owed today (a free trial that renews) |
| `ambikly_guest_checkouts_per_10_minutes` | `int $max` | Guest checkout attempts per IP per 10 minutes. Default `20` |
| `ambikly_order_number_prefix` | `string $prefix` | The prefix of new order numbers. Default `'AMB-'` |
| `ambikly_shipping_rates` | `array $rates`, `array $context` | The rates `ShippingService` resolved for an address. Each rate has `title`, `cost`, `tax_status`; `$context` has `subtotal`, `quantity`, `weight`, `items`, `address` and `subtotal_after_discount` (the figure free shipping measures against) |
| `ambikly_cart_cross_sells` | `array[] $rows`, `int[] $inCart`, `int $limit` | The products the cart page suggests ("You may also like") beside what is in the cart, at most `$limit` |
| `ambikly_cart_free_shipping_progress` | `array\|null $progress`, `array $cart` | How far the cart is from free shipping: `{ threshold, remaining, reached }`, or `null` for no progress bar. `$cart` is the `/cart` view |
| `ambikly_state_required` | `bool $required`, `string $country` | Whether checkout and the account address form require a state for this country. Default: true where the country has a state list, except the countries whose post goes without one |

### Payments

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_payment_gateways` | `PaymentGateway[] $gateways` | The gateway registry, once per request inside `PaymentManager`. **The result is memoized.** See [Payment gateway API](/developers/payment-gateways) |
| `ambikly_payment_gateway_allowed` | `bool $allowed`, `PaymentGateway $gateway`, `array $context` | Whether a gateway is offered for this payment. Pro's Multi-Currency add-on limits gateways per currency here |
| `ambikly_order_pay_gateways` | `PaymentGateway[] $gateways`, `Order $order`, `array $context` | The methods offered on the pay page for an existing order. Anything checkout would not offer is dropped again |
| `ambikly_order_pay_state` | `array $state`, `Order $order` | Whether an existing order may be paid. Return `['code' => ..., 'payable' => false, 'message' => ...]` to refuse |
| `ambikly_order_payment_instructions` | `string $text`, `Order $order` | Instructions shown for an order waiting for an offline payment |
| `ambikly_order_requires_recurring` | `bool $requires`, `Order $order` | Whether the order needs a gateway that can charge again |
| `ambikly_offline_payment_gateways` | `string[] $ids` | Gateways that take no money online. Default `cheque`, `bank_transfer`, `cod`, `net_terms`, `manual` |
| `ambikly_redirect_payment_gateways` | `string[] $ids` | Gateways that send the shopper away to pay. Default `stripe`, `paypal` |
| `ambikly_pay_on_delivery_methods` | `string[] $ids` | Methods paid on delivery. Default `cod` |
| `ambikly_gateways_recording_own_charge` | `string[] $ids` | Gateways that write their own charge to the order ledger. Default `stripe`, `paypal` |
| `ambikly_payment_cancel_url` | `string $url`, `Order $order`, `PaymentGateway $gateway` | Where a shopper who cancels at the provider is sent back to |
| `ambikly_pending_gateway_order_ttl` | `int $seconds` | How long an unpaid gateway order waits before it is cancelled. Default one day |
| `ambikly_order_pay_attempts_per_10_minutes` | `int $max` | Pay-page attempts per IP. Default `20` |
| `ambikly_order_pay_attempts_per_order_per_10_minutes` | `int $max` | Pay-page attempts per order. Default `10` |
| `ambikly_gateway_log` | `bool $log`, `string $gatewayId`, `string $line` | Return `false` to keep a line out of a hosted gateway's log |
| `ambikly_stripe_checkout_body` | `array $body`, `Order $order` | The Stripe Checkout Session request |
| `ambikly_stripe_minimum_charge` | `float $minimum`, `string $currency` | Stripe's minimum charge per currency |
| `ambikly_paypal_vault_terms` | `array $terms`, `PayPal $gateway` | The vault terms sent when PayPal saves an account |
| `ambikly_paypal_renewal_payment_source` | `array $source` | The payment source of a PayPal renewal charge |
| `ambikly_mollie_payment_body` | `array $body`, `Order $order` | The Mollie payment request |
| `ambikly_razorpay_payment_link_body` | `array $body`, `Order $order` | The Razorpay payment link request |
| `ambikly_paystack_initialize_body` | `array $body`, `Order $order` | The Paystack transaction request |
| `ambikly_mercado_pago_preference_body` | `array $body`, `Order $order` | The Mercado Pago preference request |
| `ambikly_flutterwave_payment_body` | `array $body`, `Order $order` | The Flutterwave payment request |
| `ambikly_sslcommerz_session_body` | `array $body`, `Order $order` | The SSLCommerz session request |
| `ambikly_order_refunds_online` | `bool $online`, `Order $order` | Whether this order's refunds go back through a payment provider (`payment_summary.refunds_online` on the order screen). When `false`, the refund form leaves out the record-only box. Default: the gateway refunds online and is not Manual Payment or net terms |
| `ambikly_refund_merchandise_portion` | `float $portion`, `float $refunded`, `float $base`, `float $nonGoods`, `Order $order` | How much of a refund counts against the goods rather than shipping and tax |
| `ambikly_gateway_test_mode_ready` | `bool $ready`, `PaymentGateway $gateway` | Whether a gateway can take test payments in store test mode. One that cannot is hidden at checkout while test mode is on, and Settings → Payments says why. See [Payment gateway API](/developers/payment-gateways#store-test-mode) |
| `ambikly_include_test_orders` | `bool $include` | Count orders placed in store test mode in the dashboard, the reports and the store digest. Default `false` |
| `ambikly_stripe_express_blocker` | `string $reason` | Why the Stripe express buttons (Apple Pay, Google Pay, Link) are not offered. Default `''` after the built-in checks; return a non-empty reason to hide them |
| `ambikly_stripe_express_on_page` | `bool $here` | Whether the Stripe express buttons load on this page, from the places chosen under Payments → Stripe → Express buttons |
| `ambikly_stripe_express_saves_card` | `bool $save`, `CartService $cart` | Whether an express wallet payment keeps the card for later off-session charges, for a cart with no subscription. Default `false` |
| `ambikly_stripe_express_intent_body` | `array $body`, `Order $order` | The Stripe PaymentIntent request an express wallet payment makes |
| `ambikly_paypal_express_blocker` | `string $reason` | Why the PayPal, Pay Later and Venmo express buttons are not offered. Return a non-empty reason to hide them |
| `ambikly_paypal_express_on_page` | `bool $here` | Whether the PayPal express buttons load on this page |
| `ambikly_paypal_express_order_body` | `array $body`, `array $unit` | The PayPal order request a press of an express button makes |
| `ambikly_paypal_express_orders_per_10_minutes` | `int $max` | PayPal express orders one network may start, and captures it may make, in ten minutes. Default `30` |

### Products and storefront

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_product_permalink` | `string $url`, `Product $product` | Every product URL. The default is `/product/{slug}/` (the base is set under Settings → Store → Permalinks), or `{shop page}?ambikly_product={slug}` on plain permalinks |
| `ambikly_category_permalink` | `string $url`, `mixed $category` | A product category's address: `/product-category/{slug}/`, or the shop with `?category={id}` on plain permalinks |
| `ambikly_term_permalink` | `string $url`, `string $taxonomy`, `string $slug` | A product tag's or brand's address. `$taxonomy` is `tag` or `brand` |
| `ambikly_pretty_permalinks` | `bool $on` | Whether the store's pretty addresses are used. Return `false` to keep the query-string addresses on a site with pretty permalinks |
| `ambikly_product_card_badge_limit` | `int $limit` | How many badges a product card shows at most. Default `2` |
| `ambikly_stock_alerts_enabled` | `bool $enabled` | Whether back-in-stock alerts are on. Starts from Settings → Store rules → Inventory, on by default |
| `ambikly_stock_alerts_offered` | `bool $offered`, `object $product` | Whether this sold-out product offers the alert form. Asked only for a published product that is not external and whose price catalog mode shows |
| `ambikly_stock_alert_page` | `null $handled`, `int $status`, `string $html`, `string $title` | The small page the alert's confirm and unsubscribe links answer with. Return anything but `null` to stop it being printed (the plugin's tests use this) |
| `ambikly_product_on_sale` | `bool $onSale`, `Product $product` | Inside `Product::isOnSale()` |
| `ambikly_on_sale_sql` | `string $sql`, `string $table` | The SQL condition the shop's On sale filter and its count use. An add-on that changes `ambikly_product_on_sale` adjusts it here (Pro Flash Sales adds running percent-off campaigns and leaves out sale prices a schedule holds back) |
| `ambikly_product_campaign_price` | `float\|null $price`, `Product $product` | A running campaign's price for the product, or `null` |
| `ambikly_variation_campaign_price` | `float\|null $price`, `array $variation`, `int $productId` | The same for a variation (Pro Flash Sales). A lower stored sale price still wins |
| `ambikly_variation_on_sale` | `bool $onSale`, `array $variation`, `int $productId` | Whether a variation's sale price applies today |
| `ambikly_product_card_badges` | `array $badges`, `Product $product`, `array $context` | Badges on a product card and the product page. Each badge is `['key' => ..., 'label' => ...]`; `$context` has `in_stock` and `catalog` |
| `ambikly_product_card_actions` | `array $actions`, `int $productId`, `Product $product` | Extra buttons next to Add to cart on a product card |
| `ambikly_product_card_html` | `string $html`, `Product $product`, `int\|null $position` | A product card's finished markup. `$position` is its place in the grid, from 0 |
| `ambikly_product_card_options` | `array $options`, `Product $product` | The option swatches a card shows |
| `ambikly_show_product_card_options` | `bool $show` | Whether cards show option swatches at all |
| `ambikly_product_detail_actions` | `array $extras`, `int $productId`, `Product $product` | Extras next to the add-to-cart form on the product page |
| `ambikly_show_buy_now` | `bool $show`, `Product $product` | Whether the product page shows Buy now |
| `ambikly_after_add_to_cart` | `string $mode` | What the product page does after an add: `notice` (stay and show it) or `cart` (go to the cart) |
| `ambikly_floating_cart` | `bool $show` | Show the floating cart button in the corner on themes with no mini-cart block. Default `true`; return `false` to hide it |
| `ambikly_low_stock_message_threshold` | `int $threshold`, `Product $product` | The stock level at which the product page says "only N left". Default `5` |
| `ambikly_product_shipping_info` | `array $lines`, `Product $product` | The lines of the product page's "Shipping & returns" block |
| `ambikly_line_details` | `array $details`, `array $attributes`, `int $productId` | Rows printed under a cart or order line, as `['name' => ..., 'value' => ...]` |
| `ambikly_product_replaces_page_title` | `bool $replace`, `Product $product` | Whether a product replaces the page title |
| `ambikly_align_page_title` | `bool $align`, `WP_Post $page` | Whether store page titles are aligned to the store's width |
| `ambikly_product_layout_page` | `int $pageId` | The page used as the product page layout; `0` for the store's own |
| `ambikly_product_query_filters` | `array $args`, `array $request` | The shop query. Pro Multi-vendor turns `?vendor=slug` into a filter here |
| `ambikly_shop_show_filters` | `bool $show`, `array $atts` | Whether the shop shows its own filter panel |
| `ambikly_shop_filters_layout` | `string $layout` | The filter panel layout |
| `ambikly_shop_live_filters` | `bool $live` | Whether filters redraw the shop in place (Pro AJAX Filters) |
| `ambikly_catalog_mode_hides_prices` | `bool $hides`, `Product $product`, `string $mode` | Whether catalog mode hides this product's price |
| `ambikly_builder_widgets` | `array $widgets` | The store widgets every page builder integration offers |
| `ambikly_product_feed_enabled` | `bool $enabled` | Whether the product feed is served |
| `ambikly_product_feed_item` | `string $xml`, `Product $product`, `array\|null $variation` | One item of the product feed |
| `ambikly_storefront_gift_cards` | `null $config` | Gift card settings for the cart view (Pro Gift Cards) |

### Templates and assets

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_locate_template` | `string $template`, `string $template_name`, `string $theme_path`, `string $default_path` | Every template lookup, storefront, email and document alike. Return an absolute path to redirect it |
| `ambikly_template_args` | `array $args`, `string $name` | The variables a template receives, before it runs. `$name` is for example `shop/product-card.php` |
| `ambikly_needs_storefront_assets` | `bool $needed` | Force the storefront CSS and JS on (or off) for this request, for store content outside the post (widgets, template parts, page builders) |
| `ambikly_storefront_content_blocks` | `string[] $blocks` | Block names whose presence means storefront assets are needed |
| `ambikly_storefront_content_shortcodes` | `string[] $shortcodes` | Shortcodes whose presence means storefront assets are needed |
| `ambikly_storefront_page_has` | `bool $has`, `string[] $parts`, `string[] $shortcodes` | Whether an add-on decorating these parts of the store loads here |
| `ambikly_storefront_part_shortcodes` | `string[] $shortcodes`, `string $part` | Shortcodes that render a part of the store |
| `ambikly_storefront_css_parts` | `array $parts` | Which parts of `storefront.css` (`grid`, `product`, `checkout`) a page's bundle carries |
| `ambikly_bundle_assets` | `bool $bundle` | Whether storefront assets are bundled. Off under `SCRIPT_DEBUG` |
| `ambikly_preload_head_styles` | `bool $preload` | Whether storefront styles are preloaded in the head |
| `ambikly_preload_cart` | `bool $preload` | Whether the cart is printed into the page so it shows without a request |
| `ambikly_block_renderers` | `array $renderers` | Render callbacks and other registration arguments for the blocks in the plugin's `blocks/` folder, by block name |
| `ambikly_block_template` | `string $slug` | The block template a store page is drawn with on a block theme: `single-ambikly-product`, `archive-ambikly-product`, or `''` for the page's own |
| `ambikly_styles_after_theme` | `bool $after` | Whether the store's styles are moved after the theme's. Default `true` |
| `ambikly_store_full_width` | `bool $full` | Whether store pages take the theme's full-width layout through the theme's own setting (Astra, GeneratePress, Kadence, OceanWP and others). Return `false` to keep the theme's |
| `ambikly_wide_store` | `bool $on`, `string $theme`, `string $tag` | Whether a store shortcode's output is drawn wide inside a classic theme's narrow reading column. Default true on Twenty Nineteen, Twenty Twenty and Twenty Twenty-One |
| `ambikly_follow_dark_page` | `bool $follow` | Whether the store takes its dark colors on a theme's dark page. Return `false` when the theme styles the store for its dark page itself |
| `ambikly_archive_replaces_page_title` | `bool $replace`, `mixed $archive` | Whether a category, tag or brand page's heading becomes the list's name instead of the shop page's title ("Shop") |
| `ambikly_show_archive_intro` | `bool $show`, `mixed $archive` | Whether a category, tag or brand page shows its picture and description above the products |

### Customer account

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_account_tabs` | `array $tabs` | The account area's tab list. Keys become tab slugs |
| `ambikly_account_order_extras` | `string $html`, `Order $order` | HTML appended to an order in the account area |
| `ambikly_login_form_after` | `string $html` | HTML below the storefront login form |
| `ambikly_shopper_admin_bar` | `bool $show` | Whether shoppers see the WordPress admin bar. Default `false` |
| `ambikly_lost_password_limit` | `int $limit` | Password reset requests allowed in the window |
| `ambikly_order_lookups_per_15_minutes` | `int $max` | Guest order lookups per IP. Default `5` |
| `ambikly_order_lookup_emails_per_hour` | `int $max` | Order lookup emails per address. Default `3` |
| `ambikly_order_link_ttl` | `int $seconds` | How long an emailed order link works. Default one day, at least 300 seconds |
| `ambikly_register_verifies_email` | `bool $verify` | Whether an account made on the account page proves the email first, with a link to choose the password. Default `true`. Return `false` to let the shopper type a password at once |
| `ambikly_register_limit` | `int $limit` | Account sign-up attempts allowed per visitor address in 15 minutes. Default `5` |
| `ambikly_legacy_account_paths` | `string[] $bases` | The paths an account page used to be at (WooCommerce's `my-account`, its own page, Ambikly's), whose `/orders/`, view-order and other links redirect (301) to the Ambikly account page |

### Orders in the admin

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_admin_order_data` | `array $data`, `Order $order` | The admin order screen's payload. Pro Shipment Tracking adds `shipments` |
| `ambikly_fulfillment_statuses` | `array $statuses` | The fulfillment status vocabulary (`unfulfilled`, `shipped`, `fulfilled`, ...) |
| `ambikly_order_items_editable` | `string\|null $reason`, `Order $order` | Whether an order's items may be edited. Return a sentence to refuse, `null` to allow |
| `ambikly_order_other_payments` | `array $rows`, `Order $order` | Lines shown between tax and total for what a gift card, store credit or points paid |
| `ambikly_order_attribution` | `array $data`, `Order $order` | The order source about to be saved. Return `[]` to save nothing |
| `ambikly_capture_attribution` | `bool $on` | Whether to record where buyers came from |
| `ambikly_attribution_requires_consent` | `bool $required` | Whether the order-source cookie waits for consent. True when the WP Consent API is active |
| `ambikly_attribution_consent_category` | `string $category` | The consent category that cookie needs. Default `statistics` |
| `ambikly_attribution_landing_params` | `string[] $keys` | Query keys kept on a landing page URL |

### Emails, invoices and documents

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_all_smart_tags` | `array $tags`, `Order $order`, `array $extra` | The `{{smart_tag}}` map for an order |
| `ambikly_refund_smart_tags` | `array $tags`, `Order $order`, `Refund $refund` | The refund email's tags |
| `ambikly_order_email_extras` | `string $html`, `Order $order`, `string $audience` | HTML inside the order email body |
| `ambikly_send_order_status_email` | `bool $send`, `Order $order`, `string $old`, `string $new` | Return `false` to send no status email for this change |
| `ambikly_send_customer_order_status_email` | `bool $send`, `Order $order`, `string $oldStatus`, `string $newStatus` | Return `false` to send no shopper copy of this status email, when an add-on sends its own, better one for the same change. The store's copy still goes. Subscriptions uses it for a declined renewal, whose own email carries the pay link |
| `ambikly_send_order_refund_email` | `bool $send`, `Order $order`, `Refund $refund` | Return `false` to send no refund email for this refund |
| `ambikly_store_emails` | `array $emails` | The registry of store emails beyond the order emails. Core registers `low_stock`, `out_of_stock` and `store_digest`; Pro add-ons add their own |
| `ambikly_log_store_emails` | `bool $log`, `string $event`, `string $audience` | Whether a store email is written to the email log |
| `ambikly_log_order_emails` | `bool $log`, `Order $order` | Whether an order email is noted on the order |
| `ambikly_store_digest_now` | `null $now` | The time the store digest treats as now (for tests) |
| `ambikly_store_logo_url` | `string $url` | The store logo used in emails and documents |
| `ambikly_invoice_context` | `array $context` | Everything the invoice template receives. The main customization point for invoices |
| `ambikly_invoice_logo_url` | `string $url` | The invoice logo. Default: the store logo |
| `ambikly_invoice_pdf_renderer` | `null $pdf`, `string $html`, `Order $order` | When `?format=pdf` is requested. **There is no core implementation**: return PDF bytes, or `format=pdf` falls back to HTML |
| `ambikly_packing_slip_context` | `array $context` | Everything the packing slip template receives |
| `ambikly_packing_slip_logo_url` | `string $url` | The packing slip logo |

### Downloads, reviews and licenses

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_download_file_url` | `string $file_url`, `string $token`, `array $result` | The file a download serves. PDF Stamping substitutes a stamped copy here |
| `ambikly_download_blocked` | `null $refusal`, `string $token`, `array $result`, `string $file_url` | Return a `WP_Error` to refuse a download after all; its message is what the shopper reads |
| `ambikly_download_refusal_as_rest` | `bool $rest`, `WP_Error $refusal` | Whether a refusal is answered as JSON rather than a page |
| `ambikly_file_storage_ttl` | `int $seconds` | How long a signed link to a file in external storage stays valid |
| `ambikly_review_auto_approve` | `bool $auto`, `int $productId`, `array $request` | On review submission. Default: true only for a logged-in verified purchaser |
| `ambikly_issue_licenses_for_order` | `bool $issue`, `Order $order` | Whether license keys are issued for an order |
| `ambikly_order_deliverable_items` | `array $items`, `Order $order` | The lines an order delivers (a bundle delivers its parts) |

### Shipping, pickup and addresses

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_shipping_method_types` | `array $types` | Shipping method types added by add-ons. Each is offered as "+ label" in every zone under Settings → Shipping and priced at checkout by its own `cost` callback. See [Add a shipping method type](#add-a-shipping-method-type) |
| `ambikly_is_pickup_method` | `bool $pickup`, `string $methodOrKey` | Whether a shipping method is a pickup at the store, so the order is taxed by the store's address and asks for no delivery address. `$methodOrKey` is `local_pickup` or a key such as `local_pickup:7` |
| `ambikly_pickup_tax_address` | `array\|null $address` | The address a pickup order is taxed by: the chosen pickup location's, else the store's. Return `null` to tax it by the shopper's address like an order that ships |
| `ambikly_address_autocomplete_providers` | `array $providers` | The address suggestion providers a store can choose under Settings → Checkout → Address suggestions: id => `label`, `needs_key`, and for one an add-on brings, the `script` URL that registers it. Core offers `google` (Google Places) |
| `ambikly_address_autocomplete_on_page` | `bool $on` | Load address suggestions on a page other than checkout and My account. Default `false` |

### Visitor addresses and proxies

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_client_ip` | `string $ip`, `string $remote` | The address Ambikly counts a request against for every rate limit. `$remote` is `REMOTE_ADDR` |
| `ambikly_trusted_proxies` | `string[] $proxies` | Public addresses or CIDR ranges of proxies in front of the store that set `X-Forwarded-For`, such as a CDN other than Cloudflare or a hosted load balancer. `X-Forwarded-For` counts only from these; `CF-Connecting-IP` counts only from Cloudflare's own ranges |

### Stock, audit log and jobs

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_stock_history_enabled` | `bool $enabled`, `array $ctx`, `int $productId`, `int\|null $variationId` | Whether a stock change is written to the stock history |
| `ambikly_stock_history_retention_days` | `int $days` | How long stock history is kept. At least 30 |
| `ambikly_product_trash_days` | `int $days` | Days a trashed product is kept before it is deleted for good |
| `ambikly_audit_log_enabled` | `bool $enabled`, `string $action`, `string $objectType` | Return `false` to skip writing an audit entry |
| `ambikly_audit_log_retention_days` | `int $days` | How long audit entries are kept |
| `ambikly_job_runner_time_budget` | `float $seconds` | How long one queue tick keeps claiming batches. Default `20.0` |

### Money, currency and locale

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_active_currency` | `string $code` | The currency the shopper sees (Pro Multi-Currency sets it) |
| `ambikly_currency_rate` | `float $rate`, `string $code` | The rate from the store currency |
| `ambikly_currency_convert` | `null $converted`, `float $amount`, `string $code`, `array $context` | Return a converted amount to replace the rate math |
| `ambikly_price_decimals` | `int $decimals`, `string $currency` | Decimals a price is shown with |
| `ambikly_money_format` | `array $parts`, `string $currency` | The pieces a formatted amount is built from |
| `ambikly_countries` | `array $names` | The country list |
| `ambikly_states` | `array $states` | The state and province lists |
| `ambikly_inclusive_tax_note` | `string $note`, `array $entries`, `string $currency` | The "(includes $3.33 VAT)" line under a tax-inclusive total |

### AI agents, staff and Pro integration

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_abilities_enabled` | `bool $on` | Whether the store's abilities for AI agents register at all. Starts from Settings → Advanced. `add_filter('ambikly_abilities_enabled', '__return_false')` turns them off |
| `ambikly_abilities` | `array $defs` | The ability definitions (name => label, description, cap, input, required, readonly, destructive, idempotent, run). Add, change or remove abilities here |
| `ambikly_abilities_allow_gateway_refunds` | `bool $allow`, `Order $order` | Whether an AI agent may refund an order paid through an online gateway. Default `false`: such refunds are made in the admin |
| `ambikly_user_can_manage_finance` | `bool $can` | Whether the current user may do money-creating operations (refunds, store credit, points, payouts, full discounts). Default: `ambikly_manage_finance` or `manage_options` |
| `ambikly_is_pro_active` | `bool $active` | Whether Pro is active. Default: `AMBIKLY_PRO_VERSION` is defined; Pro also sets it to true |
| `ambikly_pro_license_status` | `string $status` | The license status shown in the admin app. Set by Pro |
| `ambikly_pro_enabled_addons` | `string[] $slugs` | Enabled Pro add-ons, so the admin menu shows only their screens. Set by Pro |
| `ambikly_primed_options` | `string[] $options` | Non-autoloaded options to fetch together in one query at `plugins_loaded` priority 1 |

## Email subject and message filters

Fourteen literal filters cover the order emails: three events (`order`, `order_status_change`, `order_refund`), two parts (subject, message) and two audiences (customer, admin), plus the customer's payment link email. They are the last layer: the stored option value (or the default) is passed in, and your return value is what gets sent.

| Hook | Arguments | Filters |
|---|---|---|
| `ambikly_order_subject_to_customer` | `string $subject` | Customer order notification subject |
| `ambikly_order_message_to_customer` | `string $message` | Customer order notification body |
| `ambikly_order_subject_to_admin` | `string $subject` | Admin order notification subject |
| `ambikly_order_message_to_admin` | `string $message` | Admin order notification body |
| `ambikly_order_status_change_subject_to_customer` | `string $subject` | Customer status-change subject |
| `ambikly_order_status_change_message_to_customer` | `string $message` | Customer status-change body |
| `ambikly_order_status_change_subject_to_admin` | `string $subject` | Admin status-change subject |
| `ambikly_order_status_change_message_to_admin` | `string $message` | Admin status-change body |
| `ambikly_order_refund_subject_to_customer` | `string $subject` | Customer refund subject |
| `ambikly_order_refund_message_to_customer` | `string $message` | Customer refund body |
| `ambikly_order_refund_subject_to_admin` | `string $subject` | Admin refund subject |
| `ambikly_order_refund_message_to_admin` | `string $message` | Admin refund body |
| `ambikly_payment_link_subject_to_customer` | `string $subject` | Payment link email subject |
| `ambikly_payment_link_message_to_customer` | `string $message` | Payment link email body |

The order, status-change and refund filters receive `get_option('ambikly_{event}_{subject|content}_for_{audience}')`, or the built-in default when the option is empty. The `message` filters run *before* `EmailTemplates::get_template()` wraps the result in the shared header and footer, so return inner content only, not a full HTML document.

Smart tags such as `{{order_number}}` are substituted after these filters run, so you can return a string containing them and they will still resolve.

Every other store email (core's `low_stock`, `out_of_stock` and `store_digest`, and the emails Pro add-ons register through `ambikly_store_emails`) goes through the dynamic pair `ambikly_{$event}_subject_to_{$audience}` and `ambikly_{$event}_message_to_{$audience}`, for example `ambikly_low_stock_subject_to_admin`. See [Dynamic hook patterns](#dynamic-hook-patterns).

::: warning There is no filter for the sender identity
`ambikly_email_from_name` and `ambikly_email_from_address` are **WordPress options**, not filters. Set them with `update_option()`, or use core's own `wp_mail_from` and `wp_mail_from_name` filters. See [Documented but not present](#documented-but-not-present).
:::

## Dynamic hook patterns

Four hooks have a name that is assembled at runtime.

### `ambikly_{$event}_subject_to_{$audience}` and `ambikly_{$event}_message_to_{$audience}`

Filters for every email registered through `ambikly_store_emails`.

| Part | Value |
|---|---|
| `{$event}` | The email's id: `low_stock`, `out_of_stock`, `store_digest` in core, or one a Pro add-on registers |
| `{$audience}` | `customer` or `admin` |
| Arguments | `string $subject` or `string $message`: the saved option `ambikly_{$event}_subject_for_{$audience}` / `ambikly_{$event}_content_for_{$audience}`, or the default |
| Fires | When that email is built. The message is wrapped in the shared header and footer after the filter |

### `ambikly_account_tab_{tab}`

Fires when the storefront account area renders a custom tab body.

| Part | Value |
|---|---|
| `{tab}` | The tab key you added through `ambikly_account_tabs` |
| Arguments | `Customer $customer` |
| Fires | Inside the account area, in place of the tab's content |

Add a tab and render it in two steps:

```php
add_filter('ambikly_account_tabs', function (array $tabs) {
    $tabs['warranty'] = __('Warranty', 'acme');
    return $tabs;
});

add_action('ambikly_account_tab_warranty', function ($customer) {
    echo '<h2>Your warranty registrations</h2>';
    echo '<p>Registered to ' . esc_html($customer->email) . '</p>';
});
```

Built-in tab keys already have handlers; use a key of your own.

### `ambikly_job_{hook}`

Fires when the job runner claims a queued job. `{hook}` is the job type string you passed to `JobQueue::enqueue()`.

| Part | Value |
|---|---|
| `{hook}` | Your job type, for example `webhook_deliver` |
| Arguments | `array $args`, `array $job` |
| Fires | From `JobRunner::process()`, once per claimed job |

Returning normally completes the job and deletes the row. Throwing schedules a backoff retry. A job type with no listener is failed immediately with "No handler registered" rather than retried forever. Full details are on the [Addon SDK](/developers/addon-sdk#the-job-queue) page.

```php
add_action('ambikly_job_acme_sync', function (array $args, array $job) {
    if (!acme_push($args['order_id'])) {
        throw new \RuntimeException('Push failed for order ' . $args['order_id']);
    }
}, 10, 2);
```

## Worked examples

### Add a shipping method type

A shipping method type is how an add-on puts its own rates in a zone, as Ambikly Pro's Live Shipping Rates & Labels does for Shippo. Once registered, the type is offered in every zone under <span class="screen-path">Settings → Shipping</span> as its `add_label`, and at checkout its `cost` callback prices it.

```php
add_filter('ambikly_shipping_method_types', function ($types) {
    $types['my_rates'] = [
        'label'        => __('Live rates', 'my-plugin'),
        'add_label'    => __('+ Live rates', 'my-plugin'),       // optional, default "+ {label}"
        'description'  => __('Priced by the carrier.', 'my-plugin'), // optional
        'settings_url' => admin_url('admin.php?page=my-plugin'), // optional
        // ShippingMethod $method, array $context (the cart context plus 'address').
        'cost'         => function ($method, array $context) {
            if (empty($context['address']['postcode'])) {
                return false; // not offered yet
            }
            return [
                ['id' => 'ground',  'title' => 'Ground',  'cost' => 7.5,  'description' => '3 business days'],
                ['id' => 'express', 'title' => 'Express', 'cost' => 19.0, 'description' => '1 business day'],
            ];
        },
    ];
    return $types;
});
```

The callback answers one of three ways:

- `false` or `null`: the method is not offered for this cart.
- A number: one rate, under the method's own title.
- A list of rates, each with an `id`, a `cost`, and optionally a `title` (else the method's own) and a `description` (shown on its own line under the rate). A rate without an id, or with an id already used, is dropped. Each rate is keyed in the cart like `my_rates:12@ground`: the type, the zone method's id, then the rate's id.

The id must not be a built-in type's, and the `cost` must be callable, or the type is ignored. A callback that throws offers nothing, and the zone's other methods stay on offer, so a carrier being down never blocks checkout. A zone's row of a type no add-on registers any more (its add-on was switched off) is not offered, and never falls back to a flat rate.

### Post to Slack when an order is paid

```php
add_action('ambikly_order_paid', function ($order) {
    wp_safe_remote_post('https://hooks.slack.com/services/XXX/YYY/ZZZ', [
        'timeout'  => 5,
        'headers'  => ['Content-Type' => 'application/json'],
        'body'     => wp_json_encode([
            'text' => sprintf(
                'Order %s paid: %s %s',
                $order->order_number,
                $order->currency,
                number_format((float) $order->total, 2)
            ),
        ]),
    ]);
});
```

For anything that must not be lost, queue it instead of posting inline — see the [job queue](/developers/addon-sdk#the-job-queue), or use a [webhook](/developers/webhooks), which already does the retrying for you.

### Free shipping over $75

```php
add_filter('ambikly_shipping_rates', function (array $rates, array $context) {
    $subtotal = (float) ($context['subtotal_after_discount'] ?? $context['subtotal'] ?? 0);
    if ($subtotal < 75.0) {
        return $rates;
    }
    foreach ($rates as &$rate) {
        $rate['cost'] = 0.0;
        $rate['title'] = __('Free shipping', 'acme');
    }
    return $rates;
}, 10, 2);
```

The store's currency is configurable; this example assumes USD.

### Change the order number prefix

```php
add_filter('ambikly_order_number_prefix', function () {
    return 'ACME-';
});
```

This affects orders created from that point on. Existing order numbers are stored, not computed, so they do not change.

### Add a "Best seller" badge to product cards

```php
add_filter('ambikly_product_card_badges', function (array $badges, $product) {
    if ((int) get_option('acme_bestseller_id') === (int) $product->id) {
        $badges[] = ['key' => 'bestseller', 'label' => __('Best seller', 'acme')];
    }
    return $badges;
}, 10, 2);
```

Badges render as spans you can target with CSS using the `key`.

### Write every status change to a log table

```php
add_action('ambikly_order_status_changed', function ($order, $old, $new) {
    global $wpdb;
    $wpdb->insert($wpdb->prefix . 'acme_order_log', [
        'order_id'   => (int) $order->id,
        'old_status' => $old,
        'new_status' => $new,
        'changed_at' => current_time('mysql'),
    ]);
}, 10, 3);
```

### Put a purchase-order number on the invoice

```php
add_filter('ambikly_invoice_context', function (array $context) {
    $order = $context['order'] ?? null;
    if ($order && !empty($order->customer_note)) {
        $context['po_number'] = $order->customer_note;
    }
    return $context;
});
```

`ambikly_invoice_context` and `ambikly_packing_slip_context` are the lightest way to customize those documents. For layout changes, copy the template into your theme as `ambikly/documents/invoice.php` or `ambikly/documents/packing-slip.php`; see [Template overrides](/developers/templates).

### Handle the redirect-gateway case safely

```php
add_action('ambikly_checkout_completed', function ($order, $payment) {
    // $payment is null when the action fires from the thank-you page (redirect gateways).
    $transactionId = $payment ? $payment->gatewayTransactionId : null;
    acme_record_conversion($order->id, $transactionId);
}, 10, 2);
```

## Documented but not present

`src/Support/Hooks.php` carries a docblock listing every hook the plugin emits. **Parts of that list are wrong.** Reading it and writing against it will cost you an afternoon, so the discrepancies are spelled out here.

| Name in the docblock | Reality |
|---|---|
| `ambikly_cart_item_added` | **Does not exist.** No `do_action()` anywhere emits it. Nothing fires when an item is added to the cart |
| `ambikly_cart_cleared` | **Does not exist.** Nothing fires when the cart is cleared |
| `ambikly_addon_registry` | **Wrong name.** The real filter is `ambikly_pro_addons`, and it lives in Ambikly Pro, not the free core. See [Addon SDK](/developers/addon-sdk#registering-a-third-party-add-on) |
| `ambikly_email_from_name` | **Not a filter.** It is a WordPress option read with `get_option()` |
| `ambikly_email_from_address` | **Not a filter.** Also an option |

To change the sender identity, set the options or use core's filters:

```php
// Either write the options Ambikly reads:
update_option('ambikly_email_from_name', 'Acme Store');
update_option('ambikly_email_from_address', 'orders@acme.example');

// Or filter at the wp_mail() level, which also covers WordPress's own mail:
add_filter('wp_mail_from_name', fn() => 'Acme Store');
add_filter('wp_mail_from', fn() => 'orders@acme.example');
```

To react to a cart change in the absence of `ambikly_cart_item_added`, hook the REST response with core's `rest_request_after_callbacks`, or use `ambikly_cart_totals`, which does fire every time totals are recomputed.

### Checkout completed can fire with null

It is emitted from two places, and fires once per order. `CheckoutService` fires it with the real `PaymentResult` when the payment finished inside the checkout request (offline methods, free orders, inline payments). For a gateway that sends the shopper away to pay (Stripe Checkout, PayPal and the hosted gateways such as Mollie or Razorpay), the storefront thank-you page fires it once the order is paid, and passes `null` as the second argument. Order meta (`checkout_completed_fired`) stops a refresh of the thank-you page from firing it again. Any handler that reads `$payment->status` without a null check throws a fatal error on exactly the gateways most stores use. Always null-check.

### The `Hooks` helper class is barely used

`Ambikly\Support\Hooks` exposes `Hooks::on()`, `Hooks::filter()`, `Hooks::fire()` and `Hooks::apply()`, which prepend `ambikly_` to a name for you. Nothing in either plugin calls those four; the only method in use is `Hooks::isProActive()`, which reads the `ambikly_is_pro_active` filter. They work, but they add a layer between your code and the hook name you are actually registering for, which makes grepping harder. Use plain `add_action()` and `add_filter()` with the full hook name, as every example on this page does.

## Hooks emitted by Ambikly Pro

These come from Ambikly Pro and its add-ons, so they fire only when Pro is active and, for an add-on's hooks, when that add-on is enabled with a valid license.

| Hook | Arguments | Fires |
|---|---|---|
| `ambikly_addon_activated` | `string $slug` | After an add-on is enabled, activated and booted (`AddonManager`) |
| `ambikly_addon_deactivated` | `string $slug` | After an add-on is disabled |
| `ambikly_subscription_created` | `Subscription $sub`, `Order $order` | A subscription was created from an order |
| `ambikly_subscription_started` | `Subscription $sub` | Staff started a subscription that was waiting to begin (`POST /subscriptions/{id}/start`) |
| `ambikly_subscription_renewed` | `Subscription $sub`, `Order $renewalOrder` | A renewal was paid |
| `ambikly_subscription_renewal_failed` | `Subscription $sub`, `Order $renewalOrder`, `string $code`, `string $message` | A renewal charge failed |
| `ambikly_subscription_cancelled` | `Subscription $sub` | A subscription was cancelled |
| `ambikly_subscription_resumed` | `Subscription $sub` | A paused subscription was resumed |
| `ambikly_subscription_expired` | `Subscription $sub` | A subscription reached its end |

Pro also emits `ambikly_pro_addons` (the add-on registry filter), `ambikly_pro_license_data_updated` (after any license API call), more Subscriptions actions (`ambikly_subscription_amount_changed`, `_plan_changed`, `_rescheduled`, `_paid_off`, `_card_updated`, `_payment_method_changed`, `_payment_method_lost`, `_paypal_updated`), webhook actions for its gateway add-ons (`ambikly_square_webhook_event`, `ambikly_authorize_net_webhook_event`, `ambikly_paddle_webhook_event`, `ambikly_airwallex_webhook_event`) and add-on specific hooks such as `ambikly_popup_lead_captured`, `ambikly_upsell_accepted` and `ambikly_social_login_connected`.

Live Shipping Rates & Labels adds four:

| Hook | Arguments | Use |
|---|---|---|
| `ambikly_pro_shipping_provider` | `Provider $provider`, `array $settings` | Filter. The rates and labels service, Shippo by default. Return another object that implements the add-on's `Provider` interface to plug in a different service |
| `ambikly_shipping_label_created` | `Order $order`, `array $label` | Action. After a label was bought, once per parcel |
| `ambikly_shipping_label_tracking` | `Order $order`, `array $label`, `string $before` | Action. After a tracking update from the webhook changed a label. `$before` is its previous tracking status |
| `ambikly_shippo_log` | `bool $log`, `string $message` | Filter. Whether a Shippo error is written to the PHP error log (once an hour per message). Default `true` | The subscription actions in the table back the `subscription.*` [webhook events](/developers/webhooks).

## Next

[Webhooks](/developers/webhooks) covers pushing these same events to an external HTTP endpoint, with signing and retries handled for you.
