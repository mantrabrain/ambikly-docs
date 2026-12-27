---
title: FAQ
description: Straight answers to the questions Ambikly store owners and developers actually ask — what works, what does not yet, and where each feature is documented in full.
prev:
  text: System status
  link: /system-status
next:
  text: Changelog
  link: /changelog
---

# FAQ

Short answers, with a link to the page that covers each topic properly. Where a feature is
incomplete or has no admin UI yet, the answer says so rather than describing the intent.

[[toc]]

## Getting started

### Does Ambikly require another eCommerce plugin?

No. Ambikly is a standalone store. It does not require, extend or import from any other commerce
plugin, and it does not use WordPress posts for products — products, orders, customers and
everything else live in their own tables.

See [Introduction](/) and [Installation](/installation).

### What are the requirements?

WordPress 5.4 or newer and PHP 7.4 or newer; Ambikly 1.2.5 is tested with WordPress 7.2 and PHP
7.4 to 8.5. Ambikly Pro 1.2.5 additionally requires the free core at version `1.2.5` or newer and
refuses to load below it. The AI agent abilities need WordPress 6.9 or later.

Your host also needs to let WordPress create tables on activation, and to run WP-Cron — the job
queue ticks once a minute and drives webhook delivery.

See [Installation](/installation) and [Changelog](/changelog).

### Do I have to use the setup wizard?

No, but it is the fastest path: it writes your store settings and creates the five storefront
pages in one pass. Everything it sets can be changed afterwards under
<span class="screen-path">Ambikly → Settings</span>.

See [Setup wizard](/setup-wizard).

### Can I re-run the setup wizard later?

Yes. Open <span class="screen-path">Ambikly → Tools</span> (the wrench icon in the top header) and
click **Open setup wizard** under Get started. Nothing is reset — the wizard starts pre-filled with
your current settings. Every value it writes can also be changed under
<span class="screen-path">Ambikly → Settings</span>.

See [Setup wizard](/setup-wizard) and [Settings reference](/settings).

### Which pages does Ambikly create, and can I move them?

Five: Shop, Cart, Checkout, My Account and Order Received. Each holds one shortcode. You can move
or rename them, but the store records the page slugs it created — change a slug and the links the
storefront builds go stale until the recorded slug is updated to match.

**There is no settings screen for that mapping.** The `ambikly_settings_pages` option is written by
the setup wizard's Pages step and by the defaults seeder, and nowhere else, so re-pointing the store
at a different page means editing the option directly through WP-CLI or `update_option()`.

Ambikly deliberately will not adopt an existing `/shop` or `/cart` page unless that page actually
contains the matching Ambikly shortcode, so a page left behind by another store plugin is never
silently taken over.

See [Store pages](/store-pages).

### Will it work with my theme?

It renders inside your theme's content area like any other page content, and inherits your
theme's typography and colors. Ambikly ships its own storefront stylesheet and loads it only on
pages that render an Ambikly shortcode, block or page-builder widget. Colors, type and corners can
be set under <span class="screen-path">Settings → Storefront appearance</span>.

To change markup, copy the product card, an email, the invoice or the packing slip into
`yourtheme/ambikly/` — see the template question under [Development](#development) below. Elementor,
Bricks, Divi and Beaver Builder get 36 store widgets of their own.

See [Themes & template overrides](/themes) and [Page builders](/page-builders).

### Does Ambikly work on multisite?

It installs per site: each site in the network gets its own set of tables under its own table
prefix, and its own settings, products and orders. There is no network-wide store, no shared
catalog and no network admin screen. The system status report tells you whether the current site
is part of a multisite install.

See [Installation](/installation).

## Selling

### Can I sell grouped or external products?

Not from the admin. **Grouped and external product types have no admin UI** — the editor offers no
tab for them. The CSV importer and the storefront do handle `type=external` and `type=grouped`
values, so products of those types can be created by import or through the REST API and will
render, but you cannot create or edit them on the product screen.

See [Products](/products) and [Import & export (CSV)](/import-export).

### Can I sell digital and physical products in the same store?

Yes. A product is created as physical — with shipping, stock and variations — or digital, with
files attached and per-grant download limits and expiry. Both appear in the same shop and can be
bought in the same order.

See [Products](/products) and [Digital downloads](/digital-downloads).

### Do orders, customers or subscriptions import from WooCommerce?

Yes, when the WooCommerce or Easy Digital Downloads data is in the same WordPress database.
<span class="screen-path">Ambikly → Tools → Move from another store</span> brings products,
variations, customers, orders, coupons, subscriptions and EDD license keys across, with redirects
from the old product links. It only reads the old store, sends no emails, and running it twice never
creates duplicates. Preview first; then import. The same runs from `wp ambikly migrate woocommerce`
or `wp ambikly migrate edd`.

A store on another site or platform comes across by CSV (products only).

See [Import & export (CSV)](/import-export).

### Can customers edit their saved address?

Yes. The account area's **Saved addresses** lets a customer add, edit and delete addresses and
choose a default. A store operator can edit stored details from
<span class="screen-path">Ambikly → Customers</span>.

See [Customers](/customers).

### Why is there no shipping notification email?

Because the free core has none. The emails it sends are listed on
<span class="screen-path">Ambikly → Settings → Emails & notifications</span>: order notification,
order status change and order refund (each to the customer and the store), low stock, out of stock
and the store digest. Each has its own screen with a switch, editable subject and wording, a
preview and a test send.

A status-change email goes out when you move an order to a shipped or completed status, and you can
word it as you like — that is the closest thing in the free core. For tracking numbers and a
shipping email, use the [Shipment Tracking](/addons/shipment-tracking) add-on.

See [Emails](/emails).

### Can I restrict a coupon to a product category?

No. **Coupons have no category restriction**, and no coupon applies itself automatically — the
shopper enters the code. Product include and exclude lists work, as do email restrictions, usage
limits, minimum and maximum spend, expiry and free-shipping rules. To approximate a category rule,
list the products explicitly.

See [Coupons](/coupons).

### Do product shipping classes do anything?

Yes. Add classes under <span class="screen-path">Settings → Shipping → Shipping classes</span>, give a
product its class in the editor, and enter what each class adds on each flat rate under **Costs by
shipping class**. A flat rate can charge every class in the cart or only the most expensive one.

See [Shipping](/shipping#shipping-classes).

### Why can't I set a per-item shipping cost?

You can. Each flat rate has a **Plus per item** field, added for every item in the cart. A flat
rate costs `Cost + (per item × units) + shipping class costs`. There are no weight-based rates in
the free core; [Advanced Shipping](/addons/advanced-shipping) adds rules by weight, cart total,
destination or products.

See [Shipping](/shipping).

### Why is my tax rate not matching?

Almost always because of postcode formatting. **Postcode ranges and comma-separated lists are not
implemented** — the panel's help text suggests otherwise, but rate matching is an exact-equality
comparison per column, with `*` as the only wildcard. A row containing `SW1A...SW1Z` or a comma
list matches nobody and the tax silently never applies.

Also check that taxes are enabled at all: with taxes off, no rate applies no matter how many you
have configured.

See [Tax](/tax) and [Troubleshooting](/troubleshooting).

### Can tax be calculated from the store address?

No. **Calculate tax based on** offers the customer's shipping address or billing address only, and
an order with nothing to ship always uses the billing address.

See [Tax](/tax).

### What do product URLs look like?

Since Ambikly 1.2.1, with any permalink structure other than Plain, a product is at
`/product/{slug}/`, a category at `/product-category/{slug}/`, a tag at `/product-tag/{slug}/` and
a brand at `/brand/{slug}/`. Change the bases under
<span class="screen-path">Ambikly → Settings → Permalinks</span>. Old `?ambikly_product=` and
`?category=` links redirect there with a 301. With Plain permalinks, a product is still the shop
page with `?ambikly_product={slug}`.

If you design your own product page (Settings → Products & inventory → **Product page layout**, or
"Use as the product page" in the block editor or Elementor), the product addresses stay the same and
that page draws them.

See [Store pages](/store-pages) and [Page builders](/page-builders).

### Is there a B2B admin screen?

Yes. <span class="screen-path">Ambikly → Customers → Companies</span> lists company accounts and opens a
detail screen where you create and edit a company, switch on net terms, set payment terms and a
credit limit, set a price-tier discount, and invite or remove buyers. Company orders are listed on
the same screen.

The full companies REST API sits behind it, so anything the screen does not expose can be done
through the API.

See [B2B companies & Net Terms](/b2b-companies).

### How do download limits and expiry work?

Set them on a digital product's **Download limits** card in the product editor; they apply to every
file of that product, and blank means no limit. Both are stamped onto the download grant when the
order is paid, from the product's values at that moment. Changing the product later does not change
grants that already exist. A grant is refused once the counter reaches the limit or the expiry date
passes, and access is revoked outright if the order is cancelled or fully refunded — regardless of
what its payment status says.

See [Digital downloads](/digital-downloads).

### Why was an order refused at checkout for stock?

Checkout re-validates every line immediately before taking payment and refuses the order rather
than overselling. You will see `{product} (have 2, need 5)` for a stock shortfall, or
`{product} (no longer available)` if the product was unpublished after it went into the cart.
Variations are checked independently of their parent, so a sold-out variation is caught even when
the parent still has stock.

See [Inventory & stock](/inventory).

### Why did stock drop for an order nobody paid for?

Because stock is decremented when the order is **created**, not when it is paid. An abandoned card
payment, a failed gateway response or an offline order awaiting a bank transfer all hold their
stock until the order is cancelled or deleted.

Switch on **Hold stock for unpaid orders** under
<span class="screen-path">Settings → Products & inventory</span> to cancel card and PayPal orders
still unpaid after the minutes you set and put their stock back.

See [Inventory & stock](/inventory).

### Why do my invoices show the wrong company details?

Invoices and packing slips print the store name, logo, address, email and Tax ID / VAT number from
<span class="screen-path">Ambikly → Settings → Store details</span>. Check those fields; there is no
separate set of invoice-only company details.

See [Invoices & packing slips](/invoices) and [Settings reference](/settings).

### Why don't my reports match the Customers list?

Two known reasons, both legitimate rather than bugs in your data:

- **Refunded orders are treated differently.** `wp ambikly recompute customer-totals` excludes
  refunded orders; the live calculation behind the Customers list does not. On a store with refunds,
  the two figures differ by design.
- **Report buckets can skew across a timezone boundary.** Reports bucket on the order's `created_at`
  timestamp, which falls through to the database column default rather than being written in the
  site's timezone, so an order placed near midnight can land in the adjacent day's bucket.

See [Reports](/reports) and [Customers](/customers).

### Can I export my products and orders?

Yes. <span class="screen-path">Ambikly → Tools</span> — the wrench icon in the top header —
exports products as CSV, with optional status and type filters, and orders as CSV for a date
range. The same exports are available from the command line.

See [Import & export (CSV)](/import-export) and [WP-CLI](/developers/wp-cli).

## Payments

### Which payment gateways are built in?

Thirteen payment methods. Eight online gateways — Stripe, PayPal, Mollie, Razorpay, Paystack,
Mercado Pago, Flutterwave and SSLCommerz — plus Cash on Delivery, Bank Transfer, Check, Net Terms
("Bill my company", for B2B company accounts) and a Manual payment that only staff can use for
orders entered in the admin. Ambikly Pro adds Square, Authorize.Net, Paddle and Airwallex.

See [Payments overview](/payments) and [Offline payment methods](/payments-offline).

### Does PayPal work out of the box?

Once you enter your credentials and switch it to live. PayPal's card under
<span class="screen-path">Ambikly → Settings → Payments</span> has a **Mode** field:
**Sandbox (test payments)** or **Live (real payments)**. Until it is live, orders complete and
customers see a success page, but no real money moves. Each gateway has its own test or sandbox
mode, and since Ambikly 1.2.4 [store test mode](/test-mode) puts every gateway on its test keys at
once with one switch.

See [PayPal](/payments-paypal).

### Do I need to configure a Stripe webhook?

Yes, and it is the single most common reason card orders sit in Pending. Stripe checkout is a
redirect flow; the order is only marked paid when Stripe's signed webhook reaches
`/wp-json/ambikly/v1/stripe/webhook` and verifies.

Signature verification is mandatory — without a stored signing secret the endpoint returns `503`
and refuses the event, because otherwise anyone could forge a successful payment. Paste the secret
into **Webhook signing secret** on Stripe's card under Settings → Payments, which also shows the
webhook URL to add in Stripe.

See [Stripe](/payments-stripe) and [Troubleshooting](/troubleshooting).

### Can I authorize a card now and capture later?

No. **Manual capture has no UI field** — capture is automatic. A successful Stripe payment is
captured at the time it is taken.

See [Stripe](/payments-stripe).

### Does Ambikly charge transaction fees?

No. Ambikly takes no percentage of any sale, in the free core or in Pro. Your payment processor's
own fees still apply.

See [What Pro adds](/pro).

### Can I add my own payment gateway?

Yes. Register it with `add_filter('ambikly_payment_gateways', …)`; the class extends
`Ambikly\Payments\PaymentGateway` and implements `process()`, returning one of the `PaymentResult`
factories — `pending()`, `paid()`, `redirect()` or `failed()`.

See [Payment gateway API](/developers/payment-gateways).

### How do refunds work?

Refunds are issued from the order screen. A card or wallet payment goes back through its provider;
for cash, check or bank transfer the refund is recorded against the order and you move the money
yourself.

- **The customer is emailed**, unless the Order refund email is switched off on the Emails &
  notifications screen.
- **Stock comes back for the items you choose.** In the Refund dialog, pick the items and units
  and tick **Put these items back in stock**.
- **A partial refund leaves download links working.** Only a full refund or a cancellation revokes
  access.

See [Refunds & cancellations](/refunds).

### Why did the gateway I switched on not appear at checkout?

Because each payment method is saved on its own. On
<span class="screen-path">Ambikly → Settings → Payments</span>, switching on a method only changes
the screen until you click that method's **Save**; until then it shows **Unsaved changes**. Confirm
the result in the system status report's `available_gateways`, which is what the server actually
offers.

See [Payments overview](/payments) and [System status](/system-status).

## Pro and licensing

### What does Ambikly Pro add?

Forty-one add-ons under a single license — subscriptions, gift cards, license delivery, dynamic
pricing, bundles, order bumps, abandoned cart recovery, wishlists, quick view, Multi-Currency,
advanced shipping and reports, the Square, Authorize.Net, Paddle and Airwallex gateways, and more.
Each is enabled individually.

See [What Pro adds](/pro) and [All add-ons](/addons/).

### Is it one license for all the add-ons?

Yes. One key unlocks every add-on. Pro covers one site at $99/year or $199 lifetime; Agency covers
ten sites at $249/year or $599 lifetime.

See [What Pro adds](/pro) and [Install & activate a license](/pro-install).

### What happens when my license expires?

Enabled add-ons stop working, but nothing is lost. The license is re-checked on every request, and
an add-on whose license is not valid simply does not register its hooks or routes. Its enabled flag,
settings and data are left untouched, and store staff see an admin notice saying how many add-ons
are paused. Renew, and everything resumes on the next page load.

See [Install & activate a license](/pro-install).

### Can I move my license to another domain?

Yes. Deactivate it on the old site to free the slot, then activate the same key on the new one. A
license is activated against the site's own URL, which is why a cloned or migrated site shows its
add-ons paused until you re-activate. Deactivating leaves the stored key in place, so you usually
do not have to re-enter it.

Licenses are revalidated once a day in the background, so a change made at the store's end may take
until the next check to appear — re-activating from
<span class="screen-path">Ambikly → Settings → License</span> applies immediately.

See [Install & activate a license](/pro-install).

### Can I enable add-ons without a license?

No. Enabling an add-on is refused with a `license_required` error unless a valid license is
activated, and enabled add-ons are re-checked on every request. Copying a licensed site's database
onto an unlicensed site does not carry the Pro tier across.

See [Managing add-ons](/addons-manage).

### Is there a white-label option?

No. **No white-label option exists** in the current release — the Ambikly name and branding cannot
be replaced from the admin.

See [What Pro adds](/pro).

### Does the Checkout Field Editor change my checkout?

Yes. Its custom fields join the built-in checkout fields under
<span class="screen-path">Settings → Checkout</span>. The checkout draws them, checks the required
ones on the server, and saves the answers on the order, where they show under Additional details.

See [/addons/checkout-field-editor](/addons/checkout-field-editor) and
[Cart & checkout](/cart-checkout).

### Do subscription webhook events work without Pro?

The `subscription.*` events can be subscribed to in the free core, but they only ever fire when the
Pro subscriptions add-on is enabled and licensed. Subscribing to them on a free-only site produces
no deliveries.

See [Webhooks](/developers/webhooks) and [/addons/subscriptions](/addons/subscriptions).

## Data and privacy

### Where does Ambikly store my data?

In its own tables, about 50 of them, prefixed `{wp_prefix}ambikly_`. Products, orders, customers,
coupons, shipping zones, tax rates, carts, downloads, reviews, stock history, webhooks and the job
queue each have their own table. Settings are stored as WordPress options under
`ambikly_settings_*`.

See [Database schema](/developers/database).

### Does uninstalling delete my store data?

No, not by default. **Uninstall removes data only if you switch on Remove all data when the
plugin is deleted** under <span class="screen-path">Settings → Advanced → Data and privacy</span>
(the `ambikly_remove_data_on_uninstall` option). It is off by default, so deleting the plugin leaves
your tables and options intact. Deactivating never touches data.

If you genuinely want a clean removal, switch it on before deleting the plugin, and take a backup
first.

See [Installation](/installation).

### What data does Ambikly send to third parties?

Only what a feature you enabled requires:

| Service | When | What |
|---|---|---|
| An online payment provider (Stripe, PayPal, Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave, SSLCommerz) | Its gateway is enabled and chosen at checkout | Amount, currency and the order and buyer details it needs to take the payment |
| The EU VIES service | EU VAT for business buyers is on and a buyer enters a VAT ID | The VAT ID being checked |
| Amazon S3, Cloudflare R2 or another S3-compatible service | You chose it for file storage under Settings → Advanced | Your digital products' files |
| store.ambikly.com | Ambikly Pro is installed | Your license key and site URL, at activation and once a day thereafter |

No payment service is contacted unless its gateway is enabled and used. Nothing is sent for
analytics or telemetry, and the admin loads no scripts from an outside CDN.

See [Payments overview](/payments) and [Install & activate a license](/pro-install).

### Does Ambikly support GDPR data export and erasure requests?

Yes, through WordPress's own privacy tools. Ambikly registers a personal-data exporter and eraser,
so a request made under <span class="screen-path">Tools → Export Personal Data</span> or
<span class="screen-path">Tools → Erase Personal Data</span> includes Ambikly's records.

Erasure anonymizes rather than deletes orders — name, address, contact details and IP address are
stripped, and the de-identified order is retained for accounting, which GDPR Article 17(3)(b)
permits. The response tells the requester exactly that.

See [Customers](/customers).

### Can Support Agents and Store Managers see everything?

No. Store Manager holds `ambikly_manage_store`; Support Agent holds `ambikly_view_store` for
read-only access. Under <span class="screen-path">Settings → Team & roles</span> you can also build
custom roles from the areas of the store, each set to Manage, View or No access. Payments, plugins,
file storage and the team screen stay with administrators, and so do the Emails screen, import and
export, and the system status report, which require WordPress's own `manage_options`.

See [Roles & permissions](/roles).

### Are payment credentials shown in the admin?

Stored secrets are masked when the settings screen loads them, and saving a form that still shows
the mask restores the real value rather than overwriting it with the mask. The system status report
contains no credentials, keys or customer data at all, which is why it is safe to paste into a
support ticket.

See [System status](/system-status).

## Development

### Is there a REST API?

Yes — 207 routes under `ambikly/v1` in the free core and 146 more under `ambikly-pro/v1` with every Pro add-on on, 353 in all (Ambikly 1.2.5).

Responses use a body-only envelope, `{ "success": true, "data": …, "message": … }`. Errors come
back as WordPress errors: `{ "code": …, "message": …, "data": { "status": 400 } }`.

See [REST API](/developers/rest-api) and [Endpoint reference](/developers/endpoints).

### How do I authenticate against the API?

With WordPress's own REST authentication — the logged-in cookie plus an `X-WP-Nonce` header, or
Application Passwords, which WordPress core provides. Ambikly adds **no custom auth layer and no
JWT**. If you can authenticate against `/wp-json/wp/v2/`, you can authenticate against Ambikly.

See [REST API](/developers/rest-api).

### Why don't list endpoints send pagination headers?

Because there are none. `X-WP-Total` and `X-WP-TotalPages` are never sent. Pagination is in the
body instead: `{ success, total, page, per_page, total_pages, data: [ … ] }`. A client that reads
pagination from headers will see nothing.

See [REST API](/developers/rest-api).

### Can I override storefront templates?

Yes, for the templates listed here. Copy the plugin's file into your theme, keeping its path under
`ambikly/`, and edit the copy:

| Template | Copy to |
|---|---|
| Product card (`templates/shop/product-card.php`) | `yourtheme/ambikly/shop/product-card.php` |
| Email header, footer and bodies (`templates/emails/…`) | `yourtheme/ambikly/emails/…` |
| Invoice (`src/Templates/invoice.php`) | `yourtheme/ambikly/documents/invoice.php` |
| Packing slip (`src/Templates/packing-slip.php`) | `yourtheme/ambikly/documents/packing-slip.php` |

A child theme's copy wins over its parent's. Copies made for an older version of a template are
flagged on the Plugins and Dashboard screens. The cart and checkout are not overridable on purpose —
the browser redraws them after every change — so change those with CSS and the `ambikly_*` filters
and actions.

See [Themes & template overrides](/themes) and [Template overrides](/developers/templates).

### What hooks are available?

About 200 `ambikly_`-prefixed actions and filters in the free core, plus dynamic patterns such as
`ambikly_account_tab_{tab}` and `ambikly_job_{hook}`. Use plain `add_action()` and `add_filter()`.

One trap worth knowing: `ambikly_checkout_completed` fires with `null` as its second argument on
the thank-you page for redirect gateways such as Stripe and PayPal, so handlers must null-check.

See [Hooks & filters](/developers/hooks).

### How do webhooks sign their payloads?

HMAC-SHA256 over the raw request body, using the webhook's secret, sent as
`X-Ambikly-Signature: sha256=<hex>`. Events cover orders, checkout, customers, reviews and
subscriptions. Delivery goes through the job
queue, never inline, with up to 8 attempts on a backoff schedule and a 5-second timeout, and the
last 200 attempts per webhook are kept in the delivery log.

Receivers must be publicly resolvable: deliveries use WordPress's SSRF-hardened request function,
which refuses loopback, private and reserved IP addresses.

See [Webhooks](/developers/webhooks).

### Can I edit Ambikly blocks in the block editor?

Yes. All 65 blocks (77 with Pro) appear in the inserter under **Ambikly**, preview as they will on the front end,
and have their settings in the block sidebar. A **Product part** block, with one variation per
piece of the product page (title, price, gallery, add to cart, reviews and more), builds a product
page layout; turn on **Use as the product page** in the page's sidebar to make every product open in
it.

One block is not the drop-in it looks like: `ambikly/product-grid` is **not** a replacement for
`[ambikly_shop]`. The shortcode switches to the single-product view for a product address (or
`?ambikly_product=` with plain permalinks); the grid never does. For a full shop with filters, use the **Shop with filters** block.

See [Blocks & store pages](/blocks).

### How do I write my own add-on?

Register it through the `ambikly_pro_addons` filter. Dropping a folder into `addons/` loads the
file but does not instantiate the class — only the built-in list is auto-instantiated, so the
filter is required. Implement `activate()`, `deactivate()` and `boot()`; there is no uninstall
callback, because nothing calls one.

See [Addon SDK](/developers/addon-sdk).

### What WP-CLI commands are there?

Five:

```bash
wp ambikly upgrade-db
wp ambikly migrate <woocommerce|edd> [--dry-run]
wp ambikly export <products|orders>
wp ambikly recompute customer-totals
wp ambikly stock <id|sku> <quantity|+n|-n>
```

See [WP-CLI](/developers/wp-cli).

### Can I generate invoices as PDFs?

Not in the free core. `ambikly_invoice_pdf_renderer` is a filter with no core implementation, so
requesting `format=pdf` falls back to HTML. Supply your own renderer through that filter, or print
the HTML invoice from the browser. For machine-readable invoices, every order can be downloaded as
an XRechnung (EN 16931) XML file.

See [Invoices & packing slips](/invoices).

## Still stuck?

- Symptom-first fixes: [Troubleshooting](/troubleshooting)
- Diagnostics to collect first: [System status](/system-status)
- Where to send a report: [Support](/support)
