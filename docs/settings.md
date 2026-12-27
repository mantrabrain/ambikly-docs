---
title: Settings reference
description: Every screen under Ambikly → Settings in Ambikly 1.2.5, in its four groups (Store, Money, Operations, Developer), with the fields on each and where each one is documented in depth.
prev:
  text: Themes & template overrides
  link: /themes
next:
  text: AI agents & MCP
  link: /ai-agents
---

# Settings reference

Everything under <span class="screen-path">Ambikly → Settings</span> in Ambikly 1.2.5. Settings is one list of screens in four groups. On a wide screen the list sits on the left. On a phone or tablet it is a single menu at the top, with the groups as headings.

| Group | Screens |
|---|---|
| **Store** | [Store details](#store-details), [Checkout](#checkout), [Products & inventory](#products-inventory), [Storefront appearance](#storefront-appearance), [Permalinks](#permalinks) |
| **Money** | [Payments](#payments), [Tax & duties](#tax-duties), [Invoices & packing slips](#invoices-packing-slips) |
| **Operations** | [Shipping](#shipping), [Emails & notifications](#emails-notifications), [Team & roles](#team-roles) |
| **Developer** | [Webhooks](#webhooks), [Audit log](#audit-log), [Advanced](#advanced), [License](#license) |

Payments, Permalinks, Team & roles, Audit log and Advanced are shown to administrators only. Staff with a [custom role](/roles) see only the screens their role reaches.

::: tip What moved in 1.2.0
The old **Store details** screen is now three screens: **Store details**, **Checkout**, and **Products & inventory**. The settings that used to sit at the bottom of the Settings sidebar (Emails, Webhooks, Audit log, License) now open inside the same frame, so the whole list stays in view.
:::

## How saving works

Two kinds of screen share the list:

- **Form screens** (Store details, Checkout, Products & inventory, Storefront appearance, Tax & duties, Invoices & packing slips, Advanced) are saved together by the save bar at the bottom. It appears as soon as something changes and shows **Unsaved changes**, **Discard** and **Save changes**. A change on one form screen is kept while you move to another, so you can save once at the end. Closing or reloading the page with unsaved changes asks first.
- **Screens that save on their own** (Payments, Shipping zones and Packaging, Team & roles, Emails & notifications, Webhooks, License) have their own buttons and save each item as you go. Each payment method is saved on its own.

Each settings group is stored as one WordPress option named `ambikly_settings_` plus the group, for example `ambikly_settings_store`. The REST API reads and writes them at `GET/POST /ambikly/v1/settings` and `/ambikly/v1/settings/{group}`. See [REST API](/developers/rest-api).

## Store

### Store details

Who you are, where you sell from and the currency prices are shown in.

| Section | Fields |
|---|---|
| **Identity** | **Store name** (required; shown in emails, on invoices and across the store), **Store email** (required; printed on invoices and packing slips), **Store logo** (heads every email and sits on invoices and packing slips; without one, the site logo is used, then the store name), **Tax ID / VAT number** (optional; printed on invoices and used to check business buyers when EU VAT is on), **Store phone** (optional; XRechnung e-invoices need one) |
| **Store address** | **Country** (where you sell from), **Street address**, **Address line 2**, **City**, and the state and postal code fields, named the way the chosen country writes them. Printed on invoices and packing slips. |
| **Currency** | **Currency**, and **Currency position**: Left (`$99.00`) or Right (`99.00$`). Storefront prices use thousands separators, the symbol on the side you choose and a true minus sign on discounts. |

XRechnung e-invoices take the seller's name, address, email and VAT ID or tax number from here. See [Invoices & packing slips](/invoices).

### Checkout

What happens after a shopper adds to cart, who may check out, and the policies checkout links to. Field-by-field detail of the checkout itself is on [Cart & checkout](/cart-checkout).

| Section | Fields |
|---|---|
| **Cart and checkout** | **After adding to cart**: *Stay on the page and show a notice* (the default) or *Go to the cart page*. See [After adding to cart](/store-pages#after-adding-to-cart). **Enable guest checkout**. **Enable coupons**. |
| **Checkout fields** | Every built-in checkout field, each set to Required, Optional or Hidden, in an order you can change. Fields an order cannot do without (the email, and the address when the cart ships) stay required, and the server enforces the same rules when the order is placed. Ambikly Pro's Checkout Field Editor adds custom fields to the same list. |
| **Address suggestions** | With your own Google Places API key, checkout and My account → Addresses suggest the address as the street is typed and fill in the street, city, state and postcode. Keyboard and screen-reader friendly. Other providers can be added with the `ambikly_address_autocomplete_providers` filter. |
| **Policies** | **Terms and conditions**, **Privacy policy** and **Refund and returns policy** pages (published pages only), **Ask shoppers to accept the terms** (a required checkbox above Place order; the order notes when it was accepted), **Show the privacy notice at checkout**. |

### Products & inventory

How the catalog is shown, reviews, and how stock is tracked, held and kept.

| Section | Fields |
|---|---|
| **Catalog mode** | **Prices and buying**: *Shown to everyone (catalog mode off)*, *Hidden until a shopper logs in*, or *Hidden from everyone*, with an optional **Message in place of the price**. |
| **Shop page** | **Shop filters**: *Left sidebar* (the default) or *Above the products*. On phones the filters always open from a Filters button. See [Shop filters](/store-pages#shop-filters). |
| **Product page** | **Product page layout**: *The store's own product page*, or a page you designed with the Ambikly Product blocks or page-builder widgets, which every product then opens in. Has **Edit this layout page** and **Create a layout page** links. See [Page builders](/page-builders#design-one-page-as-the-product-page). |
| **Reviews** | **Enable product reviews**. See [Reviews](/reviews). |
| **Inventory** | **Track stock on new products**, **Low stock threshold**, **Out-of-stock products in the shop** (show them marked out of stock, or hide them), **Keep stock history for** (days; 365 by default, 30 to 3650), **Back-in-stock alerts** (on by default; see [Back-in-stock alerts](/stock-alerts)), **Hold stock for unpaid orders** with **Minutes to hold** and **Also cancel unpaid orders paid by** (offline methods, off by default). See [Inventory & stock](/inventory). |

The low-stock and out-of-stock emails to you are on the Emails & notifications screen, which this section links to.

### Storefront appearance

Colors, type and corners of the shop, cart and checkout.

| Field | What it does |
|---|---|
| **Accent color** | Primary buttons, links and highlights. Enter a hex color such as `#ea580c`. |
| **Button corner radius** | 0 for square corners, 40 for pill-shaped buttons. |
| **Show a "Buy now" button on product pages** | Adds the product to the cart and goes straight to checkout. Add to cart stays beside it. |
| **Show options on product cards** | Lists what a product comes in, such as its sizes or colors, under the price in the shop. Each option opens the product with that option chosen. |

A **Preview** shows the result, and **Reset to default** puts the store's own look back. A page-builder widget can override the colors for that widget alone (see [Page builders](/page-builders#where-to-find-them)).

### Permalinks

Administrators only. "The web addresses of your products, and of the shop filtered by a category, tag or brand." The **Product base**, **Product category base**, **Product tag base** and **Brand base** (by default `product`, `product-category`, `product-tag` and `brand`), each with an example address. It saves by itself, checks for clashes first, and redirects links under an old base to the new one. The same four fields are in the **Ambikly store** section of the WordPress Settings → Permalinks screen. See [Store pages](/store-pages#changing-the-bases).

## Money

### Payments

Administrators only. The free plugin has 13 payment methods built in: Stripe, PayPal, Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and SSLCommerz, plus offline methods such as Cash on Delivery, Bank Transfer and Check. Ambikly Pro adds Square, Authorize.Net, Paddle and Airwallex. Each method is set up and saved on its own, and the title and description you give a method are what the shopper sees at checkout.

Credentials, test and live keys, express buttons and webhooks for each method are documented on [Payments](/payments) and the pages under it. The **Store test mode** switch puts every method on its test keys at once; see [Store test mode](/test-mode).

### Tax & duties

Whether tax is charged, how it is worked out and at what rates.

| Section | Fields |
|---|---|
| **Tax configuration** | **Enable taxes**, **Prices include tax**, **Calculate tax based on** (*Customer shipping address* or *Customer billing address*), **EU VAT for business buyers** with **When VIES is unavailable** (*Charge VAT (safest)* or *Apply reverse charge and verify later*). |
| **Tax rates** | The rate table. Each row matches a country, state, postcode and city, or `*` for any. |

Full detail, including how rates are matched, is on [Tax](/tax).

### Invoices & packing slips

The documents you can print or download from an order.

| Section | Fields |
|---|---|
| **Invoices** | **Enable invoices**, **Invoice prefix**, **Starting invoice number**, **Invoice footer**. |
| **Packing slips** | **Enable packing slips**, **Packing slip prefix**, **Packing slip footer**. |
| **XRechnung e-invoices** | **Attach to the receipt email**: *Never*, *For business buyers (a company name or VAT ID)* or *For every order*. **Contact name**, **Contact phone**, **IBAN**, **BIC**, **Reason for lines without VAT**. |

See [Invoices & packing slips](/invoices). Your theme can override the invoice and packing slip templates (see [Themes & template overrides](/themes)).

## Operations

### Shipping

Where you deliver and what each delivery method costs. A customer is offered the methods of the first zone that covers their address.

- **Shipping zones**, each with its **Regions covered** (countries, optionally narrowed by a state code) and **Flat rate**, **Free shipping** and **Local pickup** methods (plus any method type an add-on registers, such as Pro's live Shippo rates), and **shipping classes** whose extra cost a flat rate can add.
- **Pickup locations**: the places shoppers can collect an order, each with an address, opening hours, instructions and an on/off switch. See [Pickup locations](/shipping#pickup-locations).
- **Packaging**: the boxes you ship in (name, inside length, width and height, empty weight and the most it may carry), and a default box for orders whose products name none. Choose a box on a product or a variant under its Shipping card.

See [Shipping](/shipping). Rules by cart total, weight, destination or product, live carrier rates and labels, and tracking numbers come with Pro's Advanced Shipping, [Live Shipping Rates & Labels](/shipping-labels) and Shipment Tracking add-ons.

### Emails & notifications

A list of every email the store sends and who gets it, with a switch for each. Open one for its own screen: when it is sent, its subject and wording, a preview and a test send. Add-on emails appear under the same list while their add-on is on. See [Emails](/emails).

### Team & roles

Administrators only. Who besides administrators may run the store, and how far. Each change is saved at once.

- **Give store access** to an existing WordPress user by email, with a role, and optionally **Also allow finance work** (store credit, loyalty points, payouts and 100%-off discounts).
- **Custom roles**: build a role from the areas of the store, each set to *Manage*, *View* or *No access*, and give it to a person. Payments, plugins, file storage and the team screen always stay with administrators.

See [Roles & permissions](/roles).

## Developer

### Webhooks

Send store events (orders, products, customers and more) to another service as signed HTTP requests, with a test send and a delivery log. See [Webhooks](/developers/webhooks).

### Audit log

Administrators only. Who changed what, and when: creates, updates, deletes, refunds, status changes, settings changes, refused permissions, emails sent or not sent, and add-on events such as store credit issued or points adjusted.

### Advanced

Administrators only. The data the plugin keeps, what happens to it, and where downloadable files are stored. Its address is still `&tab=features`.

| Card | Fields |
|---|---|
| **Data and privacy** | **Record where orders come from** (on by default: campaign tags, the referring site and the landing page, kept in one first-party cookie for 90 days and never for shoppers sending Do Not Track or Global Privacy Control; feeds the Order sources report). **Remove all data when the plugin is deleted** (off by default; with it on, deleting the plugin erases every product, order and customer). |
| **AI agents** | **Let AI agents work with the store** (on by default), the Abilities API and MCP adapter status, the store's MCP address with a copy button, the connect steps and the list of abilities. See [AI agents & MCP](/ai-agents). |
| **File storage** | **Where files are kept**: *WordPress uploads only*, *Amazon S3*, *Cloudflare R2* or *Another S3-compatible service*, with **Endpoint**, **Region**, **Bucket**, **Access key ID** and **Secret access key**. Each customer download goes through a link signed for that one file, which stops working after five minutes. See [Digital downloads](/digital-downloads). |

### License

<span class="screen-path">Ambikly → Settings → License</span>. Enter and activate your Ambikly Pro license key, see its status and plan, and how many add-ons are enabled. Without Pro it shows what Pro adds. See [Install & activate a license](/pro-install).

## Settings managed elsewhere

| What | Where |
|---|---|
| Which pages are the Shop, Cart, Checkout, My Account and Order Received pages | The setup wizard and the `ambikly_settings_pages` option. See [Store pages](/store-pages). |
| Weight and dimension units | The setup wizard. See [Setup wizard](/setup-wizard). |
| Add-ons on and off | <span class="screen-path">Ambikly → Add-ons</span>. See [Managing add-ons](/addons-manage). |
| Product attributes for filters and swatches | <span class="screen-path">Products → Attributes</span>. See [Variations](/variations). |

## Where to go next

- [AI agents & MCP](/ai-agents): connect an AI client to the store.
- [Store pages](/store-pages): the pages, shop filters and storefront behavior.
- [Troubleshooting](/troubleshooting): when a setting does not seem to take effect.
