---
title: Digital downloads
description: Sell files with Ambikly — shared files and pricing plans, download limits and expiry, license keys, file storage in Amazon S3 or Cloudflare R2, the tokenized download endpoint, the customer Downloads tab and IP logging.
prev:
  text: Variations
  link: /variations
next:
  text: Categories, tags & brands
  link: /categories
---

# Digital downloads

A digital product delivers one or more files after payment. This page covers how files and prices are attached, what the buyer sees, how the download link is authorized, and what is logged.

## Creating a digital product

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Products</span> and click <strong>Add product</strong>.</li>
  <li>Enter a name and choose <strong>Digital product</strong>.</li>
  <li>Click <strong>Continue →</strong>. The digital editor opens on a new draft.</li>
  <li>Upload files under <strong>Files</strong>, or add them from storage (see <a href="#file-storage-in-amazon-s3-cloudflare-r2-or-another-s3-compatible-service">File storage</a>).</li>
  <li>Add at least one plan under <strong>Pricing</strong> and give it a price.</li>
  <li>Write the description, then <strong>Publish</strong>.</li>
</ol>

This sets `type = digital` on the product row. `is_downloadable` defaults to 1 for digital products, and digital products never track stock — the editor sends `manage_stock = 0`, `stock_quantity = null` and `stock_status = instock` on every save.

## Downloadable files

The **Files** card holds the product's shared file pool: what the customer downloads. Every pricing plan delivers these unless it has files of its own.

<ol class="step-list">
  <li>Click <strong>Upload</strong> (or the dashed drop area when the pool is empty), or <strong>Add from storage</strong> for a file kept in a storage bucket.</li>
  <li>Pick one or more files from the WordPress media library. Any file type works.</li>
  <li>Each file gets a version of <code>1.0.0</code>. Edit it inline in the small <code>v</code> box.</li>
  <li>Remove a file with the × at the end of its row.</li>
</ol>

Files are stored in `ambikly_product_files`.

| Column | What it holds |
|---|---|
| `product_id` | The owning product. |
| `pricing_plan_id` | `NULL` for a shared file; a plan ID for a plan-specific override. |
| `name` | Display name. |
| `file_url` | The media library URL, run through `esc_url_raw`. |
| `file_name` | The original file name. |
| `version` | Free-text version string, e.g. `2.3.1`. |
| `position` | Ordering within its set. |

On every save Ambikly replaces the whole set for that product and plan pair rather than diffing it. A file row with no `url` is skipped.

<div class="ui-tip"><strong>Tip:</strong> the file URL is stored as-is, so a file hosted on a CDN or an external origin works exactly like one in your uploads folder. Only files inside your own uploads directory can have their size recorded for download analytics.</div>

### Where files are served from

Ambikly stores the URL and redirects to it. It does not proxy the bytes and it does not move your uploads out of `wp-content/uploads`. A file in the media library keeps its normal, publicly guessable URL — the tokenized link controls the link you hand the customer, not access to the raw path. To keep files private, put them in a storage bucket, described next.

### File storage in Amazon S3, Cloudflare R2 or another S3-compatible service

Large or private downloads can live in a storage bucket instead of your WordPress uploads. Each customer download then goes through a link signed for that one file, which stops working after five minutes, so the file never passes through your server and a shared link soon stops working. The bucket itself can stay private.

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Advanced</span> and find <strong>File storage</strong>. Only administrators see it.</li>
  <li>Under <strong>Where files are kept</strong>, choose <strong>Amazon S3</strong>, <strong>Cloudflare R2</strong> or <strong>Another S3-compatible service</strong> (for example Backblaze B2, Wasabi or MinIO). <strong>WordPress uploads only</strong> is the default.</li>
  <li>Fill in what the service needs: the <strong>Region</strong> for Amazon S3 (such as <code>eu-central-1</code>); the <strong>Endpoint</strong> from the R2 page of your Cloudflare dashboard for R2; the service's S3 <strong>Endpoint</strong> host and <strong>Region</strong> for another service.</li>
  <li>Enter the <strong>Bucket</strong>, the <strong>Access key ID</strong> and the <strong>Secret access key</strong>. The key only needs permission to read the bucket.</li>
  <li>Save. The card shows <strong>Ready</strong> once storage is set up.</li>
</ol>

Then, on a digital product, click **Add from storage** in the **Files** card and give the **File address in storage** as `s3://bucket/path/file.zip`. The card marks such a file **In storage**. The bucket in settings is the one the screen suggests; a file can name any bucket the keys can open.

The secret access key is saved and never shown again, never sent back to the browser and never logged; the access key ID is shown by its last four characters. Leave both blank to keep the saved keys, or give both to replace them. **Remove keys** clears them, after which files in storage cannot be downloaded until new keys are saved.

Every check on the download link below still runs first. Only when a download is allowed is the shopper sent to the signed storage URL instead of a plain file URL.

## Pricing plans

A digital product prices through plans, not through the `price` column. Click **Add plan** (or **Add first plan**) to open the plan drawer.

| Field | Stored as | Notes |
|---|---|---|
| Plan name | `name` | Required. Defaults to `Standard` for the first plan. |
| Regular price | `price`, decimal(10,2) | May not be negative. |
| Sale price | `sale_price` | Optional. Must be lower than the plan price. |
| Recurring billing | `is_subscription` | Off by default. |
| Bill every | `subscription_cycle` | Recurring only. Default 1. |
| Period | `subscription_period` | `daily`, `weekly`, `monthly` or `yearly`. |
| Trial days | `trial_period` | Recurring only. Default 0. |
| Payments | `subscription_length` | Recurring only. Blank means no end. |
| Sign-up fee | `signup_fee` | Recurring only. May not be negative. |
| Activations per key | `license_activation_limit` | Only when **Generate license keys** is on. Blank means unlimited sites. See [License keys](#license-keys). |
| Downloadable files | `ambikly_product_files` rows | Shared by default; **Override for this plan** switches to a plan-specific list. |

The drawer previews the billing line, including any sign-up fee and trial, as soon as a price is set.

Plans are stored in `ambikly_product_pricing_plans`, ordered by `position`. Saving replaces the full set: a plan you removed from the form is deleted, along with its file overrides.

New plans carry a temporary client-side ID like `plan-1718…`. Only a numeric ID that already exists in the table is treated as an update target, so a new plan never overwrites an existing one.

### Shared versus per-plan files

Each plan is in one of two states:

- **Uses shared files.** The plan has no override rows. It delivers whatever is in the product's shared pool, including files you add later.
- **Overrides.** The plan has its own list, even if that list is empty. The shared pool is ignored for this plan.

Switching a plan to **Use shared files** deletes its override rows on the next save.

## Download limits and expiry

The **Download limits** card on a digital product sets how often and how long a granted file can be fetched. Both apply to every file of the product; leave a field blank for no limit.

| Field | Column | Meaning | Empty means |
|---|---|---|---|
| Downloads per purchase | `download_limit` | Maximum number of successful downloads per grant. | Unlimited |
| Links expire after (days) | `download_expiry_days` | Days from the moment the grant is created until it stops working. | Never expires |

They can also be set through the REST API (`download_limit` and `download_expiry` or `download_expiry_days` on `POST`/`PUT /products`) or through the [CSV importer](/import-export) (`download_limit` and `download_expiry_days` columns).

Both values are copied onto each grant at the moment the grant is created. Changing them on the product afterwards does not alter grants that already exist.

## What happens when an order is paid

On the `ambikly_order_paid` event, Ambikly walks the order's items and, for each item that is downloadable or whose product type is `digital`:

<ol class="step-list">
  <li>Loads the product's files. When the line item carries a <code>pricing_plan_id</code>, it takes the shared files plus that plan's overrides.</li>
  <li>Skips the item entirely if no files are attached — no phantom grant is created.</li>
  <li>Reads <code>download_limit</code> and <code>download_expiry_days</code> from the product and turns the expiry into an absolute timestamp.</li>
  <li>Inserts one row in <code>ambikly_downloads</code> per file, each with its own opaque token.</li>
</ol>

The step is idempotent: a grant for an existing order, order item and file triple is left alone, so a replayed payment webhook does not double-issue.

An order note records how many grants were issued.

Tokens are 48 hexadecimal characters from `random_bytes(24)`. On a host without `random_bytes` the fallback is an MD5 of a unique ID plus a generated password.

### Digital-only orders auto-complete

If every item on the order is digital or downloadable, Ambikly immediately moves the order to **Completed** and logs `Digital-only order auto-completed.` A mixed cart stays in **Processing** so you still fulfill the physical part. See [Orders](/orders).

### License keys

Ticking **Generate license keys** in the **Licensing** card of a digital product sets `license_enabled`: a unique key is delivered with each purchase. Keys are minted on the same `ambikly_order_paid` event and an order note records how many were issued. A full refund revokes them and logs that too. See [Refunds & cancellations](/refunds).

How many sites a key may be activated on comes from the pricing plan the customer bought. With license keys on, each plan drawer has a **License activations for this plan** box with an **Activations per key** field:

- A number limits each key from that plan to that many sites — *Customers on this plan can activate on up to 3 sites.*
- Left blank, keys from that plan are for unlimited sites — *No limit — activate on as many sites as needed.* Such a key is issued with an activation limit of `0`, which means no limit. Before 1.2.0 a blank field wrongly issued keys for one site.

A product sold without a plan uses the product's own activation limit, which defaults to one site.

The free plugin shows each key, with a **Copy** button, on the order in the customer's account. Ambikly Pro's [Software Licensing Pro](/addons/license-pro) add-on turns the keys into a full activation API with remote checks and site limits, and adds an admin **Licenses** screen. With it:

- On the **Licenses** screen, **Sites allowed** on a key can be changed; leave it empty for no limit.
- The customer's **Licenses** tab in their account says, for example, *2 sites in use, no limit* for a key without a limit, or *2 of 3 sites in use* for one with a limit.

## The download endpoint

```
GET /wp-json/ambikly/v1/downloads/{token}
```

The route is public. The token pattern is `[a-f0-9]{32,64}`. There is no login check and no nonce — knowing the token is the permission. That is deliberate: the link is shown in the buyer's account and has to keep working when they open it later, on any device.

Every request runs these checks in order, and any failure returns HTTP 403 with code `download_denied` and a plain message.

| Check | Message on failure |
|---|---|
| The token matches a grant | Invalid download token. |
| The grant has not passed `access_expires_at` | Download link has expired. |
| `download_count` is below `download_limit` | Download limit reached. |
| The order still exists | Order no longer exists. |
| The order is not cancelled or refunded | This order has been cancelled. |
| Payment is `paid` or `partially-paid`, **or** the order status is `processing` or `completed` | Payment is not yet confirmed for this order. |

Cancelling a paid order is enough to kill its download links on its own. A plain cancellation leaves `payment_status` at `paid`, so the status check is what stops access.

On success, Ambikly:

1. Increments `download_count`.
2. Sets `last_downloaded_at`.
3. Appends `{ip, at}` to the grant's IP log.
4. Fires the `ambikly_download_served` action.
5. Issues a `302` redirect to the file URL — for a file in storage, to a URL signed for that one file that works for five minutes.

The URL passes through the `ambikly_download_file_url` filter before the redirect, so an add-on can swap in a signed or stamped copy.

If the grant somehow has no valid URL the endpoint returns 500 with `no_file_url`.

## IP logging

Each grant carries an `ip_log` column holding a JSON array of `{"ip": "…", "at": "…"}` entries, one per successful download, trimmed to the **last 20**. The IP is taken from the first of `HTTP_CF_CONNECTING_IP`, `HTTP_X_FORWARDED_FOR` or `REMOTE_ADDR` that is set, splitting on the first comma.

There is no admin screen that renders this log in the free core. Read it directly from `ambikly_downloads`, or use the [Download Analytics](/addons/download-analytics) add-on, which listens on `ambikly_download_served`.

## What the buyer sees

### The product page

A digital product page shows a **Choose a plan** radio group when the product has pricing plans, with each plan's name, effective price and billing period. The product's own price is deliberately not printed above the plans, because it stays at 0 for a plan-priced product.

A digital product offers both **Add to cart** and **Buy now**. **Buy now** sends the customer straight to checkout instead of the cart page. The quantity field is hidden and fixed at 1.

### The Downloads tab

After payment, files appear under <span class="screen-path">My account → Downloads</span> on your storefront account page — the `?ambikly_tab=downloads` view of the account page.

| Column | Contents |
|---|---|
| File | The grant's file name, or "Download" when it has none. |
| Uses | `count` when unlimited, `count / limit` when a limit is set. |
| Expires | The expiry timestamp, or "No expiry". |
| — | A **Download** button pointing at the tokenized URL. |

The table shows 50 rows per page and pages with `?ap=`. One row appears per order item and file pair, so a plan with four files produces four rows for one purchase.

Before any digital order is paid, the tab reads: *No downloadable files yet. Once a digital order is paid your files will appear here.*

### Download links are not in the order emails

The core order emails do not include download links or license keys. A customer gets their files from <span class="screen-path">My account → Downloads</span> once the order is paid, so point buyers there (for example in your thank-you text or your email template). The order emails expose an `ambikly_order_email_extras` filter for an add-on that wants to add its own content, but neither the free plugin nor Ambikly Pro adds download links through it.

## Reading grants through the API

| Method | Route | Permission |
|---|---|---|
| `GET` | `/ambikly/v1/downloads/{token}` | Public — the token is the credential |
| `GET` | `/ambikly/v1/orders/{id}/downloads` | View store |
| `GET` | `/ambikly/v1/customers/{id}/downloads` | View store |
| `GET` | `/ambikly/v1/account/downloads` | Any logged-in user, scoped to their own customer record |

The three list routes return `token`, `file_name`, `count`, `limit`, `expires_at` and a ready-made `url`. The customer and account routes also include `order_id` and `product_id`.

`/account/downloads` returns an empty list, not an error, when the logged-in user has no customer record yet.

## Limits worth knowing

- Grants are created from **files**. A digital product with no files attached produces no grants and the customer's Downloads tab stays empty, even though the order completed.
- A file's `version` is stored and displayed in the admin, but the download endpoint always serves the current `file_url`. There is no version history and no "download an older build" flow in the free core.
- `helpful_count`, `restrictDownloads`, `allowedRoles` and `hideDownloadLinks` appear in the product form's internal state but have no control and no server-side reader. Role-restricted downloads are not implemented.
- There is no bulk "regenerate all download links" action.

## Pro add-ons

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">More from your digital catalog</span></div>
  <p class="pro-callout__desc">Stamp buyer details into delivered PDFs, report on who downloaded what, and turn license keys into a full activation API with remote checks and site limits.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>

- [PDF Stamping](/addons/pdf-stamping) — watermark each delivered PDF with the buyer's details.
- [Download Analytics](/addons/download-analytics) — per-product and per-customer download reporting, driven by `ambikly_download_served`.
- [Software Licensing Pro](/addons/license-pro) — activation limits, remote validation and a license management screen.

## Troubleshooting

| Symptom | Cause |
|---|---|
| Order completed but the Downloads tab is empty | No files are attached to the product, or the plan overrides files with an empty list. |
| "Payment is not yet confirmed for this order." | The order is not `paid` or `partially-paid`, and its status is not `processing` or `completed`. |
| "This order has been cancelled." | The order was cancelled or refunded. Cancelling alone is enough — the payment status is not checked. |
| "Download limit reached." | `download_count` has hit the grant's `download_limit`. Limits are fixed on the grant at creation; changing the product does not raise them. |
| A key from an unlimited plan says it has one site | It was issued before 1.2.0, when a blank **Activations per key** issued one-site keys. With Software Licensing Pro, clear **Sites allowed** on that key to make it unlimited. |
| A file in storage will not download | Check that **File storage** under Settings → Advanced shows Ready, that the keys can read the bucket, and that the address is `s3://bucket/path/file.zip`. |
| The order stayed in Processing | At least one item on the order is physical. Only fully digital orders auto-complete. |

## Next

- [Categories, tags & brands](/categories) — organizing the catalog.
- [Orders](/orders) — order statuses and what each one means.
- [Emails](/emails) — which transactional emails exist, and what they include.
