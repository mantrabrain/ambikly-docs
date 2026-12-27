---
title: Inventory & stock
description: How Ambikly tracks stock — managed and unmanaged products, thresholds, holding stock for unpaid orders, the Stock & prices grid, stock history, the atomic decrement that prevents overselling, and the low-stock alerts.
prev:
  text: Categories, tags & brands
  link: /categories
next:
  text: Back-in-stock alerts
  link: /stock-alerts
---

# Inventory & stock

Ambikly tracks stock per product and, for variable products, per variation. Stock moves when an order is **created**, not when it is paid, and comes back when an order is cancelled, fails or is fully refunded. This page covers every rule.

## Managed versus unmanaged stock

Each product row carries `manage_stock`, `stock_quantity` and `stock_status`.

| `manage_stock` | What decides availability | What happens on an order |
|---|---|---|
| On (default) | `stock_quantity > 0` | The quantity is decremented |
| Off | `stock_status` must be exactly `instock` | Nothing — the quantity is never touched |

Turn tracking off for anything you never run out of: a service, a made-to-order item, a print-on-demand product. Then set the stock status by hand when you do need to close sales.

A product is purchasable only when its status is `published` **and** it is in stock by the rule above.

### Digital products never track stock

The digital product editor sends `manage_stock = 0`, `stock_quantity = null` and `stock_status = instock` on every save. The stock service also skips any order line flagged `is_downloadable`, so a digital sale never moves a number. There is nothing to configure.

## Setting stock on a product

<ol class="step-list">
  <li>Open a physical product in <span class="screen-path">Ambikly → Products</span>.</li>
  <li>In the <strong>Inventory</strong> card, turn on stock tracking, then set <strong>Quantity</strong> and, if you want one, <strong>Low stock alert at</strong>.</li>
  <li>Choose what happens <strong>When sold out</strong>, then click <strong>Save changes</strong> on the product.</li>
</ol>

| Field | Stored as | Notes |
|---|---|---|
| SKU (product code) | `sku` | Your own reference. Customers never see it. |
| Track stock | `manage_stock` | On for new products while **Track stock on new products** is on in Settings (it is by default). |
| Quantity | `stock_quantity`, int | Only shown when tracking is on. |
| Low stock alert at | Product meta `low_stock_threshold` | Per-product override. Clearing the field falls back to the store's threshold. |
| Stock status | `stock_status` | `instock`, `outofstock` or `onbackorder`, for a product whose units are not tracked. |
| When sold out | *nothing* | See [Backorders](#backorders). |

The card's **Stock history** link opens every change to this product's stock in a drawer. See [Stock history](#stock-history).

Variations carry their own `manage_stock`, `stock_quantity` and `stock_status`, and can be edited right in the product's variant list. See [Variations](/variations).

## Stock status values

| Value | Meaning with tracking on | Meaning with tracking off |
|---|---|---|
| `instock` | Maintained automatically, set whenever the quantity is above 0 | Product is purchasable |
| `outofstock` | Maintained automatically, set whenever the quantity reaches 0 | Product is not purchasable |
| `onbackorder` | Overwritten by the next stock movement | Product is **not** purchasable |

With tracking on, you rarely set the status yourself: every decrement and restore recalculates it in the same SQL statement.

## Store-wide inventory settings

Under <span class="screen-path">Ambikly → Settings → Products &amp; inventory → Inventory</span>:

| Setting | Default | What it does |
|---|---|---|
| **Track stock on new products** | On | New products start with stock tracking on. Each product can still turn it off; products already made keep what they have. |
| **Low stock threshold** | `5` | At or below this many units a product is low on stock: the Products list badge, "Only 3 left" on the product page and the low-stock email. A product's own **Low stock alert at** wins. |
| **Out-of-stock products in the shop** | Show them, marked out of stock | Or **Hide them from the shop**. Hidden products stay reachable by their own link and come back when restocked. |
| **Keep stock history for** | 365 days | Days each stock change stays in Stock & prices → History and on the product. Minimum 30. Older changes are removed once a day. |
| **Hold stock for unpaid orders** | Off | See [Holding stock for unpaid orders](#holding-stock-for-unpaid-orders). |

The threshold does not gate purchases. It decides when a product counts as low.

## Holding stock for unpaid orders

An order takes its stock when it is placed. With **Hold stock for unpaid orders** on, an order still unpaid after **Minutes to hold** (60 by default) is cancelled and its stock put back. Card and PayPal orders are covered; cash on delivery and company invoices never are. Check and bank transfer orders are left alone unless you tick them under **Also cancel unpaid orders paid by**, because those payments often take days to arrive.

## When stock moves

| Event | What happens |
|---|---|
| `ambikly_order_created` | Stock is decremented for every non-downloadable line item |
| Status changes from `pending`, `processing`, `on-hold` or `completed` to `cancelled` or `failed` | Stock is restored, once |
| The order is fully refunded | Stock still held by the order is restored, once |
| A refund of individual lines | Those units go back on sale when the refund says to restock them; see [Refunds & cancellations](/refunds) |

Stock leaves your inventory the moment the order row exists, before payment clears. A customer who abandons a redirect gateway has already taken the stock until the order is moved to `failed` or `cancelled`.

A whole-order restore never gives back units that a line refund already dealt with, so nothing is restocked twice.

### What is skipped

Both the decrement and the restore skip a line item when:

- the item is flagged `is_downloadable`, or
- the item has no `product_id`.

### Variations

When a line item carries a `variation_id`, the variation row is adjusted first and then the parent product row, both by the same quantity. A variable product therefore holds a parent-level total alongside its per-variation counts.

## The atomic update

Each adjustment is a single conditional `UPDATE`, with no read-then-write gap:

```sql
UPDATE wp_ambikly_products
   SET stock_quantity = stock_quantity - 3,
       stock_status = CASE WHEN stock_quantity <= 0 THEN 'outofstock' ELSE 'instock' END
 WHERE id = 42 AND manage_stock = 1 AND stock_quantity >= 3
```

Three things fall out of that statement:

1. **`manage_stock = 1` is part of the WHERE clause.** An unmanaged product is never touched, whatever the order says.
2. **`stock_quantity >= 3` is part of the WHERE clause.** If concurrent checkouts have already taken the stock, the row does not match and nothing is written. MySQL's own row lock serializes concurrent decrements, so two simultaneous orders cannot both read the same starting quantity and clobber each other.
3. **The status is recalculated in the same statement.** MySQL evaluates multi-column assignments left to right, so the `CASE` sees the already-decremented quantity.

When the conditional update matches nothing, Ambikly re-reads the row. If the product does not manage stock, that is the normal early-out. If it does manage stock but the quantity is insufficient, the row is clamped to `0` / `outofstock` and the shortfall is reported back.

Because this path bypasses the model layer, the product's cached model is explicitly invalidated afterwards, so nothing later in the same request serves a stale quantity.

### Overselling is recorded, not hidden

If any line on an order had to be clamped, Ambikly writes an order note:

> Stock warning: this order oversold on **Blue Hoodie** (concurrent orders exceeded available stock). Verify inventory before fulfilling.

The order is not blocked — the decrement still applies, floored at zero. The note exists so you find out before you ship. A clean decrement instead logs `Stock decremented for order #1024.`

### Restores run once per order

The first restore sets `stock_restored` in the order's meta. Any later status transition that would restore again returns immediately. Without that flag, a `processing → cancelled → processing → cancelled` cycle, a double-click or a retried request would each add the quantity back a second time and inflate on-hand stock.

A restore also logs `Stock restored for order #1024.`

## Backorders

<div class="ui-warn"><strong>Careful:</strong> backorders are not implemented in the free core.
<br><br>
The product editor's <strong>When sold out</strong> dropdown (Stop selling / Keep selling, and tell the customer it is on backorder / Keep selling) is sent on save as <code>backorders</code>, but there is no such column and nothing on the server reads the value.
<br><br>
The <code>onbackorder</code> stock status saves and round-trips, but it does not make a product purchasable: with tracking off, only <code>instock</code> is purchasable, and with tracking on the quantity decides. With tracking on, the next stock movement overwrites <code>onbackorder</code> anyway.</div>

If you need to keep selling past zero today, turn stock tracking off for that product and set the status by hand.

## Low-stock and out-of-stock alerts

These are emails to the store. For emails to shoppers who wait for a sold-out product, see [Back-in-stock alerts](/stock-alerts).

Alerts are checked when an order takes stock (`ambikly_order_created`). For each line that tracks stock (a variation's own stock for a variation line), Ambikly compares the new quantity with the threshold, the product's own **Low stock alert at** if set, otherwise the store's **Low stock threshold**, and sends:

| Email | When | Default subject |
|---|---|---|
| **Out of stock** | The quantity is 0 or below | `[Your Store] Out of stock: Blue Hoodie` |
| **Low stock** | The quantity is above 0 and at or below the threshold | `[Your Store] Low stock: Blue Hoodie (3 left)` |

Both are store emails on <span class="screen-path">Ambikly → Settings → Emails &amp; notifications</span>, each with its own switch, subject, wording, preview and test send. They obey **Disable all emails**, use the store's header and sender, and are written in the activity log. Both are on by default. See [Emails](/emails).

### The throttle

At most one low-stock email and one out-of-stock email per product (or variation) every **6 hours**, so a run of orders on the same product sends one alert, not one per order. A successful send fires `do_action('ambikly_inventory_alert_sent', $level, $product, $qty)`.

### Who receives them

The store's admin email recipient from the Emails screen. An older `inventory` settings group, which has no screen, is still read: its `recipient` sends the alerts to that address instead, and `send_low_stock` or `send_out_of_stock` set to `false` keeps them off.

Any error inside the check is logged and swallowed, so a mail failure never breaks an order.

## Stock & prices

<span class="screen-path">Ambikly → Products → Stock &amp; prices</span> lists every product and variant in one grid: product, SKU, price, sale price, **Track stock** and stock (or availability, for an untracked row). Filter by **All**, **Low stock**, **Out of stock** or **Not tracked**, or search by name or SKU.

<ol class="step-list">
  <li>Type new prices, SKUs and stock straight into the grid. A variable product's own row says "Prices and stock are set on each variant below"; a digital product's price says "Set on its plans".</li>
  <li>The save button counts your edits: <strong>Save 3 changes</strong>. <strong>Discard changes</strong> drops them.</li>
  <li>Each edit is checked before saving: a price like 19.99, a sale price lower than the price, a whole number of stock. If anything fails, <strong>Nothing was saved</strong> says why.</li>
</ol>

Stock is saved as a **change from the number the grid showed**, not as a fixed number. If two units sell while the grid is open and you type 10 over a shown 12, the product ends at 8: the two units sold are kept, and the difference you typed is added or taken away.

### Stock history

Switch the grid to **History** (the **Stock & prices / History** control at the top) for every change to a tracked stock count, store-wide. A product's own history is under **Stock history** in its Inventory card.

| Column | What it shows |
|---|---|
| Product / Date | Which product (store-wide view) and when |
| Variant | Which variant, when the product has variants |
| Changed by | What made the change: Order placed, Order cancelled, Order refunded, Refund restock, Order edited, Product editor, Product created, Stock & prices, Bulk edit, Import, Migration, REST API, WP-CLI, Add-on or Other, with the person when there was one |
| Change | Units added or removed |
| Stock | The count before and after |
| Order | The order, when an order moved the stock |
| Note | Any note recorded with the change |

Filter by variant, by **Changed by**, by **All changes / Added / Removed**, by a **From** and **To** date, or search by product, SKU or note. **Export CSV** downloads up to 5,000 rows, newest first. Changes are kept for 365 days by default; set **Keep stock history for** under <span class="screen-path">Ambikly → Settings → Products &amp; inventory</span>.

### Other bulk routes

- **Bulk edit** on the Products screen changes stock and prices for the selected products. See [Products](/products#bulk-actions).
- **CSV round-trip.** Export the catalog, edit `stock_quantity`, `stock_status` and `manage_stock` in a spreadsheet, and re-import. Rows match by SKU. See [Import & export (CSV)](/import-export).
- **The API.** `PUT /ambikly/v1/products/{id}` accepts `stock_quantity`, `stock_status`, `manage_stock` and `low_stock_threshold`. For variations, `PUT /ambikly/v1/products/{product_id}/variations/{id}`. AI agents use the **Update stock** ability; see [AI agents & MCP](/ai-agents).

<div class="ui-warn"><strong>Careful:</strong> a CSV import or a <code>PUT</code> writes the quantity directly, unlike the Stock &amp; prices grid. An import that lands at the same moment as a checkout can overwrite a decrement. Import stock changes when the store is quiet.</div>

## Reading stock

| Where | What it shows |
|---|---|
| Products list, Stock column | In stock, Low stock or Out of stock, using the product's threshold or the store's |
| Stock & prices | Every product and variant, with its stock and status |
| `GET /ambikly/v1/products` | `stock_quantity`, `stock_status`, `manage_stock` and the resolved `low_stock_threshold` |
| Storefront product card | **Notify me** for a [back-in-stock alert](/stock-alerts), or a disabled **Out of stock** button when alerts are off |
| Storefront product page | The **Email me when it's back** form in place of Add to cart (or the disabled button when alerts are off), plus `schema.org` availability of `InStock` or `OutOfStock` |

## For developers

`Ambikly\Services\StockService::adjust($productId, $delta, $variationId = 0)` is public so add-ons can use the same oversell-safe path instead of writing their own quantity updates. A negative delta decrements, a positive one restores. It returns `false` only when a decrement had to be clamped short.

The Bundles Pro add-on uses it to move stock on a bundle's component products rather than on the bundle wrapper row.

See [Hooks & filters](/developers/hooks) for `ambikly_order_created`, `ambikly_order_paid`, `ambikly_order_status_changed`, `ambikly_order_refunded` and `ambikly_inventory_alert_sent`.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Stock dropped before the customer paid | By design. The decrement runs on order creation. Move abandoned orders to `failed` or `cancelled` to get the stock back. |
| Stock did not come back after a cancellation | The transition must come **from** `pending`, `processing`, `on-hold` or `completed`. Cancelling an already-cancelled or already-failed order does nothing. |
| Stock did not come back after a refund | A line refund restocks only when it is told to. A full refund restores what the order still holds. |
| Restore ran only once across several cancel cycles | Correct. The `stock_restored` order-meta flag guarantees one restore per order. |
| Quantity went negative | It cannot. A decrement past zero is clamped to zero and an oversold order note is written. |
| Low-stock email never arrived | Tracking is off for that product, the quantity is above the threshold, the 6-hour throttle is still live, or the email is switched off on the Emails screen. |
| Changing the global threshold changed nothing | Check for a per-product **Low stock alert** value — it wins over the global. |

## Next

- [Import & export (CSV)](/import-export) — bulk stock edits through a spreadsheet.
- [Settings reference](/settings) — the Products & inventory screen.
- [Orders](/orders) — the statuses that move stock.
- [Refunds & cancellations](/refunds) — when a refund restores stock.
