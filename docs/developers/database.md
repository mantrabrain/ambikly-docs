---
title: Database schema
description: Ambikly's custom tables across its two schema owners, the migration mechanism and the shared version option, teardown on uninstall, and how to query store data safely with $wpdb.
prev:
  text: WP-CLI
  link: /developers/wp-cli
next:
  text: Template overrides
  link: /developers/templates
---

# Database schema

Ambikly stores nothing in `wp_posts` or `wp_postmeta`. Products, orders, customers, carts and everything else live in dedicated tables prefixed `{wp_prefix}ambikly_` — on a default install, `wp_ambikly_orders` and so on.

That means `WP_Query`, `get_posts()` and `get_post_meta()` will never see Ambikly data. Read it through the [REST API](/developers/endpoints), through the model and repository classes, or with `$wpdb`.

## Two schema owners

The tables are created by two classes with separate responsibilities and separate version numbers.

| Owner | File | Version constant | Owns |
|---|---|---|---|
| `Ambikly\Database\Install` | `src/Database/Install.php` | `Install::DB_VERSION = '1.2.1'` | The 10 product and category tables — the original schema |
| `Ambikly\Database\Schema` | `src/Database/Schema.php` | `Schema::DB_VERSION = '2.26.0'` | The 48 tables added since — orders, customers, carts, jobs, stock history, stock alerts and the rest. 47 are `CREATE TABLE` statements in `Schema` itself; the 48th, `ambikly_audit_log`, is created by `Services\AuditLog::install()`, which `Schema::migrate()` calls |

That is **58 tables** in the free core, as of Ambikly 1.2.5. `Install` is the older of the two and keeps the product-side tables it has always owned; everything added after the first release went into `Schema`. Pro add-ons create 23 more tables of their own — see [Add-on tables](#add-on-tables).

## Tables owned by `Install`

The product catalog and its supporting structures.

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_products` | The product catalog | `id`, `name`, `slug` (UNIQUE), `sku` (UNIQUE), `type`, `sub_type`, `price`, `sale_price`, `stock_quantity`, `stock_status`, `manage_stock`, `category_id`, `status`, `featured`, `weight`, `length`, `width`, `height`, `external_url`, `billing_period` |
| `ambikly_categories` | Product categories, self-nesting | `id`, `name`, `slug` (UNIQUE), `parent_id`, `image`, `sort_order`, `status`, `meta_title`, `meta_description`, `meta_keywords` |
| `ambikly_product_attributes` | Per-product attribute definitions | `id`, `product_id`, `name`, `slug`, `type`, `position`, `visible`, `variation` |
| `ambikly_product_attribute_values` | The terms of each attribute | `id`, `attribute_id`, `name`, `slug`, `position` |
| `ambikly_product_variations` | Variable product variations | `id`, `product_id`, `sku` (UNIQUE), `price`, `sale_price`, `stock_quantity`, `stock_status`, `attributes`, `status` |
| `ambikly_product_grouped` | Membership of a grouped product | `id`, `group_id`, `product_id`, `quantity`, `position` |
| `ambikly_product_pricing_plans` | Digital product pricing tiers | `id`, `product_id`, `name`, `price`, `sale_price`, `is_subscription`, `subscription_period`, `trial_period`, `signup_fee`, `status` |
| `ambikly_product_files` | Downloadable files | `id`, `product_id`, `pricing_plan_id`, `name`, `file_url`, `file_size`, `mime_type`, `version`, `download_limit`, `download_expiry` |
| `ambikly_product_relationships` | Cross-sells, upsells and related products | `id`, `product_id`, `related_product_id`, `relationship_type`, `pricing_plan_id`, `quantity`, `position` |
| `ambikly_product_meta` | Arbitrary per-product key/value pairs | `id`, `product_id`, `meta_key`, `meta_value` |

## Tables owned by `Schema`

### Orders

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_orders` | The order header | `id`, `order_number`, `customer_id`, `user_id`, `customer_email`, `status`, `payment_status`, `fulfillment_status`, `currency`, `subtotal`, `discount_total`, `shipping_total`, `tax_total`, `total`, `total_paid`, `total_refunded`, `payment_method`, `shipping_method`, `coupon_codes`, `created_via`, `completed_at`, `cancelled_at` |
| `ambikly_order_items` | Line items | `id`, `order_id`, `product_id`, `variation_id`, `pricing_plan_id`, `product_type`, `name`, `sku`, `quantity`, `price`, `line_subtotal`, `line_discount`, `line_tax`, `line_total`, `requires_shipping`, `is_downloadable`, `attributes` |
| `ambikly_order_addresses` | Billing and shipping snapshots | `id`, `order_id`, `type`, `first_name`, `last_name`, `company`, `address_1`, `address_2`, `city`, `state`, `postcode`, `country`, `phone`, `email` |
| `ambikly_order_notes` | Internal and customer-visible notes | `id`, `order_id`, `author`, `author_id`, `content`, `type`, `is_customer_visible` |
| `ambikly_order_transactions` | Gateway payment attempts | `id`, `order_id`, `transaction_type`, `payment_method`, `gateway_transaction_id`, `status`, `amount`, `currency`, `response`, `processed_at` |
| `ambikly_refunds` | Refund records | `id`, `order_id`, `transaction_id`, `amount`, `reason`, `refunded_by`, `status`, `gateway_refund_id` |
| `ambikly_refund_items` | Which lines and units a refund covered | `id`, `refund_id`, `order_id`, `order_item_id`, `quantity`, `amount`, `restocked` |
| `ambikly_order_taxes` | Tax charged on an order, per line and rate (since schema 2.21.0). The rate's name, percentage and scope are copied, so editing a rate later changes nothing on a placed order. Orders from before 2.21.0 have no rows here | `id`, `order_id`, `order_item_id`, `kind` (`item` or shipping), `rate_id`, `name`, `rate`, `compound`, `tax_class`, `rate_country`, `rate_state`, `country`, `state`, `taxable_amount`, `tax_amount`, `prices_include_tax`, `reverse_charge` |
| `ambikly_order_labels` | Free-text labels staff put on an order ("VIP", "Gift wrap"), since 2.18.0 | `id`, `order_id`, `label`, `label_key` (lower-cased; UNIQUE with `order_id`), `color`, `created_by` |
| `ambikly_order_attribution` | Where the buyer first came from, as the browser reported it (since 2.18.0). Display and reports only | `id`, `order_id` (UNIQUE), `utm_source`, `utm_medium`, `utm_campaign`, `utm_term`, `utm_content`, `referrer`, `landing_page`, `first_seen_at` |

### Customers

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_customers` | Store customers, optionally linked to a WP user | `id`, `user_id`, `email` (UNIQUE), `first_name`, `last_name`, `phone`, `status`, `total_orders`, `total_spent`, `last_order_at` |
| `ambikly_customer_addresses` | Saved address book entries | `id`, `customer_id`, `type`, `is_default`, `address_1`, `city`, `state`, `postcode`, `country` |

::: warning `customer_id` is not a WP user id
`ambikly_orders.customer_id` references `ambikly_customers.id`. The WordPress user id, when there is one, is `ambikly_customers.user_id` (and `ambikly_orders.user_id`). Comparing `customer_id` against `get_current_user_id()` compares two unrelated id spaces — it both denies real owners and can admit strangers whose ids happen to collide. Always resolve the WP user to their `ambikly_customers.id` first.
:::

### Cart, checkout and sessions

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_carts` | Persisted carts, including abandoned ones | `id`, `cart_key`, `user_id`, `customer_email`, `contents`, `totals`, `coupons`, `shipping`, `billing`, `currency`, `expires_at`, `meta` |
| `ambikly_sessions` | Storefront session payloads | `id`, `session_key`, `user_id`, `ip_address`, `payload`, `expires_at` |
| `ambikly_events` | Generic storefront event log | `id`, `event_name`, `user_id`, `session_key`, `object_type`, `object_id`, `value`, `meta` |

### Stock

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_stock_alerts` | Back-in-stock alerts (2.26.0): a shopper who asked to be emailed when a sold-out product, or one variation of it, is back. One row per address, product and variation. The secret in the confirm and unsubscribe links is never stored, only its SHA-256 | `id`, `product_id`, `variation_id` (0 for the product itself), `email`, `customer_id`, `status` (`pending` until a guest clicks the confirm link, `active`, `sent`, `unsubscribed`), `token_hash`, `locale` (the email goes out in the shopper's language), `created_at`, `confirmed_at`, `notified_at`. UNIQUE (`email`, `product_id`, `variation_id`) |
| `ambikly_stock_history` | One row per stock change of a product or variation: who or what changed it, by how much, and why. Kept 365 days by default and pruned daily by the `ambikly_prune_stock_history` event | `id`, `product_id`, `variation_id` (0 for the product itself), `source` (`order_placed`, `order_cancelled`, `order_refunded`, `refund_restock`, `order_edited`, `product_editor`, `product_created`, WP-CLI and others), `quantity_before` (NULL when the row was not counted before), `quantity_after`, `delta`, `order_id`, `user_id`, `note`, `created_at` |

### Discounts and pricing

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_coupons` | Coupon definitions | `id`, `code`, `discount_type`, `amount`, `minimum_amount`, `maximum_amount`, `usage_limit`, `usage_limit_per_user`, `usage_count`, `individual_use`, `exclude_sale_items`, `free_shipping`, `applies_to`, `excluded`, `email_restrictions`, `starts_at`, `expires_at`, `status` |
| `ambikly_coupon_usage` | One row per redemption | `id`, `coupon_id`, `order_id`, `customer_id`, `customer_email`, `discount_amount` |
| `ambikly_pricing_rules` | Dynamic pricing rules <span class="pro-pill">PRO</span> | `id`, `name`, `status`, `priority`, `discount_type`, `amount`, `conditions`, `applies_to`, `excluded`, `combinable`, `usage_count`, `usage_limit` |
| `ambikly_order_bumps` | Checkout order bumps <span class="pro-pill">PRO</span> | `id`, `name`, `headline`, `product_id`, `variation_id`, `status`, `priority`, `discount_type`, `discount_amount`, `conditions` |
| `ambikly_product_bundles` | Bundle contents <span class="pro-pill">PRO</span> | `id`, `bundle_id`, `product_id`, `variation_id`, `quantity`, `optional`, `price_override`, `sort_order` |

### Shipping and tax

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_shipping_zones` | Zones and their regions | `id`, `name`, `regions`, `position` |
| `ambikly_shipping_methods` | Methods within a zone | `id`, `zone_id`, `method_id`, `title`, `cost`, `tax_status`, `settings`, `enabled`, `position` |
| `ambikly_tax_rates` | Tax rate table | `id`, `name`, `rate`, `country`, `state`, `postcode`, `city`, `priority`, `compound`, `shipping`, `tax_class`, `position` |

`ambikly_tax_rates.city` has no column in the admin table and is not editable there. Matching on `country`, `state` and `postcode` is exact equality plus the `*` wildcard.

### Digital delivery

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_downloads` | Granted download entitlements | `id`, `order_id`, `order_item_id`, `customer_id`, `product_id`, `file_id`, `file_url`, `download_token`, `download_limit`, `download_count`, `access_expires_at`, `last_downloaded_at`, `ip_log` |
| `ambikly_license_keys` | Software license keys issued with an order | `id`, `order_id`, `order_item_id`, `product_id`, `customer_id`, `license_key`, `activation_limit`, `activation_count`, `status`, `expires_at` |

### Taxonomies and the attribute library

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_attributes` | The shared attribute library (Color, Size...) | `id`, `name`, `slug` (UNIQUE), `type`, `position`, `filterable` |
| `ambikly_attribute_terms` | The values of a library attribute, with an optional swatch | `id`, `attribute_id`, `name`, `slug` (UNIQUE per attribute), `color`, `image`, `position` |
| `ambikly_tags` | Product tags | `id`, `name`, `slug`, `description` |
| `ambikly_brands` | Product brands | `id`, `name`, `slug`, `description`, `logo`, `website`, `position` |
| `ambikly_product_terms` | Product-to-term join for both taxonomies | `id`, `product_id`, `taxonomy`, `term_id` |

### Reviews and wishlists

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_reviews` | Product reviews | `id`, `product_id`, `user_id`, `customer_id`, `author_name`, `author_email`, `rating`, `title`, `content`, `verified_purchase`, `status`, `helpful_count`, `ip_address` |
| `ambikly_wishlists` | Wishlist containers <span class="pro-pill">PRO</span> | `id`, `user_id`, `session_key`, `customer_id`, `name`, `is_public`, `share_token` |
| `ambikly_wishlist_items` | Wishlist contents <span class="pro-pill">PRO</span> | `id`, `wishlist_id`, `product_id`, `variation_id`, `added_at` |

### Subscriptions and gift cards

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_subscriptions` | Subscription records <span class="pro-pill">PRO</span> | `id`, `order_id`, `customer_id`, `user_id`, `product_id`, `status`, `billing_period`, `billing_interval`, `billing_cycle_count`, `amount`, `signup_fee`, `payment_method`, `gateway_subscription_id`, `gateway_payment_method_id`, `trial_end`, `next_payment`, `failure_count` |
| `ambikly_subscription_renewals` | One row per renewal attempt <span class="pro-pill">PRO</span> | `id`, `subscription_id`, `parent_order_id`, `renewal_order_id`, `amount`, `status`, `attempt`, `gateway_transaction_id`, `error_code`, `error_message`, `scheduled_at`, `processed_at` |
| `ambikly_gift_cards` | Gift card balances <span class="pro-pill">PRO</span> | `id`, `code`, `initial_balance`, `current_balance`, `currency`, `status`, `expires_at`, `purchased_by_order_id`, `recipient_email`, `pin_hash` |
| `ambikly_gift_card_activities` | Balance movements <span class="pro-pill">PRO</span> | `id`, `gift_card_id`, `order_id`, `type`, `amount`, `balance_after`, `note`, `actor_user_id` |

### B2B

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_companies` | Company accounts with a credit line | `id`, `name`, `status`, `billing_email`, `tax_id`, `net_terms_enabled`, `payment_terms`, `credit_limit`, `credit_used`, `price_tier_discount` |
| `ambikly_company_users` | Buyer logins for a company | `id`, `company_id`, `customer_id` (UNIQUE), `role`, `status`, `invited_email` |

The UNIQUE key on `customer_id` means one customer belongs to at most one company.

### Infrastructure

| Table | Purpose | Key columns |
|---|---|---|
| `ambikly_jobs` | The durable job queue | `id`, `hook`, `args`, `group_slug`, `unique_key`, `status`, `attempts`, `max_attempts`, `run_at`, `locked_by`, `locked_at`, `last_error` |
| `ambikly_webhooks` | Outbound webhook subscriptions | `id`, `name`, `url`, `secret`, `events`, `active`, `last_fired_at`, `last_status`, `failure_count` |
| `ambikly_webhook_deliveries` | Delivery attempt log | `id`, `webhook_id`, `event`, `status_code`, `duration_ms`, `succeeded`, `attempt`, `request_summary`, `response_summary`, `error`, `processed_at` |
| `ambikly_addons` | Pro add-on state and settings | `id`, `slug`, `version`, `enabled`, `settings`, `installed_at`, `updated_at` |
| `ambikly_audit_log` | Append-only audit trail of staff actions | `id`, `user_id`, `user_login`, `action`, `object_type`, `object_id`, `summary`, `changes`, `ip_hash`, `user_agent`, `created_at` |
| `ambikly_migration_map` | Store migrator: old-store id to Ambikly id, so a re-run skips what it already imported | `id`, `source`, `object_type`, `source_key`, `target_id` (UNIQUE on `source`, `object_type`, `source_key`) |
| `ambikly_redirects` | Store migrator: 301 redirects from the old store's URLs | `id`, `old_path` (UNIQUE), `object_type`, `target_id`, `source` |

A product's own attribute options stay in `ambikly_product_attributes` and `ambikly_product_attribute_values`; a row there links to the library through `global_id` / `term_id`.

Saved list views (the filter sets staff save on the Orders and Customers lists) are not a table: they are stored per user in the `ambikly_order_views` and `ambikly_customer_views` user meta.

`ambikly_jobs` has no `completed` status. A job that succeeds is deleted; only failed and in-flight rows persist. See [Addon SDK](/developers/addon-sdk#the-job-queue).

### Add-on tables

Pro add-ons create tables of their own with `dbDelta()` when they are enabled. Those are outside the 58 counted above. Ambikly Pro 1.2.5 ships 23:

| Add-on | Tables |
|---|---|
| Abandoned Cart Recovery | `ambikly_abandoned_events` |
| Advanced Shipping | `ambikly_shipping_rules` |
| Advanced Variations | `ambikly_attribute_swatches` |
| Affiliate System | `ambikly_affiliates`, `ambikly_affiliate_visits`, `ambikly_commissions`, `ambikly_affiliate_payouts` |
| Frequently Bought Together (`ai-recommendations`) | `ambikly_reco_pairs` |
| CRM Sync | `ambikly_crm_sync_log` |
| Download Analytics | `ambikly_download_log` |
| Flash Sales | `ambikly_flash_sales`, `ambikly_flash_campaigns` |
| Integrations | `ambikly_integration_access` |
| Software Licensing Pro | `ambikly_license_activations` |
| Loyalty Points | `ambikly_loyalty_ledger` |
| Multi-Currency | `ambikly_currency_prices`, `ambikly_order_currency` |
| Multi-vendor | `ambikly_vendors`, `ambikly_vendor_earnings` |
| Popup Campaigns | `ambikly_popup_leads` |
| Post-purchase Upsells | `ambikly_upsell_offers` |
| Shipment Tracking | `ambikly_shipments` |
| Store Credit Wallet | `ambikly_store_credit` |

Live Shipping Rates & Labels creates no table: each label it buys is kept in the order's `meta` column under `shippo_labels`, with its carrier, service, tracking number, cost, the provider and mode it was bought in, and its state.

Several Pro features — subscriptions, gift cards, wishlists, dynamic pricing, order bumps, bundles — store their data in core tables listed above (marked <span class="pro-pill">PRO</span>), which the free core creates whether or not Pro is installed.

## Migrations

### How `Schema::migrate()` works

`Schema::migrate()` does four things in order:

1. Runs every `CREATE TABLE` statement through `dbDelta()`. `dbDelta` creates a missing table and adds missing columns to an existing one, so the statements are also the migration.
2. Runs explicit passes for changes `dbDelta` cannot make — `extendProductsTable()` (which also adds the products' `created_at` index in 2.25.0, so the admin list reads newest first without sorting the whole table), `extendOrderItemsTable()`, `extendOrdersTable()`, `extendCartsTable()` and `extendPricingPlansTable()` add columns and indexes (one of them drops the obsolete `order_code` column, which `dbDelta` would never remove on its own), and `linkProductAttributesToLibrary()` links product attributes to the shared attribute library.
3. Creates the audit log table through `AuditLog::install()`.
4. Writes `Schema::DB_VERSION` into the `ambikly_db_version` option, then seeds default settings (`Defaults::seed()`).

`Schema::maybe_migrate()` compares the stored option against `Schema::DB_VERSION` with `version_compare()` and only runs when the stored version is lower. The whole thing is idempotent.

### When migrations run

| Trigger | Runs |
|---|---|
| Plugin activation | Both owners — `Install::create_tables()`, then `Schema::migrate()` |
| `admin_init` | `Install::maybe_create_tables()` and `Schema::maybe_migrate()` |
| `plugins_loaded` (priority 20) | `Install::maybe_create_tables()` and `Schema::maybe_migrate()` |
| `wp ambikly upgrade-db` | `Schema::migrate()` |

### The shared version option

Both owners read and write the **same** option, `ambikly_db_version`, from different version numbers — `Install` writes `1.2.1`, `Schema` writes `2.26.0`.

Because `Schema`'s number is the higher of the two and runs after activation, the option normally holds `2.26.0`, which is greater than `1.2.1`. `Install::create_tables()` never lowers the option: it writes `1.2.1` only when the stored value is below that. `Install::maybe_create_tables()` therefore sees a version that is already ahead of its own and **never fires again** on a site that has run `Schema::migrate()` even once.

The consequences you need to know:

- A change to an `Install`-owned table cannot be shipped by bumping `Install::DB_VERSION` alone. `Install`'s gate will not open.
- The plugin works around this for at least one index. `ensure_variation_sku_unique_key()` is public and idempotent — it short-circuits on its own `SHOW INDEX` check — and `ProductVariationsController` calls it directly on route registration rather than relying on `create_tables()`, precisely because `create_tables()` never fires again.
- `wp ambikly upgrade-db` only calls `Schema::migrate()`. It does not run `Install::create_tables()`.

::: tip `ambikly_categories` is repaired in place
When it runs, `create_tables()` inspects `ambikly_categories` with `DESCRIBE`. If the table exists but is missing any of its 13 expected columns, it logs the missing names to the PHP error log and lets `dbDelta()` add them in place; existing rows are kept. Earlier versions dropped and recreated the table in this case — that is no longer so. Missing columns on the products table are likewise added with `ALTER TABLE`.
:::

### Running a migration manually

```bash
wp ambikly upgrade-db
```

Or from PHP, on a site where you need `Install` to run too:

```php
\Ambikly\Database\Install::create_tables();  // see the warning above
\Ambikly\Database\Schema::migrate();
```

## Teardown

### Deactivation

Deactivating Ambikly removes nothing. Tables, options, roles and customer data are all left intact. The scheduled events — the job queue tick, cart pruning, pending gateway order expiry and the other `ambikly_*` cron hooks — are unscheduled; that is the only change.

### Uninstall

Deleting the plugin through <span class="screen-path">Plugins → Delete</span> runs `uninstall.php`, which checks one option first:

```php
$advanced = get_option('ambikly_settings_advanced', []);
$removeData = get_option('ambikly_remove_data_on_uninstall', false)
    || (is_array($advanced) && !empty($advanced['removeDataOnUninstall']));
if (!$removeData) {
    return;
}
```

**It defaults to off.** The admin control is <span class="screen-path">Ambikly → Settings → Advanced</span> ("remove all data on uninstall"), which also writes the `ambikly_remove_data_on_uninstall` option. An ordinary plugin delete therefore leaves every table and every row in place. From the command line:

```bash
wp option update ambikly_remove_data_on_uninstall 1
wp plugin uninstall ambikly
```

When the option is truthy, uninstall removes:

| Removed | How |
|---|---|
| All 58 tables | `Install::drop_tables()` and `Schema::drop_all()`, the two authoritative lists |
| The Store Manager and Support Agent roles, and every custom store role | `Capabilities::removeRoles()` and `StoreRoles::removeAll()` |
| Every `ambikly_%` option | Direct query against `wp_options`, then `delete_option()` on each |
| Every `_transient_ambikly_%` transient | Same approach |
| The `ambikly_customer_id`, `ambikly_order_views` and `ambikly_customer_views` user meta | `delete_metadata()` across all users |
| Every scheduled `ambikly_*` event | `wp_unschedule_hook()` |

On multisite the routine runs once per site, and each site's own opt-in decides whether that site's data goes.

Roles are removed on uninstall rather than on deactivation, so a temporary deactivation does not strip Store Manager assignments from your staff accounts.

::: warning Pro add-on tables go with Ambikly Pro's own uninstall
Deleting Ambikly Pro with the same opt-in on drops every `{prefix}ambikly_*` table the free core does not own — so the 23 add-on tables, and any table a third-party add-on created with the `ambikly_` prefix — plus the `ambikly_pro_*` options. The free core's 58 tables are never touched by Pro. If the free core was deleted first, it leaves the `ambikly_pro_remove_data_on_uninstall` note so a later Pro delete still honors the opt-in. `Addon::uninstall()` itself is not called by `AddonManager`.
:::

## Querying Ambikly data

### Prefer the models

`Ambikly\Models\*` classes wrap most tables with `find()`, `create()`, `save()` and `delete()`, and cache reads through the WP object cache.

```php
use Ambikly\Models\Order;

$order = Order::find(1044);
if ($order) {
    echo $order->order_number;
    foreach ($order->items() as $item) {
        echo $item['name'] . ' × ' . $item['quantity'];
    }
}
```

### Raw `$wpdb`

For reporting and bulk work, query directly. Always `prepare()`.

```php
global $wpdb;

// Revenue by month for the last year, excluding non-counting statuses.
$rows = $wpdb->get_results($wpdb->prepare(
    "SELECT DATE_FORMAT(created_at, '%%Y-%%m') AS month,
            COUNT(*)                          AS orders,
            SUM(total - total_refunded)       AS revenue
       FROM {$wpdb->prefix}ambikly_orders
      WHERE status NOT IN ('cancelled', 'refunded', 'failed')
        AND created_at >= %s
   GROUP BY month
   ORDER BY month DESC",
    gmdate('Y-m-d H:i:s', strtotime('-1 year'))
), ARRAY_A);
```

Note the doubled `%%` — `$wpdb->prepare()` treats a single `%` as a placeholder, so any literal percent in your SQL (including inside `DATE_FORMAT` and `LIKE`) must be escaped.

```php
// Best-selling products in a date range.
$top = $wpdb->get_results($wpdb->prepare(
    "SELECT oi.product_id, oi.name, SUM(oi.quantity) AS units
       FROM {$wpdb->prefix}ambikly_order_items oi
       JOIN {$wpdb->prefix}ambikly_orders o ON o.id = oi.order_id
      WHERE o.status NOT IN ('cancelled', 'refunded', 'failed')
        AND o.created_at BETWEEN %s AND %s
   GROUP BY oi.product_id, oi.name
   ORDER BY units DESC
      LIMIT 10",
    '2026-01-01 00:00:00',
    '2026-03-31 23:59:59'
), ARRAY_A);
```

```php
// Search safely with esc_like().
$term = '%' . $wpdb->esc_like($input) . '%';
$products = $wpdb->get_results($wpdb->prepare(
    "SELECT id, name, sku, price
       FROM {$wpdb->prefix}ambikly_products
      WHERE status = 'published'
        AND (name LIKE %s OR sku LIKE %s OR short_description LIKE %s)
      LIMIT 50",
    $term, $term, $term
), ARRAY_A);
```

### Always call `forgetCached()` after a raw write

`Model::find()` caches its reads through the WP object cache. Only `save()` and `delete()` invalidate that cache. A raw `$wpdb->update()` or `$wpdb->query()` that bypasses the model leaves a stale row in the cache, and the next `find()` returns the pre-write values — silently, and for the lifetime of the cache entry. On a site with persistent object caching (Redis, Memcached) that can be a long time.

```php
global $wpdb;

// A conditional UPDATE, done raw for atomicity.
$wpdb->query($wpdb->prepare(
    "UPDATE {$wpdb->prefix}ambikly_products
        SET stock_quantity = stock_quantity - %d
      WHERE id = %d AND stock_quantity >= %d",
    $qty, $productId, $qty
));

// Required. Without this, Product::find($productId) serves the old row.
\Ambikly\Models\Product::forgetCached($productId);
```

The plugin follows the same rule everywhere it writes raw for atomicity — stock reservation, coupon usage, gift card balances, company credit and the job queue's `claim()`. Follow it in your own code.

### Atomic updates, not read-then-write

Anywhere a shared counter is decremented — stock, coupon usage, gift card balance, company credit — Ambikly uses a single conditional `UPDATE ... WHERE remaining >= %d` rather than reading a value, checking it in PHP, and writing it back. Two concurrent requests can both pass a PHP-side check and both write; only one can win a conditional `UPDATE`.

Use the same pattern in your own code, and check the affected-row count:

```php
$claimed = $wpdb->query($wpdb->prepare(
    "UPDATE {$wpdb->prefix}ambikly_gift_cards
        SET current_balance = current_balance - %f
      WHERE id = %d AND current_balance >= %f",
    $amount, $cardId, $amount
));

if ($claimed < 1) {
    // Somebody else spent it first. Do not proceed.
}
```

### Character set and collation

Every table is created with `$wpdb->get_charset_collate()`, so it matches the site's own configuration — normally `utf8mb4_unicode_520_ci` on a modern install. Long `varchar` columns that carry an index use a prefix length (`KEY name (name(191))`) to stay under InnoDB's index size limit.

## Next

[Template overrides](/developers/templates) covers what you can and cannot change from a theme.
