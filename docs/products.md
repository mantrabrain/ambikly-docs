---
title: Products
description: The Ambikly Products screen and the full product editor — every list column, filter, bulk action, tab and field, plus what each one stores and what it does not.
prev:
  text: A tour of the admin
  link: /admin-tour
next:
  text: Variations
  link: /variations
---

# Products

Everything you sell lives on one screen. This page covers the Products list — columns, search, filters, bulk actions — and every field in the product editor, for both product types that have an admin interface.

Prices in examples use `$`. Your store's currency is set once in <span class="screen-path">Ambikly → Settings → Store details</span> and every price field follows it.

## The Products screen

Open <span class="screen-path">Ambikly → Products</span>. The list shows 50 products per page by default, newest first. Under the table, **Per page** sets 25, 50 or 100 rows and **Page** jumps straight to a page number.

The status tabs above the list are **All**, **Published**, **Drafts** and, once something has been deleted, **Trash**, each with its count.

### Toolbar

| Control | What it does |
|---|---|
| Search | Matches name, SKU and description. Waits until you stop typing, then resets to page 1. |
| Filters | Category (**All categories**), product type (**All types**, Physical, Digital) and stock (**All stock**, In stock, Low stock, Out of stock). Each active filter shows as a chip you can remove. |
| Columns | Toggles optional columns on and off. |
| Export | Downloads a product CSV using the filters currently set. See [Import & export (CSV)](/import-export). |
| Add product | Opens the "What are you selling?" dialog. |

### Columns

| Column | Shown by default | Sortable | Notes |
|---|---|---|---|
| Product | Yes (always) | Yes | Thumbnail, name, and the short description underneath. |
| SKU | Yes | Yes | `—` when the product has none. |
| Type | Yes | Yes | Badge showing the product's type. |
| Price | Yes | Yes | Strikes the regular price and shows the sale price when a sale price is lower. A product with options shows its price range. |
| Stock | Yes | Yes | In stock, Low stock or Out of stock. |
| Status | No | Yes | Published / Draft pill. |
| Category | No | No | Resolved from the category list. |
| Date | No | No | Created date. |

Your column choices are stored in your own browser. They are per-browser, not per-user-account, and do not sync to another machine.

The Stock badge counts a product as **Low stock** at or below its own **Low stock alert at** value, or the store's **Low stock threshold** (5 by default, under <span class="screen-path">Ambikly → Settings → Products &amp; inventory</span>). See [Inventory & stock](/inventory).

### Row actions

Each row has **View details**, **Quick edit**, **View on site**, **Duplicate** and **Move to Trash** (some sit under the row's More actions menu). In the Trash the actions are **Restore** and **Delete permanently**.

### The product Trash

Deleting a product moves it to the Trash first, as WordPress does with posts.

- **A trashed product is off your store at once**: the shop, search, the product feeds, the sitemap and the public API no longer list it. Orders that include it keep working, because their lines carry their own name, SKU and price.
- **Undo.** The "moved to the Trash" notice has an **Undo** button that restores it on the spot.
- **Restore** puts back the status it had (published or draft). Its web address and SKU are freed while it is in the Trash, so you can reuse them for a new product; Restore puts each back when it is still free.
- **Delete permanently** removes the product with its variants, files and reviews. It cannot be undone. **Empty Trash** does that for everything in the Trash.
- **The Trash empties itself.** Each product is deleted for good 30 days after it was trashed; the list and the product page show the date. The period follows WordPress's `EMPTY_TRASH_DAYS` and the `ambikly_product_trash_days` filter. With `EMPTY_TRASH_DAYS` set to 0 a delete is permanent straight away.

### Bulk actions

Select one or more rows and a bar appears under the list.

| Action | What it does |
|---|---|
| Bulk edit | Changes the selected products together: regular price (set, or up or down by a percent or an amount), sale price (set, regular price minus a percent, or remove), stock (set, add or remove), status, featured and category. |
| Set to published | Sets `status = published` on every selected product. |
| Set to draft | Sets `status = draft`. |
| Export selected | Exports only the selected products to CSV. |
| Move to Trash | Moves the selected products to the Trash, with **Undo** in the notice. |

In the Trash view the bulk actions are **Restore** and **Delete permanently**.

For prices and stock across the whole catalog, including every variant, use <span class="screen-path">Ambikly → Products → Stock &amp; prices</span>. See [Inventory & stock](/inventory#stock-prices).

## Creating a product

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Products</span> and click <strong>Add product</strong>.</li>
  <li>Type the product name. The field caps at 200 characters and shows a counter.</li>
  <li>Choose <strong>Physical product</strong> or <strong>Digital product</strong>.</li>
  <li>Click <strong>Continue →</strong>. Ambikly creates the product immediately as a draft and opens the editor.</li>
</ol>

The product exists from that moment, as a draft. If you close the tab the draft stays in the list.

## Product types

The `ambikly_products` table stores two separate fields: `type` is the base nature of the product, and `sub_type` is the variant.

| `type` | `sub_type` | Admin UI | How to create it |
|---|---|---|---|
| `physical` | `simple` | Yes | Add product → Physical product |
| `physical` | `variable` | Yes | Physical product, then switch Product type to "Product with variants" |
| `digital` | `simple` | Yes | Add product → Digital product |
| `external` | — | **No** | CSV import or the REST API only |
| `grouped` | — | **No** | CSV import or the REST API only |
| `bundle` | — | No | CSV import or the REST API only (the Bundles Pro add-on manages these) |
| `subscription` | — | Partial | Existing rows load and re-save; there is no way to create one from the editor |

<div class="ui-warn"><strong>Careful:</strong> Grouped and External products have no admin interface. Tab components for both exist in the plugin's source (<code>GroupedProductsTab</code>, <code>ExternalSettingsTab</code>) but nothing imports or renders them, and the Product type selector offers only "Single product" and "Product with variants". You can still create <code>type=external</code> and <code>type=grouped</code> rows by CSV import or through <code>POST /ambikly/v1/products</code>, and the storefront handles them: an external product renders its <code>button_text</code> as a link to its <code>external_url</code> instead of an Add to Cart button. Editing one in the admin will not show you those fields.</div>

Switching an existing physical product between "Single product" and "Product with variants" only changes `sub_type`. No pricing or stock data is discarded when you switch.

## The physical product editor

The editor is one page of cards: the main column holds the product's content, the right-hand column its status and organization.

### Product name

| Field | Type | Required | Notes |
|---|---|---|---|
| Name | Text | Yes | Saved to `name`. |
| Web address (URL slug) | Text | No | Auto-generated from the name. Made unique on save by appending `-1`, `-2` and so on. |

With pretty permalinks the slug is the product's address, `/product/{slug}/` (the base is set under <span class="screen-path">Ambikly → Settings → Permalinks</span>). With Plain permalinks it is the shop page with `?ambikly_product={slug}`. Changing the slug changes the address. See [Store pages](/store-pages#product-and-category-addresses).

### Photos

Up to 10 images. The first becomes the main listing image (`image`); the rest go to `gallery`, stored as a JSON array of URLs. Images come from the WordPress media library. Remove one with the × that appears on hover.

If no main image is set when you pick several at once, the first selection becomes the main image and the rest go to the gallery.

### Pricing

| Field | Type | Required | Notes |
|---|---|---|---|
| Selling price | Decimal(10,2) | Yes for simple products | Saved to `price`. Negative values are rejected with `invalid_price`. |
| Sale price | Decimal(10,2) | No | Saved to `sale_price`. Must be strictly lower than the selling price or the save fails with `Sale price must be lower than the regular price.` |

The editor shows the discount percentage live under the sale price field, and turns it into a red warning when the sale price is not lower.

A sale price is active as soon as it is set — there are no start and end dates in the free core. `Product::isOnSale()` passes through the `ambikly_product_on_sale` filter, which is how the Flash Sales Pro add-on gates a sale to a schedule.

For a variable product, the base price is optional. Each variation carries its own price. See [Variations](/variations).

### Description

| Field | Type | Required | Notes |
|---|---|---|---|
| Full description | Rich text | Yes to publish | Saved to `description`, sanitized with `wp_kses_post`. |
| Short tagline | Text | No | Saved to `short_description`. Shown on listing cards and used as the meta description fallback. A counter warns past 160 characters but does not block you. |

With Ambikly Pro and the [AI Descriptions](/addons/ai-descriptions) add-on active, a generate card appears above the description fields.

### Inventory

| Field | Stored as | Notes |
|---|---|---|
| SKU (product code) | `sku` | Your own reference. Customers never see it. Leave blank and Ambikly generates `SKU-000123` from the new row's ID. Unique across all products. |
| Track stock | `manage_stock` | On by default for new products. Off means the stock status alone decides availability. |
| Quantity | `stock_quantity` | Only shown when tracking is on. |
| Low stock alert at | Product meta `low_stock_threshold` | Per-product override of the store's threshold. Clearing it falls back to the store's value. |
| Stock status | `stock_status` | `instock`, `outofstock` or `onbackorder`, for a product that does not track units. |
| When sold out | **Not stored** | See the warning below. |

The card's **Stock history** link opens every change to this product's stock: what made it, the count before and after, who and when. See [Inventory & stock](/inventory#stock-history).

<div class="ui-warn"><strong>Careful:</strong> the "When sold out" dropdown (Stop selling / Keep selling, and tell the customer it is on backorder / Keep selling) is sent on save as <code>backorders</code>, but there is no <code>backorders</code> column and nothing on the server reads the value. Backorders are not implemented in the free core. The <code>onbackorder</code> stock status value saves and round-trips, but it does not make an out-of-stock product purchasable.</div>

Full behavior is on [Inventory & stock](/inventory).

### Shipping

"Used for shipping rates, the packing slip and the box an order goes in."

| Field | Stored as | Notes |
|---|---|---|
| Weight | `weight` | In the store's weight unit, shown beside the field. |
| Length / Width / Height | `length` / `width` / `height` | In the store's dimension unit. |
| Shipping class | Product meta `shipping_class` | One of the classes you add under <span class="screen-path">Ambikly → Settings → Shipping</span>. A flat rate can charge extra for a class. |
| Ships in | The packaging box | One of the boxes under <span class="screen-path">Settings → Shipping → Packaging</span>, or the store's default box. The order screen and packing slip show it with the packed weight. |

A product with variants ships every variant in the same box unless you tick **Choose a box per variant** and pick a **Box per variant** for the ones that need another size ("Same as the product" keeps the product's box). Packaging presets, the default box and moving up to a bigger box are covered in [Shipping](/shipping).

### Customs

Since Ambikly 1.2.5 the Shipping section has a **Customs** part, "For parcels that cross a border: printed on the customs declaration of a shipping label."

| Field | Stored as | Notes |
|---|---|---|
| HS code | Product meta `hs_code` | The tariff number customs classify the product by: 6 digits, or up to 10 for one country. Letters and spaces are taken out when it is saved. |
| Country of origin | Product meta `origin_country` | Where the product was made, not where it ships from. A two-letter country code. |

For a variable product, tick **Set customs per variant** to give a variant that differs (one made of another material, say) its own HS code or country of origin. A field left empty uses the product's. The values are in the products REST API (`hs_code`, `origin_country`, and `customs_variations` for the variants) and in the products CSV, export and import.

The free plugin does not file customs forms itself. A shipping-label add-on reads these fields. Ambikly Pro's [Live Shipping Rates & Labels](/shipping-labels#customs-for-international-parcels) builds each international parcel's customs declaration from them.

### Search engine listing

| Field | Stored as | Front-end effect |
|---|---|---|
| Meta Title | `meta_title`, varchar(255) | Replaces the page `<title>` on the product page. The field caps typing at 60 characters. |
| Meta Description | `meta_description`, text | Printed as `<meta name="description">`, stripped of tags and trimmed to 30 words. Falls back to the short tagline when empty. The field caps typing at 160 characters. |
| Meta Keywords | `meta_keywords`, varchar(500) | **None.** |

<div class="ui-warn"><strong>Careful:</strong> <code>meta_keywords</code> is captured, sanitized and saved, but nothing on the front end ever outputs it. It appears only in the admin product view. Treat the field as an internal note.</div>

Ambikly also prints a `<link rel="canonical">` pointing at the product's own address (`/product/{slug}/`, or the `?ambikly_product=` URL with Plain permalinks), so products are not reported to search engines as duplicates of the shop page.

### Right-hand column

| Card | Field | Stored as | Notes |
|---|---|---|---|
| Status | Live / Draft | `status` | `published` or `draft`. Draft products 404 on the storefront. |
| Organization | Category | `category_id` | Exactly one category per product, or none. The same card holds **Product type** (Single product or Product with variants) for a physical product. See [Categories, tags & brands](/categories). |
| Visibility & rules | Featured product | `featured` | Pins the product to featured sections. Read by the shop grid and the `featured` filter. |
| Visibility & rules | Where customers can find it | **Not stored** | See the warning below. |

<div class="ui-warn"><strong>Careful:</strong> the "Where customers can find it" dropdown (Everywhere (recommended) / Shop listings only / Search results only / Hidden — direct link only) is sent as <code>catalog_visibility</code>, but there is no column and nothing reads it. Every published product appears everywhere. To hide a product, set it to Draft.</div>

## The digital product editor

A digital product uses a different layout. It has no Pricing card, no Inventory card and no Shipping card, because price and delivery both live on pricing plans.

| Card | Purpose |
|---|---|
| Product name | Same as physical: name and slug. |
| Photos | Cover art or a thumbnail for the shop listing. |
| Description | Full description and short tagline, both required to publish. |
| Downloadable files | The shared file pool, each file with its own version string. |
| Pricing plans | One or more plans, each with a price and optional recurring billing. |
| Search engine listing | Same fields as the physical editor. |

The right-hand column carries Status, Organization, License keys and Visibility & rules.

Digital products never track stock: the editor sends `manage_stock = 0`, `stock_quantity = null` and `stock_status = instock` on every save regardless of what is in the database.

Full coverage of files, plans, limits and delivery is on [Digital downloads](/digital-downloads).

## Saving and publishing

Two buttons sit at the top of the editor, and a save bar slides in as soon as the form is dirty.

| Button | Effect |
|---|---|
| Save draft | Saves with `status = draft`. Skips every content check except the name. |
| Publish / Save changes | Saves with `status = published` after running the checks below. |

Publishing is blocked, with a message naming the card to fix, when:

- The name is empty.
- A simple physical product has no price, or a price of 0 or less.
- A digital product has no pricing plan with a price above 0.
- A variable product has no attributes or no variations.
- The full description is empty.

A variable product's own base price is deliberately **not** required.

Drafts are exempt from all of these except the name, so you can park incomplete work.

After the first publish of a new product the URL switches to edit mode and the product ID appears in the address bar. Leaving the page with unsaved changes prompts for confirmation.

## On the storefront

### Price ranges

A product priced by its variants shows what it costs before an option is chosen:

| Where | Shows |
|---|---|
| Product page, quick view | The whole span, such as **$16.99 – $24.99** |
| Shop cards, product blocks and widgets | Where it starts, such as **From $16.99** |
| Every variant at one price | Just that price |

Each variant counts at what the cart charges for it today, its sale price while a sale runs. A variant with no price of its own sells at the product's price. With Pro's Multi-Currency on, each variant is converted on its own, so the ends of the range are prices a variant really sells at.

Once the shopper picks every option, the price switches to that variant's price. A **Clear selection** link under the options undoes the choice and brings the range back. Search engines get the range as a schema.org `AggregateOffer` (low and high price) instead of a single `Offer`. See [Variations](/variations#price-ranges).

### The full-screen image viewer

On the product page, a click on the main picture, or on its enlarge button (labeled "Enlarge image" for screen readers), opens it full size in a viewer. **Previous** and **Next** step through the gallery, as do the arrow keys. It works the same on phones. Escape, the **Close** button or a click beside the picture shuts it, and focus goes back to where it was.

### A product page of your own design

Out of the box a product opens inside the shop page, drawn by the store. To design the product page yourself, build a page from the product blocks or page-builder widgets and choose it as **Product page layout** under <span class="screen-path">Ambikly → Settings → Products &amp; inventory</span>. See [Page builders](/page-builders) and [Blocks](/blocks).

## Fields the editor does not expose

These columns exist on `ambikly_products` and are accepted by the REST API and the CSV importer, but have no field in the admin editor.

| Column | Default | What it is for |
|---|---|---|
| `tax_class` | `standard` | Which tax-rate class applies. See [Tax](/tax). |
| `tax_status` | `taxable` | Whether tax applies at all. |
| `external_url` | `null` | Destination for an external product's buy button. |
| `button_text` | `Buy Product` | Label on that button. |
| `billing_period`, `billing_cycle`, `trial_period`, `subscription_length` | `null` / `1` / `0` / `null` | Legacy product-level subscription terms. Digital products use per-plan subscription settings instead. |
| `download_limit`, `download_expiry_days` | `null` | Per-product download caps. See [Digital downloads](/digital-downloads). |

Saving a product from the admin editor does not clear these. The form sends `null` for values it has no field for, and the update path skips any key whose value is null, so existing values survive an admin save.

## Product meta

Arbitrary key/value data can be attached to a product through three routes.

| Method | Route | Permission |
|---|---|---|
| `GET` | `/ambikly/v1/products/{id}/meta/{key}` | Manage store |
| `POST` | `/ambikly/v1/products/{id}/meta/{key}` | Manage store |
| `DELETE` | `/ambikly/v1/products/{id}/meta/{key}` | Manage store |

Keys must match `[a-z0-9_-]+`. Values are stored as strings in `ambikly_product_meta`. All three verbs require the manage-store capability — there is no public read.

The free core itself stores `low_stock_threshold` here. Pro add-ons use it for their own per-product flags.

## REST routes for products

| Method | Route | Permission |
|---|---|---|
| `GET` | `/ambikly/v1/products` | View store |
| `GET` | `/ambikly/v1/products/{id}` | View store |
| `POST` | `/ambikly/v1/products` | Manage store |
| `PUT` | `/ambikly/v1/products/{id}` | Manage store |
| `DELETE` | `/ambikly/v1/products/{id}` | Manage store |
| `GET` | `/ambikly/v1/products/{id}/usage` | Manage store |
| `POST` | `/ambikly/v1/products/bulk-delete` | Manage store |
| `POST` | `/ambikly/v1/products/bulk-status` | Manage store |

The list endpoint accepts `search`, `category_id`, `type`, `status`, `per_page` (default 50), `page`, `orderby` (`id`, `name`, `sku`, `price`, `stock_quantity`, `status`, `type`, `created_at`, `updated_at`) and `order`. Pagination comes back in the body as `total`, `page`, `per_page` and `total_pages` — there are no `X-WP-Total` headers.

Full details are in the [Endpoint reference](/developers/endpoints).

## Common errors

| Code | HTTP | Cause |
|---|---|---|
| `missing_name` | 400 | No product name. |
| `invalid_price` | 400 | Negative price. |
| `invalid_sale_price` | 400 | Negative sale price, or a sale price that is not lower than the regular price. |
| `duplicate_sku` | 400 | Another product already has that SKU. |
| `invalid_category` | 400 | `category_id` does not match an existing category. |
| `product_not_found` | 404 | No product with that ID. |

## Next

- [Variations](/variations) — attributes, generated combinations, per-variant price and stock.
- [Digital downloads](/digital-downloads) — files, plans, limits and the tokenized download link.
- [Inventory & stock](/inventory) — what decrements stock and when.
- [Import & export (CSV)](/import-export) — bulk-create and bulk-edit products in a spreadsheet.
