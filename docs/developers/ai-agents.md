---
title: AI agents and MCP
description: The 32 store abilities Ambikly registers on the WordPress Abilities API, the MCP server at /wp-json/ambikly/mcp, the permission check behind each ability and the two-step refund.
prev:
  text: Endpoint reference
  link: /developers/endpoints
next:
  text: Hooks & filters
  link: /developers/hooks
---

# AI agents and MCP

Ambikly 1.2.0 registers 32 store **abilities** on the WordPress Abilities API. With the official WordPress MCP Adapter plugin installed, they become MCP tools that Claude, ChatGPT, Cursor and other MCP clients can call. An agent can look up products, orders, customers, coupons, reviews and sales figures. It can also create and update products and coupons, move an order along, write notes and refund an order.

The code is in `src/AI/Abilities.php` in the free core.

## Requirements

| Piece | Needed for | Notes |
|---|---|---|
| WordPress 6.9 or newer | The Abilities API itself | On older WordPress, `wp_register_ability()` does not exist and none of this code runs. The rest of the store works as usual |
| The WordPress MCP Adapter plugin | Exposing the abilities as MCP tools | When it is active, Ambikly also creates its own MCP server (see below) |
| Settings → Advanced → **Let AI agents work with the store** | Turning the abilities on or off | On by default |
| A WordPress user with an Application Password | Authenticating the agent | The agent can do only what that user can do |

You can also switch the whole set off in code:

```php
add_filter('ambikly_abilities_enabled', '__return_false');
```

## The MCP server

When the MCP Adapter fires `mcp_adapter_init`, Ambikly creates a dedicated server with the ID `ambikly` that lists only the store's abilities:

```
https://example.com/wp-json/ambikly/mcp
```

The adapter's own default server lists the same abilities too, so you can use either one. If an adapter version uses a different `create_server()` signature, Ambikly skips its own server (and logs why when `WP_DEBUG` is on), and the default server still lists the abilities.

The agent signs in as a WordPress user with an Application Password (<span class="screen-path">Users → Profile → Application Passwords</span>). Create a dedicated user with the narrowest role that does the job. A Support Agent can only read. A Store Manager can make changes but cannot refund unless you also give them finance access.

### Checking what a site offers

`GET /wp-json/ambikly/v1/settings/ai-agents/status` (needs `ambikly_view_store`) reports what the site supports, based on what it detects rather than on assumptions. It backs the AI agents panel under Settings → Advanced.

| Field | Meaning |
|---|---|
| `abilities_api` | WordPress has the Abilities API (6.9+) |
| `wp_version` | The WordPress version |
| `enabled` | The setting is on and no filter turned it off |
| `filtered_off` | The setting is on, but `ambikly_abilities_enabled` returned false |
| `registered` | The abilities are in the Abilities registry right now |
| `mcp_adapter` | The MCP Adapter plugin is running |
| `mcp_url` | `rest_url('ambikly/mcp')` when the adapter runs and abilities are on, otherwise empty |
| `profile_url` | Where to create an Application Password |
| `abilities` | One entry per ability: `name`, `label`, `description`, `kind` (`read`, `add` or `change`), `two_step`, and `allowed` (whether the user asking may use it) |

## Permissions

Every ability calls the store's own `ambikly/v1` REST route inside the same request, through `rest_do_request()`. It goes through the same validation, permission callbacks, audit log entries, emails and hooks as the admin screens. An agent never gets more access than its WordPress user has in the admin.

Before an ability runs, it also checks a staff capability:

| Kind | Capability checked | Who passes by default |
|---|---|---|
| Read | `ambikly_view_store` (or `ambikly_manage_store`) | Administrator, Store Manager, Support Agent |
| Add or change | `ambikly_manage_store` | Administrator, Store Manager |
| Refund | `ambikly_manage_finance`, through `Capabilities::currentUserCanManageFinance()` | Administrator only, unless finance access is granted |

Administrators (`manage_options`) pass the read and change checks. Custom store roles (Settings → Team & Roles) apply too: a custom role reaches only the areas it has been given.

Each ability carries the Abilities API annotations `readonly`, `destructive` and `idempotent`. MCP clients use them to decide which tool calls need the user's approval.

## The 32 abilities

| Ability | Reads or changes | Capability | REST route it runs |
|---|---|---|---|
| `ambikly/get-store-info` | Reads the store name, URL, currency, country, timezone, page links, product, order, customer and pending-review counts, version, and whether Pro is active | View | (direct read) |
| `ambikly/list-products` | Reads products (search, category, status, type, sort, paging) | View | `GET /products` |
| `ambikly/get-product` | Reads one product in full | View | `GET /products/{id}` |
| `ambikly/create-product` | Adds a product, saved as a draft unless `status` is `published` | Manage | `POST /products` |
| `ambikly/update-product` | Changes the given fields of a product | Manage | `PUT /products/{id}` |
| `ambikly/list-product-variations` | Reads a variable product's variations | View | `GET /products/{id}/variations` |
| `ambikly/list-stock` | Reads stock levels, with filters for low and sold-out items | View | `GET /inventory` |
| `ambikly/update-stock` | Sets units, stock tracking or stock status for a product or variation. The change is recorded in the stock history | Manage | `POST /inventory` |
| `ambikly/list-categories` | Reads categories | View | `GET /categories` |
| `ambikly/create-category` | Adds a category, optionally under a parent | Manage | `POST /categories` |
| `ambikly/list-orders` | Reads orders (status, payment status, customer, dates, search) | View | `GET /orders` |
| `ambikly/get-order` | Reads one order in full | View | `GET /orders/{id}` |
| `ambikly/list-order-statuses` | Reads the order status vocabulary | View | `GET /orders/statuses` |
| `ambikly/update-order-status` | Moves an order to another status, with an optional note. The customer gets that status's email | Manage | `POST /orders/{id}/status` |
| `ambikly/add-order-note` | Adds a private or customer-visible note to an order | Manage | `POST /orders/{id}/notes` |
| `ambikly/resend-order-email` | Sends an order email again: `receipt`, `status`, `link` (payment link) or `payment` | Manage | `POST /orders/{id}/resend-email` |
| `ambikly/list-order-notes` | Reads an order's history and notes | View | `GET /orders/{id}/notes` |
| `ambikly/refund-order` | Refunds money, in two steps (see below) | Finance | `POST /orders/{id}/refund` |
| `ambikly/list-customers` | Reads customers | View | `GET /customers` |
| `ambikly/get-customer` | Reads one customer | View | `GET /customers/{id}` |
| `ambikly/list-customer-orders` | Reads a customer's orders | View | `GET /customers/{id}/orders` |
| `ambikly/add-customer-note` | Adds a private note to a customer | Manage | `POST /customers/{id}/notes` |
| `ambikly/list-coupons` | Reads coupons | View | `GET /coupons` |
| `ambikly/get-coupon` | Reads one coupon | View | `GET /coupons/{id}` |
| `ambikly/create-coupon` | Adds a coupon. A 100% discount also needs finance access | Manage | `POST /coupons` |
| `ambikly/update-coupon` | Changes the given fields of a coupon; `status: inactive` switches it off | Manage | `PUT /coupons/{id}` |
| `ambikly/list-reviews` | Reads reviews (status, product, search) | View | `GET /reviews` |
| `ambikly/moderate-review` | Approves, holds, marks as spam or trashes a review, and posts or removes the store's public reply | Manage | `PUT /reviews/{id}` |
| `ambikly/get-sales-summary` | Reads revenue, orders, average order value, refunds and customers for a date range | View | `GET /reports/summary` |
| `ambikly/get-sales-by-day` | Reads revenue and order count per day | View | `GET /reports/sales-by-day` |
| `ambikly/get-top-products` | Reads best sellers by revenue | View | `GET /reports/top-products` |
| `ambikly/get-order-status-breakdown` | Reads order counts per status | View | `GET /reports/status-breakdown` |

List abilities return `items`, `total`, `page`, `per_page` and `total_pages`. `per_page` is at most 100 and defaults to 20. Date ranges are `from` and `to` as `YYYY-MM-DD`, and default to the last 30 days.

## Two-step refunds

`ambikly/refund-order` never refunds on the first call.

1. **Call it without `confirmation_code`.** It checks the order and the amount, refunds nothing, and returns what would happen: the order total, the amount already refunded, the refund amount, the currency, the payment method, a `confirmation_code` and `expires_in_minutes` (10).
2. **Show that to the user, then call again with the code.** The refund then runs through `POST /orders/{id}/refund`, with the reason you pass or "Refunded by an AI agent".

The code is an HMAC of the order, the amount, the user and a 10-minute time window. It works only for the same order, amount and WordPress user. A code from the previous window is still accepted, so a code made just before the window changes keeps working. A wrong or expired code returns `403 ambikly_refund_code`.

An order paid through an online gateway (a card or wallet) is refused with `403 ambikly_gateway_refund_blocked`. Refund those in the admin, where Ambikly asks the payment provider to return the money. Orders paid with an offline method are allowed: `cheque`, `bank_transfer`, `cod`, `net_terms` and `manual`, a list you can change with the `ambikly_offline_payment_gateways` filter. To let agents refund gateway payments too:

```php
add_filter('ambikly_abilities_allow_gateway_refunds', function ($allow, $order) {
    return $order->payment_method === 'stripe';
}, 10, 2);
```

## Adding or changing abilities

Every definition passes through the `ambikly_abilities` filter before it is registered. Each entry is keyed by ability name and has `label`, `description`, `cap`, `input` (JSON Schema properties), `required`, `readonly`, `destructive`, `idempotent` and `run` (a callable that receives the input array).

```php
add_filter('ambikly_abilities', function (array $defs) {
    unset($defs['ambikly/create-coupon']); // never let agents create coupons

    $defs['acme/count-low-stock'] = [
        'label' => 'Count low stock',
        'description' => 'How many tracked items are running low.',
        'cap' => 'ambikly_view_store',
        'input' => [],
        'readonly' => true, 'destructive' => false, 'idempotent' => true,
        'run' => function () {
            $res = \Ambikly\AI\Abilities::rest('GET', '/inventory', ['stock' => 'low', 'per_page' => 1]);
            return is_wp_error($res) ? $res : ['low' => $res['total'] ?? 0];
        },
    ];
    return $defs;
});
```

`Abilities::rest($method, $route, $params)` runs an `ambikly/v1` route inside the request and returns its `data`, or a `WP_Error`. Abilities you add are registered in the `ambikly` category and are also listed on the `ambikly` MCP server.

## Related hooks

| Hook | Type | Purpose |
|---|---|---|
| `ambikly_abilities_enabled` | filter | Turn all abilities off or on (after the Settings switch) |
| `ambikly_abilities` | filter | Add, remove or change ability definitions |
| `ambikly_abilities_allow_gateway_refunds` | filter | `($allow, $order)`: let an agent refund an online-gateway payment |
| `ambikly_offline_payment_gateways` | filter | Payment methods whose refunds are treated as offline |
| `ambikly_user_can_manage_finance` | filter | Widen or narrow who passes the finance check |

For the store owner's side (the AI agents card under Settings → Advanced and connecting a client step by step), see [AI agents & MCP](/ai-agents).
