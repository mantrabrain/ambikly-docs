---
title: Changelog
description: Current Ambikly and Ambikly Pro versions, requirements, the versioning policy, how updates reach a site, how the database migrates, and a safe update order.
prev:
  text: FAQ
  link: /faq
next:
  text: Support
  link: /support
---

# Changelog

What is currently released, what each plugin requires, how versions are numbered, how updates
reach your site, and the order to apply them in without breaking a live store.

## Current versions

| Plugin | Version | Requires WordPress | Requires PHP | Tested with | Also requires |
|---|---|---|---|---|---|
| Ambikly (free core) | **1.2.0** | 5.4+ | 7.4+ | WordPress 7.2, PHP 7.4 to 8.5 | — |
| Ambikly Pro | **1.2.0** | 5.4+ | 7.4+ | WordPress 7.2, PHP 7.4 to 8.5 | Ambikly free core `1.2.0` or newer |

Ambikly 1.2.0 is the current release on [WordPress.org](https://wordpress.org/plugins/ambikly/),
published on December 24, 2026. Ambikly Pro 1.2.0 is available from your account at
[store.ambikly.com](https://store.ambikly.com/account/). The free core's database schema version
is `2.24.0`.

<div class="ui-tip"><strong>Tip:</strong> The version actually running on your site is in the system status report, along with the database version it expects. See <a href="/system-status">System status</a>.</div>

### Version compatibility between the two plugins

Ambikly Pro checks the free core's version at load time and requires `1.2.0` or newer. Below that,
Pro does not boot at all (no add-ons, no Pro routes, no License screen) and the admin shows the
notice "Ambikly Pro requires Ambikly 1.2.0 or higher. Please update the free plugin." Pro 1.2.0
uses core classes that first ship in Ambikly 1.2.0, so an older core cannot run it.

Pro also checks PHP itself: on a host below PHP 7.4 it shows a notice and stays off. Pro 1.2.0
runs on PHP 7.4 and newer, the same range as the free plugin (earlier Pro releases needed PHP 8.0).

Pro declares the free plugin as a required plugin in its header (`Requires Plugins: ambikly`), so
WordPress itself refuses to activate Pro without the core installed.

## Release history

### Ambikly 1.2.0 (free core)

The full list is in the plugin's [WordPress.org changelog](https://wordpress.org/plugins/ambikly/#developers).
The main changes:

**New features**

- **Page builders.** 36 native widgets for Elementor, Bricks (with a query loop and dynamic
  tags), Divi 4 and 5 and Beaver Builder, or 46 with Pro. Design one page as the product page in
  any builder and every product uses it. See [Page builders](/page-builders).
- **More blocks.** Ten new blocks, among them a shop with filters, a category grid and a single
  product with its parts: 18 blocks in the free core, 28 with Pro. See [Blocks](/blocks).
- **AI agents.** 32 abilities on the WordPress Abilities API let an AI agent connected through the
  WordPress MCP Adapter (at `/wp-json/ambikly/mcp`) search products, look up orders, add notes and
  more, within the staff member's own permissions. Refunds need a second confirming step. An
  **AI agents** card under <span class="screen-path">Settings → Advanced</span> shows the status,
  the MCP address and every ability. See [AI agents & MCP](/ai-agents).
- **Product Trash.** A deleted product goes to the Trash first and can be restored, one at a
  time, in bulk, or from the undo notice. The Trash empties itself after 30 days.
- **Six more payment gateways.** Mollie, Razorpay, Paystack, Mercado Pago, Flutterwave and
  SSLCommerz, for 13 built-in payment methods in total. Each sends the buyer to the provider's
  own payment page, and the order is marked paid only when the provider confirms it. See
  [Hosted gateways](/payments-hosted).
- **Stock history and Stock & prices.** Every change to a tracked stock count is recorded, with
  what made it, the count before and after, who and when (kept 365 days by default). A grid edits
  the stock and prices of every product and variant in place. See [Inventory](/inventory).
- **Checkout fields.** Under <span class="screen-path">Settings → Checkout</span>, set each
  built-in checkout field to Required, Optional or Hidden and change their order. See
  [Cart & checkout](/cart-checkout#checkout-fields).
- **Dashboard activity and setup.** A Recent activity card and a five-step setup list for a new
  store. The sales chart shows refunds as their own columns. See [A tour of the admin](/admin-tour).
- **Custom roles.** Under <span class="screen-path">Settings → Team & roles</span>, build a role
  from the areas of the store, each set to Manage, View or No access, including read-only staff
  roles. See [Roles & permissions](/roles).
- **Price ranges and the review summary.** Products with options show their price range until
  an option is chosen and "From" on shop cards. The review summary counts reviews per star
  rating and filters by rating.
- **Shop filters and the added-to-cart notice.** Shop filters in a left sidebar or a panel above
  the products, and a choice between staying on the page with a notice or going straight to the
  cart. See [Store pages](/store-pages).
- **Coupons.** A Generate button for a random code and a plain-words summary of a coupon's rules.
  See [Coupons](/coupons).
- **And more:** AND/OR filters and saved views on Orders and Customers, XRechnung e-invoices,
  packaging presets, S3-compatible file storage with signed download links, "Set prices by
  option", editing the items of an unpaid order, the Compare products and Order sources reports,
  theme template overrides in `yourtheme/ambikly/`, a floating cart button and a full-screen
  product image viewer.

**Redesigned admin.** A light sidebar with an icon for every screen. Settings is one list in four
groups: Store, Money, Operations and Developer. The old Store details screen is now three: Store
details, Checkout, and Products & inventory. See [Settings](/settings).

**Fixes worth knowing about**

- The title and description set for a payment method under
  <span class="screen-path">Settings → Payments</span> are now what the shopper sees at checkout
  and what the order records.
- A pricing plan whose **Activations per key** is left empty now issues license keys for
  unlimited sites, as the plan editor says, instead of one site.
- Page caches (LiteSpeed Cache, WP Rocket, W3 Total Cache, WP Super Cache, host and Cloudflare
  caches) are told not to cache the cart, checkout, account and order-received pages or any page
  that shows a shopper's own cart.
- Store pages make a quarter to a third fewer database queries.
- The admin uses the copy of React that ships with WordPress instead of an outside CDN.

### Ambikly Pro 1.2.0

**New add-ons** (41 in total, up from 35):

- **[Multi-Currency](/addons/multi-currency).** Shoppers see prices, pay and get their emails in
  their own currency. Daily European Central Bank rates or manual rates, rounding rules, fixed
  prices per product, variation or plan, currency by country, payment methods per currency.
  Each order keeps its rate, and reports add up in the store currency.
- **[Integrations](/addons/integrations).** Paid orders enroll the customer in LearnDash,
  LifterLMS, Tutor LMS, LearnPress or MasterStudy, open FluentCommunity spaces and courses, or
  give a WordPress role, and a refund, cancellation or ended subscription takes it back.
  FluentCRM gets tags, lists, nine automation triggers and a purchase history tab; Fluent Support
  shows the customer's orders beside each ticket.
- **Four Pro payment gateways**, each its own add-on and set up under
  <span class="screen-path">Settings → Payments</span>:
  [Square](/addons/gateway-square), [Authorize.Net](/addons/gateway-authorize-net),
  [Paddle](/addons/gateway-paddle) (merchant of record) and [Airwallex](/addons/gateway-airwallex).

**Improvements to existing add-ons**

- **Subscriptions:** coupons on renewals (first payment only, a set number of renewals, or
  forever), and paying off an installment plan in one charge.
- **Software Licensing Pro:** a Licenses report. A key with no site limit activates on any number
  of sites, and leaving **Sites allowed** empty on a key means no limit.
- **Flash Sales:** campaigns over chosen products, whole categories or the entire store.
- **Advanced Shipping:** several options at once, conditions on state, postcode and quantity, and
  a tax status per rule.
- **Gift Cards:** send a card to someone else, with the recipient's own email.
- **Wishlist:** share by link, and add every saved item to the cart in one step.
- **Abandoned Cart Recovery:** the Abandoned carts screen shows reminders sent and carts recovered.
- **Loyalty Points:** points for signing up and for reviews, a line on the product page, and
  points earned on goods only.
- **Checkout Field Editor:** builds on the free plugin's checkout field settings and adds custom
  fields to the same list.
- **Post-purchase Upsells:** placed on the order-received page automatically, without a shortcode.
- The License screen says when a license has expired and is in its grace period.
- Faster store pages with every add-on on: a guest checkout went from 118 to 95 queries.

### Earlier releases

| Plugin | Version | Highlights |
|---|---|---|
| Ambikly | 1.1.1 | Tax on discounted carts of mixed tax classes, the Tax tab switching tax on by itself, shipping zones for addresses without a state, the email From name and address |
| Ambikly | 1.1.0 | Audit Log, a separate finance permission, per-product tax classes |
| Ambikly | 1.0.5 | Blocks offered in the block inserter |
| Ambikly | 1.0.0 to 1.0.4 | First stable release and follow-up fixes |
| Ambikly Pro | 1.1.1 | PDF stamping path containment (security), subscriptions anchored to the 31st |
| Ambikly Pro | 1.1.0 | License API rate limiter (security), popup campaign audiences, finance permission on money-moving routes |
| Ambikly Pro | 1.0.0 | First stable release |

## Versioning policy

Both plugins use `major.minor.patch`.

| Level | What may change | What you should do |
|---|---|---|
| **Major** | Breaking changes: removed or renamed hooks, changed REST response shapes, changed database columns that integrations read, changed storefront markup | Read the release notes fully, test on staging, update integrations first |
| **Minor** | New features, new settings, new REST routes, new hooks, new database tables or columns. Existing behavior is preserved | Test on staging if you have custom code; otherwise update normally |
| **Patch** | Bug fixes and security fixes only. No new settings, no schema changes that require your attention | Apply promptly, especially security fixes |

Two consequences worth spelling out:

- **A patch release never removes a hook or changes a REST response shape.** If custom code breaks
  on a patch update, that is a bug — report it.
- **A minor release may add database tables or columns.** That is why the schema migrates itself
  on update, and why the system status report compares expected and actual database versions.

Even for a minor release, test on staging first if the store is taking orders and runs custom
code against Ambikly's hooks or REST API.

## How updates reach your site

### The free core

Ambikly is distributed through WordPress.org, so it updates the way any WordPress.org plugin does:

<ol class="step-list">
  <li>WordPress checks for updates on its own schedule and shows one under <span class="screen-path">Dashboard → Updates</span> and on <span class="screen-path">Plugins → Installed Plugins</span>.</li>
  <li>Click <strong>Update now</strong>, or let auto-updates apply it if you have enabled them for this plugin.</li>
  <li>WordPress replaces the plugin files. Your data is untouched — everything lives in Ambikly's own tables and options.</li>
</ol>

You can also update by uploading a fresh copy of the plugin folder over the old one. Deactivating
first is not necessary and does not affect data.

### Ambikly Pro

Pro is not on WordPress.org. It updates through its own licensed updater, which checks
`store.ambikly.com` using the license key activated on the site. The update then appears in the
normal WordPress updates list, exactly like a WordPress.org plugin.

This means:

- **A valid license is required to receive Pro updates.** With no valid license, no update
  notification appears.
- **The license is tied to the site URL** it was activated against. After moving a site, re-activate
  the license before expecting updates. See [Install & activate a license](/pro-install).
- The license is revalidated in the background once a day, so a renewal completed at the store may
  take until the next check to be reflected locally. Re-activating from
  <span class="screen-path">Ambikly → Settings → License</span> applies immediately.

<div class="ui-warn"><strong>Careful:</strong> Deactivating a license leaves the stored key in place and clears only the cached details. That is convenient for moving a site, but it also means "the key is still in the field" is not evidence that the license is currently valid. Check the status shown on the License screen.</div>

## How the database migrates

Ambikly migrates its own schema. There is no migration screen and nothing to run by hand in normal
use.

### What happens on update

<ol class="step-list">
  <li>New plugin files land on the site.</li>
  <li>On the next request, the migration check runs — it is wired to both <code>admin_init</code> and <code>plugins_loaded</code>, so loading any admin page is enough.</li>
  <li>The stored database version is compared against the version the code expects. If the stored one is lower, migrations run.</li>
  <li>Tables are created or altered with WordPress's own <code>dbDelta</code>, which adds what is missing without dropping data. Migrations are idempotent — running them twice is harmless.</li>
  <li>The stored database version is updated to match.</li>
</ol>

### The two version numbers

Ambikly's tables are owned by two classes, each with its own expected version, and both record
their state in the same `ambikly_db_version` option:

| Owner | Tables | Expected version |
|---|---|---|
| `Schema` | 47 | `2.24.0` |
| `Install` | 10 | `1.2.1` |

All 57 tables are prefixed `{wp_prefix}ambikly_`. The system status report shows the stored
`db_version` next to `expected_db_version` — that comparison is the one to act on.

See [Database schema](/developers/database).

### When migration does not complete

If the report still shows a mismatch after loading an admin page, run the migration explicitly:

```bash
wp ambikly upgrade-db
```

It reports either `Database already at version X` or `Migrated database: X → Y`. If it fails, the
database user most likely lacks `CREATE TABLE` or `ALTER` — ask your host.

<div class="ui-warn"><strong>Careful:</strong> Migrations add missing tables, columns and indexes in place and never drop a table. They cannot repair data that was lost or half-restored from a backup, so take a database backup before any update.</div>

## Recommended update order

For a store that is taking real orders, apply updates in this order.

<ol class="step-list">
  <li><strong>Back up first.</strong> Database and files, and confirm you can actually restore the backup.</li>
  <li><strong>Update the free core.</strong> Pro depends on it and checks its version at load time, so the core has to be new enough before Pro arrives. Updating Pro first can leave Pro refusing to boot.</li>
  <li><strong>Load an admin page and let the migration run.</strong> Any Ambikly screen will do.</li>
  <li><strong>Update Ambikly Pro.</strong> Then reload the admin.</li>
  <li><strong>Check System status.</strong> Confirm the plugin version is what you expect, <code>db_version</code> matches <code>expected_db_version</code>, <code>missing_tables</code> is empty, <code>pro_active</code> is <code>true</code>, and your gateways are still listed in <code>available_gateways</code>. See <a href="/system-status">System status</a>.</li>
  <li><strong>Check the add-on list.</strong> Every add-on you rely on should still show <code>enabled: true</code>, and there should be no "add-ons paused" notice in the admin.</li>
  <li><strong>Place a test order.</strong> End to end, through the gateway you actually use, and confirm the order reaches its paid status and the confirmation email arrives.</li>
</ol>

<div class="ui-tip"><strong>Tip:</strong> Do this on a staging copy first if you have one. If you only have production, update during your quietest hour, not at the end of the day — you want to be present for the test order.</div>

### What to check after the test order

| Check | Where |
|---|---|
| Order reached its paid status | <span class="screen-path">Ambikly → Orders</span> |
| Confirmation email arrived | Customer inbox, and the admin recipient list |
| Download links work, for a digital product | The customer account area |
| Webhooks delivered | The delivery log under <span class="screen-path">Ambikly → Settings → Webhooks</span> |
| No failed background jobs | `GET /wp-json/ambikly/v1/jobs/failed` |

If anything in that list is wrong, [Troubleshooting](/troubleshooting) covers each symptom.

### If an update breaks something

<ol class="step-list">
  <li>Capture the system status report before changing anything else — it is far more useful before a rollback than after.</li>
  <li>Note the exact error text and the last action that worked.</li>
  <li>Restore your backup if the store cannot take orders.</li>
  <li>Report it with the details above. See <a href="/support">Support</a>.</li>
</ol>

Rolling back plugin files does **not** roll back the database. Once migrations have run, the schema
is at the newer version; older plugin files may then be reading a schema they were not written
against. Restore the database from the same backup as the files, not just the files.

## Staying informed

- Free core downloads and release notes: [wordpress.org/plugins/ambikly](https://wordpress.org/plugins/ambikly/)
- Pro licensing and downloads: [store.ambikly.com](https://store.ambikly.com)
- Product announcements: [ambikly.com](https://ambikly.com)

## Next

- Getting help, and what to include: [Support](/support)
- Diagnostics to collect first: [System status](/system-status)
