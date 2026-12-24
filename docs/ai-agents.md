---
title: AI agents & MCP
description: Connect Claude, ChatGPT, Cursor or another MCP client to your store. 32 abilities on the WordPress Abilities API, the store's MCP address, the AI agents card under Settings → Advanced, permissions and two-step refunds.
prev:
  text: Settings reference
  link: /settings
next:
  text: What Pro adds
  link: /pro
---

# AI agents & MCP

Ambikly 1.2.0 gives AI agents **32 abilities** on WordPress's Abilities API. They cover looking up and changing products, stock, orders, customers, coupons, reviews and sales figures. With the official **WordPress MCP adapter** plugin installed, any MCP client (Claude, ChatGPT, Cursor and others) can use them as tools. You can ask an agent "which products are low on stock?", "mark order 1042 completed with a note" or "how did last month compare?" and it does the work in your store.

The abilities are in the free plugin. They need **WordPress 6.9 or later**, which is when WordPress added the Abilities API. On older WordPress, none of this runs and the rest of the store is unaffected.

## What an agent can and cannot do

An agent always works **as one of your team**: the WordPress user whose application password it signs in with. Every ability runs the store's own REST route inside the request, with the same checks, validation, audit log entries, emails and hooks as the admin screens. An agent can do what that person can do in the admin, and never more.

| To | The person needs |
|---|---|
| Use any read ability | Store access (view or manage), or administrator |
| Use any change ability | Manage store permission, or administrator |
| Refund an order | The finance permission ("Also allow finance work" under <span class="screen-path">Settings → Team &amp; roles</span>) |

Each ability also carries the Abilities API annotations (read-only, destructive, idempotent). MCP clients use them to decide what they may run on their own and what to ask you about first. Reads run without asking. Changes ask for your approval in most clients.

### Refunds take two steps

A refund is never one call:

<ol class="step-list">
  <li>The agent calls <strong>Refund order</strong> without a code. Nothing is refunded. It gets back what would be refunded and a <code>confirmation_code</code>.</li>
  <li>It shows you the refund and asks you to confirm.</li>
  <li>Only then does it call again with the code, and the refund is made.</li>
</ol>

The code works for **ten minutes**, for that person, that order and that amount only. A wrong or expired code is refused with "That confirmation code is wrong or has expired."

Card and wallet payments taken through an online gateway are **not** refunded by an agent. Refund those from the order screen in the admin (see [Refunds](/refunds)). A developer can allow gateway refunds by agents with the `ambikly_abilities_allow_gateway_refunds` filter.

## The AI agents card

Go to <span class="screen-path">Ambikly → Settings → Advanced</span> (administrators only). The **AI agents** card holds everything in one place.

| Item | What it shows |
|---|---|
| **Let AI agents work with the store** | The switch. On by default. Turn it off and agents are offered none of the store's abilities. Save with **Save changes**. |
| **WordPress Abilities API** | Available, with your WordPress version, or "Needs WordPress 6.9 or later; this site runs …". |
| **Store abilities** | Offered, and how many of them your own role may use ("your role may use 32 of 32"). If they are not offered, it says why: waiting for the Abilities API, turned off above, or turned off in code by the `ambikly_abilities_enabled` filter. |
| **MCP adapter** | Active, or Not installed with a **Get the WordPress MCP adapter** link. |
| **Server address** | Shown while the adapter is active: the store's MCP address, with a copy button. |
| **Connect an agent** | The three steps below. |
| **Refunds take two steps** | A reminder of how refunds work. |
| **What an agent can do: 20 reads, 12 changes** | **Show all 32 abilities** opens the list, split into **Reads** and **Changes**. Each ability shows what it does. **Two steps** marks the refund, and **Not for your role** marks any your role cannot use. |

## Connect an agent

<ol class="step-list">
  <li><strong>Install the WordPress MCP adapter.</strong> Install and activate the WordPress MCP adapter plugin (from <a href="https://github.com/WordPress/mcp-adapter" target="_blank" rel="noopener">github.com/WordPress/mcp-adapter</a>). It turns the abilities into tools any MCP client can use. Once it is active, the card says "The WordPress MCP adapter is active: nothing to install."</li>
  <li><strong>Make an application password.</strong> Under <span class="screen-path">Users → Profile → Application passwords</span>, make one for the teammate the agent works as. The card links to it. The agent can do only what that person can do, so consider a teammate with a narrower role (see <a href="/roles">Roles &amp; permissions</a>) rather than an administrator.</li>
  <li><strong>Add the server to your AI client.</strong> In Claude, ChatGPT, Cursor or another MCP client, add the server address with that username and application password.</li>
</ol>

The store's own MCP server lists only Ambikly's abilities. Its address is:

```
https://example.com/wp-json/ambikly/mcp
```

Copy the exact address from the **Server address** row. It follows your site's REST URL, and on a site using plain permalinks it differs from the one above. The MCP adapter's own default server lists the store's abilities as well, beside any other plugin's.

<div class="ui-tip"><strong>Tip:</strong> Ask the agent to call <strong>Get store info</strong> first. It returns the store's name, currency and page links, so the agent quotes prices in the right currency.</div>

## The 32 abilities

Every ability is named `ambikly/<name>` and belongs to the **Ambikly store** category.

### Reads (20)

| Ability | Label | What it does |
|---|---|---|
| `ambikly/get-store-info` | Get store info | Store name, address, currency, page links and how many products, orders and customers it has |
| `ambikly/list-products` | List products | Search and list products with price, stock and status; filter by words in the name or SKU, category, status or type |
| `ambikly/get-product` | Get product | One product in full: prices, stock, images, category, variations and SEO fields |
| `ambikly/list-product-variations` | List product variations | A variable product's variations with their own price, SKU and stock |
| `ambikly/list-stock` | List stock levels | Stock of every tracked product and variation; "low" lists what is running low, "out" what is sold out |
| `ambikly/list-categories` | List categories | Product categories with IDs, parents and product counts |
| `ambikly/list-orders` | List orders | Recent orders with number, customer, total, status and payment status; filter by status, payment status, customer, dates or a search |
| `ambikly/get-order` | Get order | One order in full: items, addresses, totals, taxes, shipping, payments, refunds and history |
| `ambikly/list-order-statuses` | List order statuses | The statuses an order can have, with their labels |
| `ambikly/list-order-notes` | List order notes | Everything written on an order: status changes, payments, refunds and notes |
| `ambikly/list-customers` | List customers | Customers with name, email, order count and amount spent; search by name or email |
| `ambikly/get-customer` | Get customer | One customer: contact details, addresses, order totals and notes |
| `ambikly/list-customer-orders` | List customer orders | Every order a customer has placed, with number, status and total |
| `ambikly/list-coupons` | List coupons | Discount codes with their type, amount, limits, uses and dates |
| `ambikly/get-coupon` | Get coupon | One coupon in full |
| `ambikly/list-reviews` | List reviews | Product reviews with rating, text, author and status; filter by status or product |
| `ambikly/get-sales-summary` | Get sales summary | Revenue, orders, average order value, refunds and customers for a date range (default: last 30 days) |
| `ambikly/get-sales-by-day` | Get sales by day | Revenue and order count for each day of a date range |
| `ambikly/get-top-products` | Get top products | Best-selling products by revenue for a date range |
| `ambikly/get-order-status-breakdown` | Get order status breakdown | How many orders are in each status for a date range |

### Changes (12)

| Ability | Label | What it does |
|---|---|---|
| `ambikly/create-product` | Create product | Adds a product, saved as a draft unless its status is "published" |
| `ambikly/update-product` | Update product | Changes the given fields of a product (price, sale price, stock, description, status…); fields left out are kept |
| `ambikly/update-stock` | Update stock | Sets the stock of a product or one of its variations; the change is kept in the [stock history](/inventory) |
| `ambikly/create-category` | Create category | Adds a product category, optionally under a parent |
| `ambikly/update-order-status` | Update order status | Moves an order to another status with an optional note; the customer gets the email that status sends |
| `ambikly/add-order-note` | Add order note | Adds a private or customer note to an order |
| `ambikly/resend-order-email` | Resend order email | Sends the receipt, the current status email, the payment link for an unpaid order, or the payment confirmation again |
| `ambikly/refund-order` | Refund order | Refunds money on an order, in two steps (above). Needs the finance permission |
| `ambikly/add-customer-note` | Add customer note | Adds a private note to a customer, seen by the store team only |
| `ambikly/create-coupon` | Create coupon | Adds a discount code. A 100% discount needs the finance permission |
| `ambikly/update-coupon` | Update coupon | Changes the given fields of a coupon; status "inactive" switches it off |
| `ambikly/moderate-review` | Moderate review | Approves, holds, marks as spam or trashes a review, and can post the store's public reply |

## Turning it off

- **For the whole store:** turn off **Let AI agents work with the store** under <span class="screen-path">Settings → Advanced</span> and save.
- **In code:** `add_filter( 'ambikly_abilities_enabled', '__return_false' );`. The card then says the abilities were turned off in code.
- **For one person:** revoke their application password under their WordPress profile. The agent loses access at once.

Every change an agent makes is recorded like any other change by that person: in the order notes, the stock history and the [audit log](/settings#developer).

## Where to go next

- [Roles & permissions](/roles): give the agent's teammate only the areas it needs.
- [Settings reference](/settings): the rest of the Advanced screen.
- [AI agents and MCP for developers](/developers/ai-agents): the MCP server, permission checks, two-step refunds and the filters for adding abilities.
- [REST API](/developers/rest-api): the routes each ability runs.
