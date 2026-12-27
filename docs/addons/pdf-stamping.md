---
title: "PDF Stamping"
description: "Watermarks delivered PDFs with the buyer's name and order number so leaks are traceable. When an order is paid, the add-on finds every product file on the order that is a PDF…"
prev:
  text: "Paddle Payments"
  link: /addons/gateway-paddle
next:
  text: "Popup Campaigns"
  link: /addons/popup-campaigns
---

# PDF Stamping <span class="pro-pill">PRO</span>

> Watermarks delivered PDFs with the buyer's name and order number so leaks are traceable.

<p><strong>Category:</strong> Digital · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → PDF Stamping</span></p>

## What it does

When an order is paid, the add-on finds every product file on the order that is a PDF and writes a stamped copy into uploads/ambikly-pro/stamped under a random 64-character name, caching the order-and-file to stamped-copy mapping for seven days. The download link is swapped for that copy, re-stamping on demand if the cache has expired, so the plain original is never served. A PDF stored off-site, on a CDN or storage bucket, is fetched over HTTPS, stamped and served from uploads the same way. Stamping uses the setasign FPDI library with TCPDF, drawing the watermark on every page at the opacity, size and position you set. It is fail-safe: a PDF that cannot be stamped is never handed out without the stamp. The download is refused with an explanation, the shopper's download count is given back, and the failure is noted on the order, in the Activity log and in the add-on's list of failures with a Try again button.

## Capabilities

- Stamps at payment and serves the stamped copy on download
- Re-stamps on demand after the seven-day cache expires
- Watermark on every page with configurable position, opacity and text size
- Placeholders for the customer name, customer email and order number
- Off-site PDFs fetched over HTTPS, stamped and served from uploads; the original URL is never shown
- Fail-safe: an unstamped PDF is never served, and the shopper's download count is returned
- Failures listed with their reason, with a Try again action
- Every file path resolved and contained inside uploads before it is read
- Stamped files named from 32 random bytes; files older than seven days pruned once a day

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>PDF Stamping</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: download links resolve to the stamped copy.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → PDF Stamping</span>.

| Setting | What it controls |
| --- | --- |
| **Watermark text** | {customer_name}, {customer_email} and {order_number} are replaced with the buyer's name, their email address and their order number. {order_id} also prints the order number. Default “Licensed to {customer_name} • Order #{order_id}”. |
| **Where it is printed** | Top, bottom, or top and bottom of each page. Default “Bottom of each page”. |
| **Opacity** | 1 is barely visible, 100 is solid. Default 35%. |
| **Text size** | The watermark's font size, in points. Default 10 pt. |

## Where it appears

**On the storefront**

- Download links resolve to the stamped copy
- A clear notice when a copy could not be prepared, instead of an unstamped file

**In the admin**

- Stamping failures, with order, file, reason and Try again
- Whether the PDF library is installed

## When to use it

### Ebook and report publishers

An independent publisher sells PDF guides. Each paid order gets a copy stamped with the buyer's name and order number, so a file that turns up on a sharing site can be traced back to the order and the customer contacted about it.

### Sheet music and sewing patterns

A store selling patterns or scores licenses a single buyer per copy. The visible stamp on every page acts as a reminder of that license and discourages casual forwarding, without blocking the legitimate printing the buyer paid for.

### Training materials sold to teams

A consultancy sells workbooks to companies. Stamping the purchaser's name and order number on each page makes it clear which client a copy belongs to, which is useful when the same material is licensed to several organizations at once.

## Third-party services

This add-on talks to:

- setasign/FPDI with TCPDF (required for stamping)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/pdf-stamping/failures`
- `DELETE /ambikly-pro/v1/pdf-stamping/failures`
- `POST /ambikly-pro/v1/pdf-stamping/failures/{key}/retry`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_order_paid`
- `ambikly_download_file_url`
- `ambikly_download_blocked`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### Do I need to install a PDF library?

Yes. Stamping needs setasign FPDI with TCPDF installed through Composer. Without it, PDF downloads are refused rather than served unstamped, and the add-on's panel says the library is missing.

### What happens if a PDF cannot be stamped?

It is not handed out. The shopper sees that their copy could not be prepared and gets the download back on their count, the failure is written to the order notes and the Activity log, and it appears in the add-on's failures list, where Try again stamps it once the cause is fixed.

### Is the original PDF modified?

No. The source file is only read. A stamped copy is written to uploads/ambikly-pro/stamped with a random file name, and the download points the customer at that copy.

### Do stamped files pile up on disk?

No. A prune runs at most once a day and deletes stamped files older than seven days, matching the cache lifetime. A later download is stamped afresh.

### Whose name appears in the watermark?

The first and last name from the order's billing address. If it has no name, the customer's email is used, and 'Customer' as a last resort. The default template reads 'Licensed to Jane Doe • Order #1234'.

## Works well with

[Download Analytics](/addons/download-analytics) · [Software Licensing Pro](/addons/license-pro)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">PDF Stamping is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
