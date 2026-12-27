---
title: Endpoint reference
description: Every REST route in the ambikly/v1 and ambikly-pro/v1 namespaces in Ambikly 1.2.5 and Ambikly Pro 1.2.5, grouped by resource, with the permission each one requires and the publicly accessible routes listed separately.
prev:
  text: REST API
  link: /developers/rest-api
next:
  text: AI agents and MCP
  link: /developers/ai-agents
---

# Endpoint reference

This page lists every route Ambikly registers, grouped by resource. Read [REST API](/developers/rest-api) first for authentication, the response envelope and pagination.

Routes are relative to a namespace base URL:

- `ambikly/v1` → `https://example.com/wp-json/ambikly/v1`
- `ambikly-pro/v1` → `https://example.com/wp-json/ambikly-pro/v1`

| Namespace | Distinct routes (1.2.5) | Notes |
|---|---|---|
| `ambikly/v1` | 207 | Plus the namespace index. Measured at runtime |
| `ambikly-pro/v1` | 146 with every add-on on | 9 Pro core routes plus 137 add-on routes. Each add-on's routes exist only while that add-on is on |

The AI agents' MCP server is not under either namespace. It is `/wp-json/ambikly/mcp`, created by the WordPress MCP Adapter. See [AI agents and MCP](/developers/ai-agents).

## Reading the permission column

| Label | Permission callback | Passes for |
|---|---|---|
| **Manage** | `store_permission()` | `ambikly_manage_store` or `manage_options`: Administrator, Store Manager |
| **View** | `store_view_permission()` | `ambikly_view_store` or the above, which adds Support Agent |
| **Finance** | `Capabilities::requireFinance()` | `ambikly_manage_finance` or `manage_options`, widened or narrowed by `ambikly_user_can_manage_finance`. Administrators only by default |
| **Admin** | `admin_permission()` / `check_permissions()` | `manage_options` only |
| **Logged in** | `customer_permission()` or `is_user_logged_in()` | Any signed-in user, no capability required |
| **Public** | `public_permission()` / `__return_true` | Anyone, including logged-out visitors |

A custom store role (Settings → Team & Roles) passes **View** and **Manage** only on the routes that belong to an area the role has at that level. On any other route it gets a 403.

Every **Public** route also appears in [Publicly accessible routes](#publicly-accessible-routes).

---

## Free core routes: `ambikly/v1`

The free core registers every route from here to the Pro section.

### Products

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/products` | View | Paginated. `search`, `category_id`, `type`, `status`, `orderby`, `order`, `page`, `per_page` (default 50) |
| POST | `/products` | Manage | Rejects a sale price that is not lower than the regular price |
| GET | `/products/{id}` | View | The full product, with attributes, variations and files |
| PUT | `/products/{id}` | Manage | Partial update. A product in the Trash returns `409 product_trashed` until it is restored |
| DELETE | `/products/{id}` | Manage | Moves the product to the Trash. `force=true` deletes it permanently. A product already in the Trash returns `410` without `force`. With `EMPTY_TRASH_DAYS` set to 0, a delete is permanent |
| GET | `/products/{id}/usage` | Manage | Where the product is referenced, read before a delete is confirmed |
| POST | `/products/{id}/restore` | Manage | Brings a product back from the Trash |
| POST | `/products/bulk-delete` | Manage | Body: `{ "ids": [1,2,3] }`, plus `force` to delete permanently |
| POST | `/products/bulk-restore` | Manage | Body: `{ "ids": [...] }` |
| DELETE | `/products/trash` | Manage | Empties the Trash |
| POST | `/products/bulk-status` | Manage | Body: `{ "ids": [...], "status": "published" }` |
| POST | `/products/bulk-edit` | Manage | Price, sale price, stock, status, category and featured for many products at once |
| POST | `/products/{id}/duplicate` | Manage | Copies the product, with its variations, plans, files and terms, as a draft |
| GET | `/products/{id}/meta/{key}` | Manage | Key matches `[a-z0-9_-]+` |
| POST | `/products/{id}/meta/{key}` | Manage | Sets one meta value |
| DELETE | `/products/{id}/meta/{key}` | Manage | |

### Product attributes and variations

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/products/{product_id}/attributes` | View | |
| POST | `/products/{product_id}/attributes` | Manage | |
| GET | `/products/{product_id}/attributes/{id}` | View | |
| PUT | `/products/{product_id}/attributes/{id}` | Manage | |
| DELETE | `/products/{product_id}/attributes/{id}` | Manage | |
| GET | `/products/{product_id}/attributes/{attribute_id}/values` | View | |
| POST | `/products/{product_id}/attributes/{attribute_id}/values` | Manage | |
| PUT | `/products/{product_id}/attributes/{attribute_id}/values/{id}` | Manage | |
| DELETE | `/products/{product_id}/attributes/{attribute_id}/values/{id}` | Manage | |
| GET | `/products/{product_id}/variations` | View | |
| POST | `/products/{product_id}/variations` | Manage | Variation SKUs carry a UNIQUE key |
| GET | `/products/{product_id}/variations/{id}` | View | |
| PUT | `/products/{product_id}/variations/{id}` | Manage | |
| DELETE | `/products/{product_id}/variations/{id}` | Manage | |
| POST | `/products/{product_id}/variations/generate` | Manage | Builds every combination of the attribute values |
| POST | `/products/{product_id}/variations/bulk-update` | Manage | |
| POST | `/products/{product_id}/variations/bulk-delete` | Manage | |

### Attribute library

These are attributes shared across products (<span class="screen-path">Products → Attributes</span>).

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/attributes` | View | With term and product counts |
| POST | `/attributes` | Manage | |
| POST | `/attributes/reorder` | Manage | Body: `{ "ids": [...] }` |
| GET | `/attributes/make-global` | Manage | `?product_attribute_id=`. A preview that changes nothing |
| POST | `/attributes/make-global` | Manage | Turns a product's own attribute into a shared one. Body: `product_attribute_id`, `link` |
| GET | `/attributes/{id}` | View | With its terms |
| PUT | `/attributes/{id}` | Manage | A new name reaches every product that uses the attribute |
| DELETE | `/attributes/{id}` | Manage | Products keep their options as their own |
| GET | `/attributes/{id}/terms` | View | |
| POST | `/attributes/{id}/terms` | Manage | |
| POST | `/attributes/{id}/terms/reorder` | Manage | |
| PUT | `/attributes/{id}/terms/{term_id}` | Manage | |
| DELETE | `/attributes/{id}/terms/{term_id}` | Manage | |

### Categories, tags and brands

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/categories` | View | Paginated, default `per_page` 100, default order `sort_order ASC` |
| POST | `/categories` | Manage | |
| GET | `/categories/{id}` | View | |
| PUT | `/categories/{id}` | Manage | |
| DELETE | `/categories/{id}` | Manage | |
| POST | `/categories/bulk-delete` | Manage | |
| POST | `/categories/bulk-status` | Manage | |
| GET | `/tags` | **Public** | The storefront reads this for filtering |
| POST | `/tags` | Manage | |
| PUT | `/tags/{id}` | Manage | |
| DELETE | `/tags/{id}` | Manage | |
| GET | `/brands` | **Public** | |
| POST | `/brands` | Manage | Accepts `name`, `slug`, `description`, `logo`, `website` |
| PUT | `/brands/{id}` | Manage | |
| DELETE | `/brands/{id}` | Manage | |
| GET | `/products/{id}/terms` | **Public** | The tags and brands attached to a product |
| POST | `/products/{id}/terms` | Manage | Replaces the product's term assignments |

Tags and brands are registered from the same loop, so their routes have the same shape.

### Stock and prices

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/inventory` | View | The Stock & prices grid. `search`, `stock` (`all`, `low`, `out`, `untracked`), `page`, `per_page` |
| POST | `/inventory` | Manage | Body: `{ "lines": [ { product_id, variation_id?, price?, sale_price?, sku?, manage_stock?, stock_quantity?, stock_was?, stock_status? } ] }`. Fires `ambikly_inventory_grid_saved` |
| GET | `/stock-history` | View | Read-only adjustment log. `product_id`, `variation_id`, `source` (comma list), `direction` (`in`, `out`), `from`, `to`, `search`, `order_id`, `page`, `per_page` |
| GET | `/stock-history/export` | View | The same filters, as CSV (at most 5,000 rows, newest first) |

Stock history rows are written by the store as stock moves (orders, refunds, the grid, imports, WP-CLI). No API route writes them.

### Stock alerts

Back-in-stock alerts, the list under <span class="screen-path">Products → Inventory → Stock alerts</span>. See [Inventory](/inventory).

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/stock-alerts` | **Public** | A shopper asks to be told. Body: `product_id`, optional `variation_id`, `email`, and `website` (a honeypot that must stay empty). Rate limited per IP and per address. The answer to a guest never says whether the address is already known |
| GET | `/stock-alerts` | View | Products and variations with someone waiting. `product_id`, `search`, `availability` (`instock` or `outofstock`), `page`, `per_page` |
| GET | `/stock-alerts/subscribers` | View | The people waiting for one product. `product_id`, optional `variation_id` |
| GET | `/stock-alerts/export` | View | CSV of every alert, or one product's |
| POST | `/stock-alerts/send` | Manage | Body: `{ product_id, variation_id? }`. Emails those waiting now |
| POST | `/stock-alerts/delete` | Manage | Body: `{ "ids": [...] }` |

### Orders

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/orders` | View | Paginated, default 25. `search`, `status`, `payment_status`, `customer_id`, `date_from`, `date_to`, `orderby`, `order`, plus advanced filter rules |
| POST | `/orders` | Manage | Creates an order from the admin |
| GET | `/orders/statuses` | View | The store's order and payment status vocabulary |
| GET | `/tab-counts` | View | The status tab counts of the Products or Orders list in one request. `list` (`products` or `orders`) and `values` (comma-separated statuses, `all` for the total, at most 20) |
| GET | `/orders/views` | View | The signed-in person's saved order views |
| PUT | `/orders/views` | View | Saves them. Body: `{ "views": [ { name, filters } ] }` |
| GET | `/orders/labels` | View | The store's order labels |
| GET | `/orders/filter-fields` | View | What the Orders list can be filtered on |
| POST | `/orders/coupon-preview` | Manage | A coupon's real discount for a staff-made order, validated like a real save but nothing is created |
| POST | `/orders/quote` | Manage | What a staff-made order would come to (coupon, shipping, tax) before it is saved |
| GET | `/orders/{id}` | View | The order, with items, addresses and transactions |
| PUT | `/orders/{id}` | Manage | |
| DELETE | `/orders/{id}` | Manage | |
| POST | `/orders/{id}/status` | Manage | Fires `ambikly_order_status_changed` |
| GET | `/orders/{id}/notes` | View | |
| POST | `/orders/{id}/notes` | Manage | Body accepts `is_customer_visible` |
| POST | `/orders/{id}/labels` | Manage | Adds a label |
| DELETE | `/orders/{id}/labels` | Manage | Removes a label |
| POST | `/orders/{id}/items` | Manage | Edits the lines of an order |
| POST | `/orders/{id}/customer` | Manage | Changes the order's customer |
| POST | `/orders/{id}/resend-email` | Manage | Body: `email` is `receipt`, `status`, `link` (payment link) or `payment` |
| POST | `/orders/{id}/refund` | Manage | `amount`, `reason`, optional `items` (`id`, `quantity`) and `restock`. Fires `ambikly_order_refunded` |
| POST | `/orders/{id}/record-payment` | Manage | Records an off-platform net-terms payment. This is **not** a refund: it releases company credit without marking the order refunded |
| POST | `/orders/{id}/pay` | **Public** | The Pay button on an existing order's pay page. Access needs the order key, the order's signed-in customer, or staff. Rate limited |

### Invoices, packing slips and e-invoices

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/orders/{id}/invoice` | **Public** | The handler checks for the owner, staff or `?token=`, and returns an HTML 403 page otherwise. `?format=pdf` falls back to HTML unless a PDF renderer filter is installed. `?format=xrechnung` downloads an XRechnung 3.0 (UBL 2.1, EN 16931) XML file. It fails with a list of the store settings to fill in when they are missing |
| GET | `/orders/{id}/packing-slip` | **Public** | Same ownership check. Returns 404 when packing slips are turned off for the store |

Both return raw HTML (or XML) and call `exit()`, so their output is not wrapped in the JSON envelope.

### Customers

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/customers` | View | Paginated, default 25 |
| POST | `/customers` | Manage | |
| POST | `/customers/bulk` | Manage | Bulk actions on selected customers |
| GET | `/customers/filter-fields` | View | What the Customers list can be filtered on |
| GET | `/customers/views` | View | The signed-in person's saved customer views |
| PUT | `/customers/views` | View | Body: `{ "views": [ { name, filters: { search, status, rules } } ] }` |
| GET | `/customers/{id}` | View | |
| PUT | `/customers/{id}` | Manage | |
| DELETE | `/customers/{id}` | Manage | Fires `ambikly_customer_deleted` |
| GET | `/customers/{id}/orders` | View | Paginated, default and maximum `per_page` 100 |
| GET | `/customers/{id}/addresses` | View | |
| POST | `/customers/{id}/addresses` | Manage | |
| PUT | `/customers/{id}/addresses/{address_id}` | Manage | |
| DELETE | `/customers/{id}/addresses/{address_id}` | Manage | |
| GET | `/customers/{id}/notes` | View | Private staff notes |
| POST | `/customers/{id}/notes` | Manage | |
| DELETE | `/customers/{id}/notes/{note}` | Manage | |

### B2B companies

These routes back the <span class="screen-path">Ambikly → Companies</span> admin screen. The `/companies/me*` routes back company self-service on the storefront. See [B2B companies & Net Terms](/b2b-companies).

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/companies` | View | Paginated, default 25 |
| POST | `/companies` | Manage | |
| GET | `/companies/{id}` | View | |
| PUT | `/companies/{id}` | Manage | Credit limit, payment terms, `price_tier_discount` |
| DELETE | `/companies/{id}` | Manage | |
| GET | `/companies/{id}/orders` | View | |
| GET | `/companies/{id}/buyers` | View | |
| POST | `/companies/{id}/buyers` | Manage | Invites a buyer login |
| DELETE | `/companies/{id}/buyers/{buyer_id}` | Manage | |
| GET | `/companies/me` | Logged in | Self-service: the company the current user owns |
| GET | `/companies/me/buyers` | Logged in | |
| POST | `/companies/me/buyers` | Logged in | A company owner invites their own buyer |
| DELETE | `/companies/me/buyers/{buyer_id}` | Logged in | |

### Cart

Every cart route is public, because a guest shopper has no WordPress account. The cart comes from the session, not from a parameter.

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/cart` | **Public** | Items, coupons and totals |
| POST | `/cart/items` | **Public** | Body: `product_id`, `quantity`, optional `variation_id` |
| PUT | `/cart/items/{line_key}` | **Public** | `line_key` is a 32-character hex line identifier |
| DELETE | `/cart/items/{line_key}` | **Public** | |
| POST | `/cart/clear` | **Public** | |
| POST | `/cart/coupons` | **Public** | Body: `{ "code": "SAVE10" }`. Failed attempts are throttled |
| DELETE | `/cart/coupons/{code}` | **Public** | |
| POST | `/cart/shipping` | **Public** | Sets the shipping address and chosen method |
| POST | `/cart/billing` | **Public** | Sets the billing address |
| POST | `/cart/payment-method` | **Public** | Sets the chosen payment method, so totals that depend on it update |

### Checkout

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/checkout` | **Public** | Places the order. Fires `ambikly_order_created`, then `ambikly_checkout_completed`. Rate limited per network (`429 rate_limited`) |
| GET | `/checkout/options` | **Public** | The gateways available for this cart and caller, filtered through `isAvailable($context)` |
| POST | `/checkout/shipping` | **Public** | Shipping rates for an address |
| POST | `/checkout/vat` | **Public** | Checks an EU VAT ID and reprices before the order is placed. Throttled to 30 checks per 10 minutes per IP |

### Express pay

The express buttons on the product page, cart, mini cart and checkout call these routes: Apple Pay, Google Pay and Link through Stripe, and PayPal, Pay Later and Venmo through PayPal. See [Stripe](/payments-stripe) and [PayPal](/payments-paypal).

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/express/stripe/quote` | **Public** | The lines, shipping rates and total for a product or the cart, for the address the wallet chose. Writes nothing |
| POST | `/express/stripe/pay` | **Public** | Places the order and charges the wallet, through the same checks as checkout |
| POST | `/express/stripe/complete` | **Public** | Finishes the payment after a 3-D Secure step in the browser |
| POST | `/express/paypal/quote` | **Public** | Whether a product or the cart can be paid with the buttons. Writes nothing and asks PayPal nothing |
| POST | `/express/paypal/order` | **Public** | A press of a button. Creates the PayPal order and gives the browser the ticket the next two routes ask with. Throttled per network (`ambikly_paypal_express_orders_per_10_minutes`, 30 by default) |
| POST | `/express/paypal/shipping` | **Public** | The buyer picked an address or a delivery option in PayPal's window. The PayPal order is priced for it |
| POST | `/express/paypal/capture` | **Public** | The buyer approved. Places the order and captures the payment |

### Customer account

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/orders/lookup` | **Public** | Guest order lookup by order number and email. Rate limited per IP |
| POST | `/account/orders/{id}/reorder` | Order owner | Puts an order's items back in the cart. Allowed for the owner, or with a valid signed link |
| POST | `/account/addresses` | Logged in | Adds an address to the caller's address book |
| POST | `/account/addresses/{id}` | Address owner | Updates one of the caller's own addresses |
| DELETE | `/account/addresses/{id}` | Address owner | |
| POST | `/account/addresses/{id}/default` | Address owner | Makes it the default |
| POST | `/account/profile` | Logged in | Name and contact details |
| POST | `/account/password` | Logged in | Throttled to 10 attempts per 15 minutes |

### Coupons

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/coupons` | View | Paginated, default 25 |
| POST | `/coupons` | Manage | A 100% discount also needs **Finance** |
| GET | `/coupons/{id}` | View | |
| PUT | `/coupons/{id}` | Manage | Same 100% rule |
| DELETE | `/coupons/{id}` | Manage | |
| POST | `/coupons/{id}/duplicate` | Manage | |
| POST | `/coupons/bulk` | Manage | Bulk actions on selected coupons |

### Reviews

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/reviews` | View | Admin moderation list. Paginated, default 25, maximum 100. `status`, `product_id`, `search` |
| POST | `/reviews` | **Public** | Shopper submission. Auto-approval is decided by `ambikly_review_auto_approve`. Fires `ambikly_review_submitted`. One submission per minute per IP and email |
| PUT | `/reviews/{id}` | Manage | Status (approve, hold, spam, trash), edits and the store's public reply |
| DELETE | `/reviews/{id}` | Manage | |
| POST | `/reviews/bulk` | Manage | Body: `{ "ids": [...], "action": "approve" }` |
| GET | `/products/{id}/reviews` | **Public** | The approved reviews for one product |
| GET | `/products/{id}/reviews/summary` | **Public** | Average rating and per-star counts |

### Shipping

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/shipping/zones` | View | Returns every zone, unpaginated |
| POST | `/shipping/zones` | Manage | |
| PUT | `/shipping/zones/{id}` | Manage | |
| DELETE | `/shipping/zones/{id}` | Manage | |
| GET | `/shipping/zones/{id}/methods` | View | |
| POST | `/shipping/zones/{id}/methods` | Manage | |
| PUT | `/shipping/methods/{id}` | Manage | |
| DELETE | `/shipping/methods/{id}` | Manage | |
| GET | `/shipping/classes` | View | |
| POST, PUT, DELETE | `/shipping/classes` | Manage | Create, update and delete shipping classes |
| GET | `/shipping/packaging` | View | The store's box sizes for packaging |
| PUT | `/shipping/packaging` | Manage | |
| GET | `/shipping/pickup-locations` | View | The pickup locations, each with its address, hours, instructions and on/off switch |
| PUT | `/shipping/pickup-locations` | Manage | Saves the whole list at once |
| POST | `/shipping/quote` | Manage | Rates for a staff-made order |

### Tax

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/tax/rates` | View | Every rate, unpaginated |
| POST | `/tax/rates` | Manage | |
| PUT | `/tax/rates/{id}` | Manage | |
| DELETE | `/tax/rates/{id}` | Manage | |

### Payments

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/payments/gateways` | Admin | All registered gateways with their settings |
| POST | `/payments/gateways/{id}` | Admin | `{id}` matches `[a-z0-9_-]+`. Credentials are stored under a `credentials` sub-array. The title and description saved here are what checkout shows |
| POST | `/payments/gateways/paypal/recurring-check` | Admin | Checks whether the PayPal account can store payment methods for renewals |
| GET | `/payments/test-mode` | Admin | Store test mode: `enabled`, and each switched-on gateway with `ready` and the `reason` it is hidden at checkout while test mode is on |
| POST | `/payments/test-mode` | Admin | Body: `{ "enabled": true }`. Fires `ambikly_test_mode_changed` and returns the same state |
| POST | `/payments/stripe/domain` | Admin | Registers this site's domain with Stripe for Apple Pay and Google Pay, and says where it stands |

### Gateway callbacks

The payment provider or the returning browser calls these routes, not you. All of them are public by necessity. The gateway verifies the caller inside the handler, and a return address never decides an outcome on its own: the gateway asks the provider first.

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/stripe/webhook` | **Public** | Verifies the Stripe signature header inside the handler |
| GET | `/paypal/return` | **Public** | Buyer redirect target after approving a PayPal payment |
| POST | `/paypal/webhook` | **Public** | PayPal webhook notifications, verified with PayPal |
| GET, POST | `/gateways/{gateway}/return` | **Public** | Shared return address for the hosted gateways: Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz in the free core, plus Pro's Square, Authorize.Net, Paddle and Airwallex |
| GET, POST | `/gateways/{gateway}/webhook` | **Public** | Shared webhook and callback address for the same gateways |
| GET | `/gateways/{gateway}/start` | **Public** | Hands the buyer to the provider, through a form that must be posted or the provider's script |

`{gateway}` matches `[a-z0-9_]+`, for example `mollie`, `razorpay`, `paystack`, `mercado_pago`, `flutterwave` or `sslcommerz`. See [Payment gateway API](/developers/payment-gateways).

### Downloads and file storage

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/downloads/{token}` | **Public** | `{token}` is 32 to 64 hex characters and is the access control. Applies `ambikly_download_file_url`, then fires `ambikly_download_served` |
| GET | `/orders/{id}/downloads` | View | The downloads granted by one order |
| GET | `/customers/{id}/downloads` | View | |
| GET | `/account/downloads` | Logged in | The current user's own downloads |
| GET | `/file-storage` | Admin | Where downloadable files are kept (local or an S3-compatible bucket). The secret key is never returned |
| PUT | `/file-storage` | Admin | |

### Reports

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/reports/summary` | View | Dashboard headline totals. `from`/`to` or a `range` preset |
| GET | `/reports/sales-by-day` | View | Dashboard time series |
| GET | `/reports/top-products` | View | |
| GET | `/reports/status-breakdown` | View | Order counts per status |
| GET | `/reports/dashboard` | View | The Dashboard activity feed and, for a store not yet set up, the getting-started checklist |
| POST | `/reports/dashboard/setup` | Manage | Body: `{ "dismissed": true }` closes the checklist for the whole store |
| GET | `/reports/context` | View | Context the Reports screen loads first |
| GET | `/reports/overview` | View | |
| GET | `/reports/year-over-year` | View | |
| GET | `/reports/orders` | View | |
| GET | `/reports/revenue` | View | |
| GET | `/reports/refunds` | View | |
| GET | `/reports/products` | View | `view` (`products`, `unsold`, ...), `sort`, `order` |
| GET | `/reports/compare-products` | View | Side-by-side figures for selected products |
| GET | `/reports/customers` | View | |
| GET | `/reports/coupons` | View | |
| GET | `/reports/payment-methods` | View | |
| GET | `/reports/locations` | View | |
| GET | `/reports/sources` | View | Order sources (the attribution recorded at checkout) |
| GET | `/reports/taxes` | View | |
| GET | `/reports/taxes/oss` | View | The rows of an EU OSS VAT return |

The Reports-screen routes take `range` (a preset, or `custom` with `from`/`to` as `YYYY-MM-DD`), `compare` (`previous`, `year` or `none`), `grain` (`auto`, `day`, `week` or `month`) and `currency`. An unknown value is a 400 rather than a silent default.

### Team and roles

These routes back Settings → Team & Roles. They give store roles to **existing** WordPress users only. They never create an account or send an email.

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/team` | Admin | Everyone with store access |
| POST | `/team` | Admin | Body: `email`, `role` (`store_manager`, `support_agent` or `custom:{slug}`), optional `finance` |
| POST | `/team/{id}` | Admin | Changes `role` or `finance` |
| DELETE | `/team/{id}` | Admin | Takes away the store roles and finance access, and leaves the person's other WordPress roles alone |
| GET | `/team/roles` | Admin | The areas, and the custom roles with how many people hold each |
| POST | `/team/roles` | Admin | Creates a custom role. Body: `name`, `description`, `access: { area: "view" or "manage" }` |
| POST | `/team/roles/{slug}` | Admin | Updates a custom role |
| DELETE | `/team/roles/{slug}` | Admin | |

The areas are `orders`, `products`, `customers`, `coupons`, `reports` (view only), `finance` (manage only), `settings` and `addons`. Administrators are listed but cannot be changed here, and nobody can change their own access.

### Jobs

These routes show the state of the durable job queue.

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/jobs/status` | View | `{ pending, running, failed }` counts |
| GET | `/jobs/failed` | View | The most recent 200 exhausted jobs, newest first |
| POST | `/jobs/{id}/retry` | Manage | Resets `attempts` to 0 and requeues. Only works on a `failed` job |

### Settings

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/settings` | Admin | Every settings group |
| POST | `/settings` | Admin | |
| GET | `/settings/{group}` | Admin | `{group}` matches `[a-zA-Z0-9_-]+`. A custom role with the settings area may read and save the store, shipping, tax, invoice and storefront groups |
| POST | `/settings/{group}` | Admin | |
| GET | `/settings/ai-agents/status` | View | What the site can offer an AI agent. See [AI agents and MCP](/developers/ai-agents) |
| GET | `/permalinks` | Admin | The product, category, tag and brand bases, with an example address for each |
| POST | `/permalinks` | Admin | Body: `{ "bases": { product, category, tag, brand } }`. Checked for clashes before saving. Links under an old base redirect (301) to the new one |

### Setup wizard

These five routes are registered from one loop, one per wizard step.

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/setup/store` | Admin | Store name, address, currency |
| POST | `/setup/payments` | Admin | Payment methods |
| POST | `/setup/shipping` | Admin | |
| POST | `/setup/tax` | Admin | |
| POST | `/setup/pages` | Admin | Creates the store pages |

### Email templates

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/email-templates` | Admin | The editable store emails |
| POST | `/email-templates` | Admin | Saves the subject and content per event and audience |
| POST | `/email-templates/test` | Admin | Sends a test message |

### Import, export and migration

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/export/products` | Admin | Streams CSV. `status`, `type`, `ids` (comma-separated) |
| GET | `/export/orders` | Admin | Streams CSV. `status`, `from`, `to` |
| GET | `/export/customers` | Admin | Streams CSV |
| POST | `/import/products` | Admin | CSV upload |
| GET | `/import/products/template` | Admin | A blank CSV with the expected header row |
| POST | `/import/sample-products` | Admin | Adds the sample catalog |
| GET | `/import/demo` | Admin | What the demo store import has made on this site |
| POST | `/import/demo` | Admin | Imports the demo store. `home: true` makes its Home page the front page. `409 ambikly_demo_busy` while another import or removal runs |
| POST | `/import/demo/remove` | Admin | Removes only what the demo import made. A POST rather than a DELETE, which some hosts' firewalls refuse |
| GET | `/tools/protect-downloads` | Admin | Lists the files of older digital products that still sit in the public uploads folder |
| POST | `/tools/protect-downloads/move` | Admin | Moves one batch into the protected folder and updates every reference. `batch` 1 to 50 |
| GET | `/migration/sources` | Admin | What can be migrated from this site (WooCommerce, Easy Digital Downloads) |
| POST | `/migration/{source}/batch` | Admin | Runs one batch of a migration step |

### Webhooks

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/webhooks` | View | Secrets are masked except the last four characters |
| POST | `/webhooks` | Admin | Returns the real secret **once** |
| GET | `/webhooks/events` | View | The event catalog, flat and grouped |
| GET | `/webhooks/{id}` | View | |
| PUT | `/webhooks/{id}` | Admin | A `secret` in the body is discarded, so secrets cannot be rotated in place |
| DELETE | `/webhooks/{id}` | Admin | Also deletes that webhook's delivery log |
| POST | `/webhooks/{id}/activate` | Admin | |
| POST | `/webhooks/{id}/deactivate` | Admin | |
| POST | `/webhooks/{id}/test` | Admin | Sends synchronously and reports the real outcome. Body: optional `event` |
| GET | `/webhooks/{id}/deliveries` | View | The most recent 200 attempts |

See [Webhooks](/developers/webhooks) for the events and the payload.

### System and audit log

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/system/status` | Admin | Environment, versions and table checks |
| GET | `/system/template-overrides` | Admin | The theme's copies of Ambikly templates, with outdated and unknown copies flagged. `?fresh=1` skips the cache. See [Template overrides](/developers/templates) |
| GET | `/audit-log` | Admin | Who did what. Paginated, default 50, maximum 200 |
| GET | `/audit-log/actions` | Admin | The action names that appear in the log |
| POST | `/blocks/collection-preview` | `edit_posts` | Which product ids a Product Collection block shows for its query, for the block editor's preview. Body: `query` |

The audit log has no create, update or delete route. Rows are written only by the operation being recorded, and removed only by the retention sweep.

---

## Ambikly Pro routes: `ambikly-pro/v1`

Pro routes exist only while Ambikly Pro 1.2.5 is active (it requires Ambikly 1.2.5 or newer). An add-on's routes register only when that add-on is enabled **and** the license is valid. An expired license stops every add-on's routes from registering but keeps their settings.

### Add-ons and license

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/addons` | View | All 42 add-ons with metadata, settings and settings schema. Secrets are masked |
| GET | `/addons/{slug}` | View | |
| POST | `/addons/{slug}/enable` | Manage | Returns `license_required` (403) without a valid license |
| POST | `/addons/{slug}/disable` | Manage | |
| POST | `/addons/{slug}/settings` | Manage | The response carries an `adjusted` key naming any value that was clamped |
| GET | `/license` | Admin | The stored key and cached status |
| POST | `/license` | Admin | Saves the key |
| POST | `/license/activate` | Admin | Activates the key with the store: its License Pro API first, then EDD Software Licensing when the store does not have it. The one that answered is remembered |
| POST | `/license/deactivate` | Admin | Clears the cached details. The stored key stays in place |
| POST | `/license/check` | Admin | Revalidates now instead of waiting for the daily check |

### Add-on routes

#### Abandoned Cart: [/addons/abandoned-cart](/addons/abandoned-cart)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/admin/abandoned-carts` | View | |
| GET | `/admin/abandoned-carts/stats` | View | Recovery figures |

#### Advanced Reports: [/addons/advanced-reports](/addons/advanced-reports)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/reports/cohort` | View | |
| GET | `/reports/rfm` | View | |
| GET | `/reports/top-customers` | View | |
| GET | `/reports/export` | View | |

#### Advanced Shipping: [/addons/advanced-shipping](/addons/advanced-shipping)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET, POST, DELETE | `/shipping-rules` | Manage | One registration serves all three methods |

#### Advanced Variations: [/addons/advanced-variations](/addons/advanced-variations)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/variation-swatches` | **Public** | The storefront draws swatches from this |
| POST | `/variation-swatches` | Manage | |
| GET | `/variation-swatches/terms` | Manage | Terms available for swatches |

#### Affiliate: [/addons/affiliate](/addons/affiliate)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/affiliate/dashboard` | Logged in | The caller's own affiliate figures |
| POST | `/affiliate/register` | Logged in | |
| POST | `/affiliate/mark-paid` | Finance | |
| POST | `/affiliate/{id}` | Finance | Updates one affiliate |
| GET | `/affiliates` | Finance | |
| GET | `/affiliates/{id}` | Finance | |
| POST | `/affiliates/{id}/payout` | Finance | |

#### AI Descriptions: [/addons/ai-descriptions](/addons/ai-descriptions)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/ai/describe` | Manage | |

#### AI Recommendations: [/addons/ai-recommendations](/addons/ai-recommendations)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/recommendations` | **Public** | The storefront recommendation strip |
| POST | `/recommendations/rebuild` | Manage | Rebuilds the similarity index |
| GET | `/recommendations/status` | Manage | |

#### AJAX Filters: [/addons/ajax-filters](/addons/ajax-filters)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/filtered-products` | **Public** | Backs the storefront filter widget |

#### Bundles: [/addons/bundles](/addons/bundles)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/products/{id}/bundle-items` | View | |
| PUT, POST | `/products/{id}/bundle-items` | Manage | Replaces the bundle contents |
| DELETE | `/products/{id}/bundle-items` | Manage | |

#### Checkout Field Editor: [/addons/checkout-field-editor](/addons/checkout-field-editor)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/checkout-fields` | View | |
| POST | `/checkout-fields` | Manage | Saves the field schema. Checkout reads it through the `ambikly_checkout_fields` and `ambikly_checkout_core_fields` filters |

#### Compare: [/addons/compare](/addons/compare)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/compare` | **Public** | Side-by-side product data |

#### CRM Sync: [/addons/crm-sync](/addons/crm-sync)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/crm-sync/status` | View | Sync counts per status. No keys |
| GET | `/crm-sync/log` | View | |
| POST | `/crm-sync/log/{id}/retry` | Manage | |
| POST | `/crm-sync/log/retry-failed` | Manage | |

#### Download Analytics: [/addons/download-analytics](/addons/download-analytics)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/download-analytics` | View | |

#### Dynamic Pricing: [/addons/dynamic-pricing](/addons/dynamic-pricing)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/pricing-rules` | View | |
| POST | `/pricing-rules` | Manage | |
| GET | `/pricing-rules/meta` | View | The condition and discount-type vocabulary for the rule builder |
| GET | `/pricing-rules/{id}` | View | |
| PUT | `/pricing-rules/{id}` | Manage | |
| DELETE | `/pricing-rules/{id}` | Manage | |
| POST | `/pricing-rules/{id}/activate` | Manage | |
| POST | `/pricing-rules/{id}/deactivate` | Manage | |

#### Flash Sales: [/addons/flash-sales](/addons/flash-sales)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET, POST, DELETE | `/flash-sales` | Manage | Per-product sale windows |
| GET, POST, DELETE | `/flash-sales/campaigns` | Manage | Campaigns covering many products |

#### Gift Cards: [/addons/gift-cards](/addons/gift-cards)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/cart/gift-cards` | **Public** | Redeems a code against the current cart |
| DELETE | `/cart/gift-cards/{code}` | **Public** | `{code}` matches `[A-Z0-9-]+` |
| POST | `/gift-cards/lookup` | **Public** | Balance check by code. See the note below |
| GET | `/gift-cards` | View | |
| POST | `/gift-cards` | Finance | Issues a card |
| GET | `/gift-cards/{id}` | View | |
| POST | `/gift-cards/{id}/adjust` | Finance | Credits or debits a balance |
| POST | `/gift-cards/{id}/cancel` | Manage | |
| POST | `/gift-cards/bulk` | Manage | Bulk actions |

#### Integrations: [/addons/integrations](/addons/integrations)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/integrations/status` | View | Which connected services are set up |
| GET | `/integrations/targets` | View | What a product can be linked to |
| GET | `/integrations/crm/{kind}` | View | `{kind}` is `tags` or `lists` |
| GET | `/integrations/products/{id}` | View | A product's integration links |
| POST | `/integrations/products/{id}` | Manage | |
| GET | `/integrations/log` | View | |
| POST | `/integrations/log/{id}/retry` | Manage | |
| POST | `/integrations/orders/{id}/grant` | Manage | Grants a paid order's access again (`409` for an unpaid order) |

#### License Pro: [/addons/license-pro](/addons/license-pro)

This add-on turns your store into a license server, so its activation and update routes have to be public. Software running on your customers' sites calls them.

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/licenses/activate` | **Public** | Called by a customer's installation |
| POST | `/licenses/deactivate` | **Public** | |
| POST | `/licenses/check` | **Public** | |
| GET | `/updates/{slug}` | **Public** | The update manifest for a licensed product |
| GET | `/updates/{slug}/download` | **Public** | The package. Checked against the license inside the handler |
| POST | `/account/licenses/{id}/sites/{activation}/deactivate` | Logged in | A customer frees one of their own sites |
| GET | `/admin/licenses` | View | |
| GET | `/admin/licenses/{id}` | View | |
| POST | `/admin/licenses/{id}` | Manage | Updates a license |
| POST | `/admin/licenses/{id}/revoke` | Manage | |
| POST | `/admin/licenses/{id}/reinstate` | Manage | |
| POST | `/admin/licenses/{id}/clear-activations` | Manage | |
| POST | `/admin/licenses/{id}/regenerate` | Manage | Issues a new key |
| POST | `/admin/licenses/{id}/activations/{activation}/deactivate` | Manage | |
| POST | `/admin/licenses/bulk` | Manage | |
| GET | `/reports/licenses` | View | |

#### Live Shipping Rates & Labels: [/addons/shippo](/addons/shippo)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/shippo/orders/{id}/rates` | Manage | Rates for the order's address. Optional `parcels` (up to 10, each with a length, width, height and weight above zero, and optionally `items`, a list of `{id, quantity}` order lines it holds; then every unit must be in exactly one parcel), else the order's default parcel. Rates are kept for 30 minutes, and a purchase names one of them |
| POST | `/shippo/orders/{id}/labels` | Manage | Body: `rate_id` from the last rates answer. Buys the label, or one label per parcel. `409` when the rate has expired or the order is being updated elsewhere |
| POST | `/shippo/orders/{id}/labels/{label}/void` | Manage | Voids one label, with the provider and in the mode it was bought in. `409` once the carrier has the parcel |
| POST | `/shippo/test` | Manage | The **Test connection** button. Body: `mode`, and the token typed for it. Checks the token with Shippo and lists the active carriers. Nothing is saved, quoted or bought |
| POST | `/shippo/webhook/{secret}` | **Public** | Shippo's `track_updated` events. `{secret}` is 32 letters and digits, made when the add-on is first switched on. Rate limited to 120 calls a minute per address |

These routes answer `400 shippo_not_configured` (rates and labels) until there is a Shippo API token for the add-on's mode.

#### Loyalty Points: [/addons/loyalty-points](/addons/loyalty-points)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/cart/loyalty` | Logged in | Redeems points against the cart |
| DELETE | `/cart/loyalty` | Logged in | |
| GET | `/loyalty/balance` | Logged in | |
| GET | `/loyalty/history` | Logged in | |
| POST | `/loyalty/adjust` | Finance | Staff credit or debit |

#### Multi-Currency: [/addons/multi-currency](/addons/multi-currency)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/multi-currency/currencies` | View | The enabled currencies and their rates |
| POST | `/multi-currency/currencies` | Manage | |
| POST | `/multi-currency/rates/update` | Manage | Fetches exchange rates now |
| GET | `/multi-currency/report` | View | Sales per currency |
| GET | `/multi-currency/products/{id}` | View | A product's fixed prices per currency |
| POST | `/multi-currency/products/{id}` | Manage | |

#### Multi-Vendor: [/addons/multi-vendor](/addons/multi-vendor)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/vendors/me` | Logged in | |
| POST | `/vendors/signup` | Logged in | |
| GET | `/vendors` | View | |
| POST | `/vendors/{id}` | Logged in | Any signed-in user passes the route check. The handler narrows which fields a non-staff caller may change |
| POST | `/vendors/{id}/approve` | Manage | |
| POST | `/vendors/{id}/reject` | Manage | |
| POST | `/vendors/{id}/suspend` | Manage | |
| POST | `/vendors/{id}/mark-paid` | Finance | |
| POST | `/products/{id}/vendor` | Manage | Which vendor a product belongs to is a store decision |

#### Order Bumps: [/addons/order-bumps](/addons/order-bumps)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/order-bumps` | View | |
| POST | `/order-bumps` | Manage | |
| GET | `/order-bumps/{id}` | View | |
| PUT | `/order-bumps/{id}` | Manage | |
| DELETE | `/order-bumps/{id}` | Manage | |
| GET | `/checkout/order-bumps` | **Public** | The bumps eligible for the current cart |
| POST | `/checkout/order-bumps/{id}/accept` | **Public** | |
| DELETE | `/checkout/order-bumps/{id}/decline` | **Public** | |

#### PDF Stamping: [/addons/pdf-stamping](/addons/pdf-stamping)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/pdf-stamping/failures` | Manage | Files that could not be stamped |
| DELETE | `/pdf-stamping/failures` | Manage | Clears the list |
| POST | `/pdf-stamping/failures/{key}/retry` | Manage | |

#### Popup Campaigns: [/addons/popup-campaigns](/addons/popup-campaigns)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/popup-leads` | **Public** | Lead capture from the storefront popup |
| GET | `/popup-leads` | Manage | |
| GET | `/popup-leads/export` | Manage | CSV |
| DELETE | `/popup-leads/{id}` | Manage | |
| POST | `/popup-leads/bulk-delete` | Manage | |

#### Post-Purchase Upsells: [/addons/post-purchase-upsells](/addons/post-purchase-upsells)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/upsell-offers` | View | |
| POST | `/upsell-offers` | Manage | |
| GET | `/upsell-offers/{id}` | View | |
| PUT | `/upsell-offers/{id}` | Manage | |
| DELETE | `/upsell-offers/{id}` | Manage | |
| POST | `/upsell/accept` | **Public** | Charges the stored payment method through `chargeAdditional()` |
| POST | `/upsell/decline` | **Public** | |

#### Product Badges: [/addons/product-badges](/addons/product-badges)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/badges` | **Public** | |

#### Quick View: [/addons/quick-view](/addons/quick-view)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/quick-view/{id}` | **Public** | A product summary for the modal |

#### Recently Viewed: [/addons/recently-viewed](/addons/recently-viewed)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/recently-viewed` | **Public** | The cards for the products a shopper has viewed |

#### Shipment Tracking: [/addons/shipment-tracking](/addons/shipment-tracking)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/shipments` | Logged in | See the note below |
| POST | `/shipments` | Manage | Refuses an `order_id` that does not exist, and removes duplicate carrier and tracking number pairs |
| DELETE | `/shipments/{id}` | Manage | Reverts the order to unshipped only when no shipments remain |

::: warning `GET /ambikly-pro/v1/shipments` admits any signed-in user
The permission callback is just `is_user_logged_in()`. The real check is inside the handler: a caller without `ambikly_view_store` is resolved to their own `ambikly_customers.id` and gets a 403 for anyone else's order. If you audit permission callbacks statically, this route looks more open than it behaves.
:::

#### Size Chart: [/addons/size-chart](/addons/size-chart)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/size-chart` | **Public** | |

#### Smart Search: [/addons/smart-search](/addons/smart-search)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/smart-search` | **Public** | Typeahead search results |

#### Store Credit: [/addons/store-credit](/addons/store-credit)

| Method | Route | Permission | Notes |
|---|---|---|---|
| POST | `/cart/store-credit` | Logged in | Applies credit to the cart |
| DELETE | `/cart/store-credit` | Logged in | |
| GET | `/store-credit` | Logged in | The caller's own balance |
| POST | `/store-credit/adjust` | Finance | Staff credit or debit |

#### Subscriptions: [/addons/subscriptions](/addons/subscriptions)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/subscriptions` | View | Staff list |
| GET | `/subscriptions/{id}` | View **or** owner | A customer may read their own subscription |
| POST | `/subscriptions/{id}/payment-method` | Manage **or** owner | Returns a Stripe page on which to enter a new card |
| POST | `/subscriptions/{id}/pay` | Manage **or** owner | Returns a Stripe page on which to pay a past-due renewal |
| POST | `/subscriptions/{id}/paypal` | Manage **or** owner | Returns PayPal's page on which to approve an account for the renewals |
| POST | `/subscriptions/{id}/plans` | Manage **or** owner | The plans this subscription can move to, each with its price today |
| POST | `/subscriptions/{id}/switch` | Manage **or** owner | Switches plan |
| POST | `/subscriptions/{id}/skip` | Manage **or** owner | Skips the next renewal |
| POST | `/subscriptions/{id}/next-date` | Manage **or** owner | Moves the next renewal date |
| POST | `/subscriptions/{id}/cancel` | Manage **or** owner | A read-only Support Agent cannot act for a customer |
| POST | `/subscriptions/{id}/pause` | Manage **or** owner | |
| POST | `/subscriptions/{id}/resume` | Manage **or** owner | |
| GET | `/subscriptions/{id}/pay-remaining` | View **or** owner | What paying off the remaining installments would cost |
| POST | `/subscriptions/{id}/pay-remaining` | Manage **or** owner | |
| POST | `/subscriptions/{id}/amount` | Finance | Changes the recurring amount |
| POST | `/subscriptions/{id}/pay-link` | Manage | Sends the customer a payment link |
| POST | `/subscriptions/{id}/start` | Manage | Starts renewing a subscription that is on hold. Starting charges nothing |
| POST | `/subscriptions/{id}/charge` | Manage | Staff only, never the owner |
| GET | `/reports/subscriptions` | View | |

Ownership is matched on the subscription's `user_id` against `get_current_user_id()`. A logged-out caller (user ID 0) never matches.

#### Wishlist: [/addons/wishlist](/addons/wishlist)

| Method | Route | Permission | Notes |
|---|---|---|---|
| GET | `/wishlist` | **Public** | Guest wishlists are found by session key |
| POST | `/wishlist/items` | **Public** | |
| DELETE | `/wishlist/items/{id}` | **Public** | |
| POST | `/wishlist/add-all` | **Public** | Adds every wishlist item to the cart |
| POST, DELETE | `/wishlist/share` | Logged in | Creates or removes the share link |
| GET | `/wishlist/shared/{token}` | **Public** | A shared wishlist, read-only |

#### Add-ons with no REST routes

Seven add-ons register no routes of their own. They hook the storefront, the admin or checkout instead, and reuse the core routes where they need an API.

| Add-on | How it works instead |
|---|---|
| [One-Page Checkout](/addons/one-page-checkout) | Shows the core cart and checkout on one page, calling `/cart` and `/checkout` |
| [Social Login](/addons/social-login) | OAuth redirects, not REST |
| [Sticky Add to Cart](/addons/sticky-add-to-cart) | Front end only. Posts to `/cart/items` |
| Square, Authorize.Net, Paddle, Airwallex gateways | Payment gateways that use the free core's `/gateways/{gateway}/return`, `/webhook` and `/start` routes |

---

## Publicly accessible routes

Every route below has a permission callback of `public_permission()` or `__return_true`. That means **no authentication and no capability check happens before the handler runs**. Most are public by design, because a guest shopper has no account, and several do their own access control inside the handler. Review this list when you audit the site or put a WAF or API gateway in front of WordPress.

### `ambikly/v1`

| Method | Route | Why it is public | Access control inside the handler |
|---|---|---|---|
| GET | `/cart` | Guest shopping | Scoped to the session |
| POST | `/cart/items` | Guest shopping | Scoped to the session |
| PUT | `/cart/items/{line_key}` | Guest shopping | Scoped to the session |
| DELETE | `/cart/items/{line_key}` | Guest shopping | Scoped to the session |
| POST | `/cart/clear` | Guest shopping | Scoped to the session |
| POST | `/cart/coupons` | Guest shopping | Coupon rules, and failed attempts are throttled |
| DELETE | `/cart/coupons/{code}` | Guest shopping | Scoped to the session |
| POST | `/cart/shipping` | Guest shopping | Scoped to the session |
| POST | `/cart/billing` | Guest shopping | Scoped to the session |
| POST | `/cart/payment-method` | Guest shopping | Scoped to the session |
| POST | `/checkout` | Guest checkout | Stock, coupon and payment validation, plus a per-network rate limit |
| GET | `/checkout/options` | Guest checkout | Gateway `isAvailable($context)` |
| POST | `/checkout/shipping` | Guest checkout | None needed, because it only quotes rates |
| POST | `/checkout/vat` | Guest checkout | Throttled per IP |
| POST | `/orders/lookup` | Guest order lookup | Order number and email must match, and requests are rate limited |
| POST | `/orders/{id}/pay` | Paying from an emailed link | Order key, the owner or staff, plus rate limits |
| POST | `/reviews` | Shopper submission | Auto-approval rule, throttle, IP recorded |
| GET | `/products/{id}/reviews` | Storefront display | Approved reviews only |
| GET | `/products/{id}/reviews/summary` | Storefront display | Approved reviews only |
| GET | `/tags` | Storefront filtering | None |
| GET | `/brands` | Storefront filtering | None |
| GET | `/products/{id}/terms` | Storefront display | None |
| GET | `/orders/{id}/invoice` | Emailed link | Owner, staff or `?token=` check, then an HTML 403 |
| GET | `/orders/{id}/packing-slip` | Printable link | Owner, staff or `?token=` check, then an HTML 403 |
| GET | `/downloads/{token}` | Emailed link | The 32 to 64 character token is the credential. Limits and expiry are enforced |
| POST | `/stripe/webhook` | Called by Stripe | Stripe signature verification |
| GET | `/paypal/return` | Buyer redirect | PayPal order lookup |
| POST | `/paypal/webhook` | Called by PayPal | PayPal verification |
| GET, POST | `/gateways/{gateway}/return` | Buyer redirect | Order ID and key must match, and the gateway asks the provider before anything changes |
| GET, POST | `/gateways/{gateway}/webhook` | Called by the provider | The gateway's own verification |
| GET | `/gateways/{gateway}/start` | Buyer handoff | Order ID and order key must match |
| POST | `/stock-alerts` | Shopper sign-up | Honeypot, rate limits per IP and per address. A guest confirms by email before any alert is sent |
| POST | `/express/stripe/quote` | Guest express pay | None needed, because it only quotes |
| POST | `/express/stripe/pay` | Guest express pay | The same stock, coupon and payment checks as `/checkout` |
| POST | `/express/stripe/complete` | Guest express pay | Order ID and order key must match |
| POST | `/express/paypal/quote` | Guest express pay | None needed, because it only quotes |
| POST | `/express/paypal/order` | Guest express pay | Per-network limit on new PayPal orders |
| POST | `/express/paypal/shipping` | Guest express pay | The ticket `/express/paypal/order` gave this browser must match |
| POST | `/express/paypal/capture` | Guest express pay | The same ticket, plus a per-network rate limit |

`POST /account/orders/{id}/reorder` and the `/account/addresses/{id}` routes are not in this list. Their permission callbacks check ownership before the handler runs.

### `ambikly-pro/v1`

Each of these registers only while its add-on is enabled and the license is valid.

| Method | Route | Add-on |
|---|---|---|
| POST | `/cart/gift-cards` | Gift Cards |
| DELETE | `/cart/gift-cards/{code}` | Gift Cards |
| POST | `/gift-cards/lookup` | Gift Cards |
| GET | `/variation-swatches` | Advanced Variations |
| GET | `/recommendations` | AI Recommendations |
| GET | `/filtered-products` | AJAX Filters |
| GET | `/compare` | Compare |
| GET | `/checkout/order-bumps` | Order Bumps |
| POST | `/checkout/order-bumps/{id}/accept` | Order Bumps |
| DELETE | `/checkout/order-bumps/{id}/decline` | Order Bumps |
| POST | `/licenses/activate` | License Pro |
| POST | `/licenses/deactivate` | License Pro |
| POST | `/licenses/check` | License Pro |
| GET | `/updates/{slug}` | License Pro |
| GET | `/updates/{slug}/download` | License Pro |
| POST | `/shippo/webhook/{secret}` | Live Shipping Rates & Labels |
| POST | `/popup-leads` | Popup Campaigns |
| POST | `/upsell/accept` | Post-Purchase Upsells |
| POST | `/upsell/decline` | Post-Purchase Upsells |
| GET | `/badges` | Product Badges |
| GET | `/quick-view/{id}` | Quick View |
| GET | `/recently-viewed` | Recently Viewed |
| GET | `/size-chart` | Size Chart |
| GET | `/smart-search` | Smart Search |
| GET | `/wishlist` | Wishlist |
| POST | `/wishlist/items` | Wishlist |
| DELETE | `/wishlist/items/{id}` | Wishlist |
| POST | `/wishlist/add-all` | Wishlist |
| GET | `/wishlist/shared/{token}` | Wishlist |

### Notes on specific routes

**`POST /gift-cards/lookup`** takes a code and returns its balance with no authentication. The gift card code is the credential, so assume people will try to guess codes and keep them long.

**`GET /downloads/{token}`** is how digital products are delivered. The token is matched against `[a-f0-9]{32,64}`, and download limits and expiry are enforced in the handler. Anyone with the token can download the file, which is how the links in the account Downloads tab and on the order-received page work.

**`POST /shippo/webhook/{secret}`** is called by Shippo, which signs nothing. The 32-character secret in the address is the credential: it is compared in constant time, and a wrong one is a 404. Copy the address from the add-on's settings (the **Update orders from Shippo tracking** help text) into Shippo's webhook settings, and treat it like a password. A tracking update applies once: the same status at the same time again changes nothing.

**`POST /upsell/accept`** charges the payment method already stored against an order. Ownership comes from the order's own state, not from the caller's session.

**`GET /orders/{id}/invoice`** and **`GET /orders/{id}/packing-slip`** accept a `token` query parameter that stands in for being logged in. Both return an HTML error page rather than JSON on failure, so a monitoring check that looks only at the status code sees a correct 403 or 404.

## Next

[AI agents and MCP](/developers/ai-agents) covers the abilities that run these routes for an AI agent. [Hooks & filters](/developers/hooks) covers reacting to what these endpoints do from PHP.
