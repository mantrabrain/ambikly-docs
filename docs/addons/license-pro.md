---
title: "Software Licensing Pro"
description: "Activation API, per-site seat limits, a license-gated update feed and a Licenses report for the software you sell. The runtime layer on top of the license keys the free core…"
prev:
  text: "Social Login"
  link: /addons/social-login
next:
  text: "Square Payments"
  link: /addons/gateway-square
---

# Software Licensing Pro <span class="pro-pill">PRO</span>

> Activation API, per-site seat limits, a license-gated update feed and a Licenses report for the software you sell.

<p><strong>Category:</strong> Digital · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Software Licensing Pro</span></p>

## What it does

The runtime layer on top of the license keys the free core mints at purchase: activate, deactivate and check endpoints where the key is the credential, plus a per-product update feed and download gated on an active activation for the calling site. Seat counting is serialized with a database lock and site identity is normalized to the domain, so URL tricks can't buy extra seats. A key with no site limit, from a plan sold for unlimited sites, activates on any number of sites. Expired keys keep working through a grace period you set. Customers see their keys, sites and expiry in a Licenses account tab and can free a seat themselves, and the Reports screen gains a Licenses section with keys in use, sites activated and renewals coming up.

## Capabilities

- Public activate, deactivate and check endpoints, where the license key is the credential
- Per-IP rate limits on the public endpoints
- Per-license lock around the seat check, so the limit can't be raced past
- Site identity normalized to the host, so scheme and trailing slash don't create extra seats
- Keys with no site limit activate on any number of sites; leave Sites allowed empty on a key to set no limit
- Grace period after expiry, shown as its own state on every screen
- Update feed with version, download link, changelog and WordPress and PHP requirements
- Optional HMAC signature on every response
- Admin edit of sites allowed and expiry, plus revoke, reinstate, clear activations, regenerate and bulk actions
- Customer Licenses account tab, with a Deactivate button beside each site
- Licenses report: keys by state, seats used, keys expiring in the next 30 days, keys issued and sites activated over time

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Software Licensing Pro</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: licenses tab in my account with key, status, sites in use (or no limit) and expiry.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Software Licensing Pro</span>.

| Setting | What it controls |
| --- | --- |
| **Signing secret** | Optional. When set, every answer from your license server is signed with it, so the software you sell can check the answer is genuine. Leave empty if your software does not check signatures. Stored on your server and masked in the admin. |
| **Grace period after expiry** | How long an expired license keeps working before it is refused. Default 14 days. |

## Where it appears

**On the storefront**

- Licenses tab in My Account with key, status, sites in use (or no limit) and expiry
- Deactivate a site from the account page

**In the admin**

- Licenses list with search and status filter
- License detail with per-site activation history
- Edit sites allowed and expiry
- Revoke, reinstate, clear activations, regenerate
- Bulk actions
- Licenses section on the Reports screen

## For developers

**REST routes**

- `GET /ambikly-pro/v1/reports/licenses`
- `POST /ambikly-pro/v1/licenses/activate`
- `POST /ambikly-pro/v1/licenses/deactivate`
- `POST /ambikly-pro/v1/licenses/check`
- `POST /ambikly-pro/v1/account/licenses/{id}/sites/{activation}/deactivate`
- `GET /ambikly-pro/v1/admin/licenses`
- `GET /ambikly-pro/v1/admin/licenses/{id}`
- `POST /ambikly-pro/v1/admin/licenses/{id}/revoke`
- `POST /ambikly-pro/v1/admin/licenses/{id}/reinstate`
- `POST /ambikly-pro/v1/admin/licenses/{id}/clear-activations`
- `POST /ambikly-pro/v1/admin/licenses/{id}/regenerate`
- `POST /ambikly-pro/v1/admin/licenses/{id}`
- `POST /ambikly-pro/v1/admin/licenses/{id}/activations/{activation}/deactivate`
- `POST /ambikly-pro/v1/admin/licenses/bulk`
- `GET /ambikly-pro/v1/updates/{slug}`
- `GET /ambikly-pro/v1/updates/{slug}/download`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_account_tabs`
- `ambikly_pro_trusted_proxy_headers`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### How are the public endpoints protected?

The license key is the credential, and each endpoint is rate limited per connecting IP address. Sites behind a trusted proxy can opt in to proxy headers with the ambikly_pro_trusted_proxy_headers filter.

### How do I give a key unlimited sites?

Leave Sites allowed empty on the key. It then activates on any number of sites, the account page says "no limit", and the Licenses report leaves it out of the seat totals.

### What happens when a license expires?

It keeps working for the grace period you set (14 days by default) and is shown as in its grace period. After that, activation and update requests are refused until the expiry date is moved forward.

### Can a customer activate the same site twice to use two seats?

No. Site identity is derived from the normalized domain, so http vs https, a trailing slash or an extra path all resolve to one seat.

### How are update downloads gated?

The feed and the download require a valid license that has not run out, an active activation for the calling site, and a product slug that matches the license.

## Works well with

[Download Analytics](/addons/download-analytics) · [Subscriptions](/addons/subscriptions)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Software Licensing Pro is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 41 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
