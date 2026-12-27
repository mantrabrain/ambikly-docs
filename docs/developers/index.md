---
title: Developer overview
description: "How to extend Ambikly 1.2.5 — the REST API, AI agent abilities and MCP, hooks and filters, webhooks, WP-CLI, the Pro Addon SDK, custom payment gateways and the durable job queue."
prev:
  text: All add-ons
  link: /addons/
next:
  text: REST API
  link: /developers/rest-api
---

# Developer overview

Ambikly is built to be extended from PHP and from JavaScript. Every store screen in the admin is a React app talking to a documented REST API, every meaningful store event fires a WordPress action, and the paid tier is itself built on the same public Addon SDK you can write against.

This section is the reference for that surface. It assumes you write PHP for WordPress and are comfortable with `add_action`, `add_filter` and `$wpdb`.

## What is extensible

| Surface | Use it for | Reference |
|---|---|---|
| REST API | Reading and writing products, orders, customers, coupons, carts from anywhere | [REST API](/developers/rest-api), [Endpoint reference](/developers/endpoints) |
| Actions and filters | Reacting to store events, changing values in flight | [Hooks & filters](/developers/hooks) |
| AI agents (MCP) | Letting Claude, ChatGPT, Cursor and other MCP clients work with the store | [AI agents and MCP](/developers/ai-agents) |
| Outbound webhooks | Pushing store events to an external service over HTTP | [Webhooks](/developers/webhooks) |
| WP-CLI | Database upgrades, migrations, CSV export, stock changes, recomputing totals | [WP-CLI](/developers/wp-cli) |
| Payment gateway API | Adding a payment method to checkout | [Payment gateway API](/developers/payment-gateways) |
| Addon SDK <span class="pro-pill">PRO</span> | Packaging a feature with settings, lifecycle and a license gate | [Addon SDK](/developers/addon-sdk) |
| Job queue | Background work that must survive a failed attempt | [Addon SDK](/developers/addon-sdk#the-job-queue) |
| Templates | Overriding the product card, email, invoice and packing slip templates from a theme | [Template overrides](/developers/templates) |

<div class="ak-cards">
<a class="ak-card" href="/developers/rest-api"><span class="ak-card__icon">🔌</span><h3>REST API</h3><p>Authentication, the response envelope, pagination and error codes.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/endpoints"><span class="ak-card__icon">📋</span><h3>Endpoint reference</h3><p>Every route in both namespaces, with its permission callback.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/ai-agents"><span class="ak-card__icon">🤖</span><h3>AI agents and MCP</h3><p>32 store abilities, the MCP server and the two-step refund.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/hooks"><span class="ak-card__icon">🪝</span><h3>Hooks &amp; filters</h3><p>All 267 <code>ambikly_</code> hooks in the free core, with arguments.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/webhooks"><span class="ak-card__icon">📡</span><h3>Webhooks</h3><p>13 events, the signed JSON envelope and the retry schedule.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/wp-cli"><span class="ak-card__icon">⌨️</span><h3>WP-CLI</h3><p>Five commands for upgrades, migrations, export, stock and totals.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/database"><span class="ak-card__icon">🗄️</span><h3>Database schema</h3><p>Every table, the migration mechanism and safe querying.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/templates"><span class="ak-card__icon">📄</span><h3>Template overrides</h3><p>The seven templates a theme can override, and what it cannot.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/payment-gateways"><span class="ak-card__icon">💳</span><h3>Payment gateway API</h3><p>The abstract class, PaymentResult and a working example.</p><span class="ak-card__cta">Read more →</span></a>
<a class="ak-card" href="/developers/addon-sdk"><span class="ak-card__icon">🧩</span><h3>Addon SDK</h3><p>The Pro add-on base class, settings schema and lifecycle.</p><span class="ak-card__cta">Read more →</span></a>
</div>

## Architecture in brief

Ambikly ships as two plugins. The free core (`ambikly`) is a complete store on its own. Ambikly Pro (`ambikly-pro`) is a container for 42 optional add-ons behind one license. It requires the free core and refuses to load with an Ambikly older than `1.2.5`.

Four architectural decisions shape everything else:

**Own tables, not custom post types.** Products, orders, customers, carts and everything else live in dedicated `{wp_prefix}ambikly_*` tables. There is no `WP_Query`, no `get_post_meta`, no post type registration. Read store data through the REST API, through the model and repository classes, or with `$wpdb`. See [Database schema](/developers/database).

**The storefront is server-rendered PHP.** Shop, product, cart, checkout and account markup is generated in PHP and output by blocks, shortcodes and page-builder widgets. It is styled with CSS and adjusted through `ambikly_*` filters and actions. It is not a full template hierarchy: a theme can override the product card, the email templates, the invoice and the packing slip. See [Template overrides](/developers/templates) for what is and is not overridable.

**The admin is React over REST.** Everything under <span class="screen-path">Ambikly</span> in wp-admin is a single-page React app that calls the same REST endpoints you can call. Nothing the admin does is private to it, which is why the endpoint reference doubles as the admin's own API contract.

**Background work goes through a durable queue.** Outbound webhook delivery — and anything an add-on chooses to enqueue — runs through `ambikly_jobs`, with retries, exponential backoff and operator-visible failures, rather than an inline HTTP call or a bare `wp_schedule_event`.

### Versions

| Component | Version | Requires |
|---|---|---|
| Ambikly (free core) | 1.2.5 | WordPress 5.4+, PHP 7.4+. Tested with WordPress 7.2 and PHP 7.4 to 8.5 |
| Ambikly Pro | 1.2.5 | Ambikly 1.2.5+, WordPress 5.4+, PHP 7.4+, a valid license |

The database schema version is `2.26.0` (`Schema::DB_VERSION`), and the base tables installer is at `1.2.1`. The AI agent abilities need WordPress 6.9+ for the Abilities API. The rest of the store runs on 5.4+.

Neither plugin has a PHP build step. Both load a committed `vendor/autoload.php` that contains only the Composer runtime — there are no runtime Composer packages to install.

### Roles and capabilities

Ambikly adds two roles and three capabilities. Everything on the following pages that says "Store Manager" or "Support Agent" means these roles.

| Capability | Held by | Grants |
|---|---|---|
| `ambikly_manage_store` | Administrator, Store Manager (`ambikly_store_manager`) | Full read and write on store operations |
| `ambikly_view_store` | Administrator, Store Manager, Support Agent (`ambikly_support_agent`) | Read-only store access |
| `ambikly_manage_finance` | Administrator, plus anyone given finance access | Operations that create or release money: store credit, loyalty points, gift card balances, payouts, refunds by an AI agent, 100% discounts |

Settings → Team & Roles gives these roles to existing users and creates custom roles with view or manage access per area. See [REST API](/developers/rest-api#capabilities-and-permission-callbacks). Settings, payments, webhook configuration, team and roles, file storage, system status, the audit log, import/export, email templates and the setup wizard stay on `manage_options`. Roles are removed on uninstall, not on deactivation, so a temporary deactivation does not strip role assignments from your staff accounts.

### Numbers worth knowing

| Thing | Count |
|---|---|
| REST routes | 353: `ambikly/v1` 207, `ambikly-pro/v1` 146 with every add-on on |
| AI agent abilities | 32, on the WordPress Abilities API and the MCP server at `/wp-json/ambikly/mcp` |
| `ambikly_` hooks in the free core | 267 named (63 actions, 204 filters), plus 4 dynamic patterns |
| Database tables | 58 in the free core, across two schema owners, plus 23 created by Pro add-ons |
| Payment gateways | 13 in the free core, plus 4 as Pro add-ons (Square, Authorize.Net, Paddle, Airwallex) |
| Webhook events | 13 |
| WP-CLI commands | 8 |
| Gutenberg blocks / shortcodes | 65 / 9 in the free core, plus 12 blocks that appear while their Pro add-on is on |
| Pro add-ons | 42, on one license |

## Conventions

**Namespaces.** The free core is PSR-4 under `Ambikly\` mapped to `src/`. Pro is `AmbiklyPro\` mapped to its own `src/`, with add-ons at `AmbiklyPro\Addons\{PascalCase}\Addon`. There is no build step for PHP: both plugins load a committed `vendor/autoload.php` with no runtime Composer packages.

**The `ambikly_` prefix.** Every hook name, option name, database table, REST namespace, block name and capability starts with `ambikly_` (or `ambikly/` for blocks and routes, `ambikly-pro/` for Pro routes and Pro's currency switcher block). Use your own prefix for your own hooks; do not add new `ambikly_`-prefixed hooks from third-party code.

**Capabilities, not `manage_options`.** Store operations are gated on `ambikly_manage_store` and `ambikly_view_store` so the Store Manager and Support Agent roles work. Reserve `manage_options` for genuinely administrative surfaces — settings, payments, webhooks, import/export.

**Prepared statements.** Every query against an Ambikly table uses `$wpdb->prepare()`. Never interpolate a variable into SQL.

### Where to put your code

Put custom code in a small plugin of your own, not in your theme's `functions.php`. A theme switch should not take your store integration with it, and a theme update should not overwrite it.

```php
<?php
/**
 * Plugin Name: Acme Store Customizations
 * Description: Site-specific Ambikly customizations.
 */

if (!defined('ABSPATH')) {
    exit;
}

add_action('ambikly_order_paid', function ($order) {
    // $order is an \Ambikly\Models\Order
    error_log('Order ' . $order->order_number . ' was paid: ' . $order->total);
});
```

Load it after Ambikly. Ambikly's own classes are available from `plugins_loaded` onward; hook registration at the top level of your plugin file is fine because `add_action` only records a callback.

::: warning Do not edit the plugin directly
Changes to files inside `wp-content/plugins/ambikly` or `wp-content/plugins/ambikly-pro` are lost on the next update. Everything on the following pages exists so you do not have to.
:::

### Picking the right extension point

| You want to | Reach for |
|---|---|
| React to something happening in the store, in PHP | An action — [Hooks & filters](/developers/hooks) |
| Change a value before it is used | A filter — [Hooks & filters](/developers/hooks) |
| Tell an external system about store events | A [webhook](/developers/webhooks). It already signs and retries |
| Read or write store data from outside WordPress | The [REST API](/developers/endpoints) with an Application Password |
| Let an AI assistant run the store | The [abilities and MCP server](/developers/ai-agents) |
| Add a payment method | A [payment gateway](/developers/payment-gateways) |
| Add markup to the storefront | A filter, a block attribute, CSS, or a [product card override](/developers/templates) |
| Change a transactional email | An [email filter or a theme template override](/developers/templates) |
| Do background work that must not be lost | The [job queue](/developers/addon-sdk#the-job-queue) |
| Package all of the above with settings and a UI | The [Addon SDK](/developers/addon-sdk) |

Prefer a hook to a template copy. A hook keeps working across updates; a copied template silently freezes at the version you copied it from.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">The Addon SDK</span></div>
  <p class="pro-callout__desc">Ambikly Pro's 42 add-ons are all written against the same public <code>Addon</code> base class you can extend — settings schema, enable/disable lifecycle, per-add-on storage and REST routes included.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>

## Next

Start with the [REST API](/developers/rest-api) for authentication and the response envelope, then the [Endpoint reference](/developers/endpoints) for the routes themselves.
