---
title: "Multi-Currency"
description: "Shoppers browse, pay and get their emails in their own currency, while your catalog, settings and reports stay in the store currency. Answers the free plugin's currency…"
prev:
  text: "Loyalty Points"
  link: /addons/loyalty-points
next:
  text: "Multi-vendor"
  link: /addons/multi-vendor
---

# Multi-Currency <span class="pro-pill">PRO</span>

> Shoppers browse, pay and get their emails in their own currency, while your catalog, settings and reports stay in the store currency.

<p><strong>Category:</strong> Checkout · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Multi-Currency</span></p>

## What it does

Answers the free plugin's currency filters, so every amount that enters the cart or is printed (product prices, shipping costs, fixed coupons and their minimums) is converted into the shopper's currency, and the order, the charge, the emails, refunds and renewals follow in that currency. You list the currencies you sell in, each with a rate, a rounding rule for product prices (exact, up to .99, up to a whole number or up to a step), decimals, symbol and position, the countries that see it first and the payment methods allowed for it. Rates can follow the European Central Bank's daily reference rates, with an optional markup, or be typed by hand; a rate that moves more than 20% in a day is held for you to check. Fixed prices can be entered for a product, a variation or a pricing plan. Each order keeps the rate it was sold at, so reports add everything up in your store currency at each order's own rate, and a subscription renews in its currency at the amount it was sold at.

## Capabilities

- Prices, shipping, fixed coupons, checkout, emails and refunds in the shopper's currency
- Daily rates from the European Central Bank (about 30 currencies), free and keyless, or rates set by hand
- Optional markup on updated rates to cover card fees and conversion spread
- A rate that moves more than 20% in a day is held for review instead of repricing the catalog
- Rounding per currency for product prices: exact, up to .99, up to a whole number, or up to a step such as 0.50 or 100
- Fixed prices per product, variation or pricing plan, used as entered with no rate or rounding
- A discount on a fixed price (a flash sale, a tier) keeps the same percentage
- Currency chosen by the shopper's billing country or the country a CDN reports (CF-IPCountry and similar); no outside service is called
- Payment methods allowed per currency
- Each order keeps its currency and rate; reports add up in the store currency with each order's own rate
- Subscriptions renew in their own currency at the amount they were sold at
- Switcher as a corner widget, a block, a shortcode or a menu item; works without JavaScript
- Page caches stay correct: pages in another currency are never cached, and LiteSpeed, WP Rocket and WP Super Cache learn the cookie
- Admin, cron, WP-CLI and staff REST routes always work in the store currency

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Multi-Currency</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: corner currency switcher on every store page (bottom left or bottom right).</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Multi-Currency</span>.

| Setting | What it controls |
| --- | --- |
| **Choose the currency by the shopper’s country** | A first visit uses the currency of the country in the shopper’s saved billing address, or the country your host or CDN reports (Cloudflare’s CF-IPCountry and similar). Nothing is sent to an outside service. A shopper’s own choice always wins. On by default. |
| **Currency switcher on every store page** | A small switcher in a corner of the screen. You can also place the Currency switcher block, the [ambikly_currency_switcher] shortcode, or add it to a menu below. Default “Bottom left”. |
| **Switcher shows** | Choose Symbol and code (€ EUR), Code (EUR) or Name (Euro). Default “Symbol and code (€ EUR)”. |
| **Add the switcher to a menu** | The switcher is added at the end of the menu in this location. A block theme places the Currency switcher block in its header instead. Default “None”. |
| **Update rates every day** | From the European Central Bank’s daily reference rates (about 30 currencies; free, no account, and nothing about your store is sent). A currency the bank does not publish keeps the rate you enter. A rate that moves more than 20% in a day is held for you to check. Off by default. |
| **Add to updated rates (%)** | Covers your card fees and the spread when your payment provider converts the money back. 0 to use the bank’s rates as they are. Default 0. Shown when “Update rates every day” is on. |

## Where it appears

**On the storefront**

- Corner currency switcher on every store page (bottom left or bottom right)
- Currency switcher block (ambikly-pro/currency-switcher)
- [ambikly_currency_switcher] shortcode
- Switcher added to the end of a classic theme's Primary or Footer menu
- Prices, cart, checkout and order emails in the chosen currency

**In the admin**

- Currencies the store sells in: rate, automatic update, rounding, decimals, symbol, position, countries and payment methods per currency
- Fetch rates now, with rates held for a look listed for approval
- Prices in other currencies card on the product editor, for products, variations and plans
- Multi-currency report that adds orders up in the store currency

## Third-party services

This add-on talks to:

- European Central Bank daily reference rates (public XML feed, no account, nothing about the store is sent)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/multi-currency/currencies`
- `POST /ambikly-pro/v1/multi-currency/currencies`
- `POST /ambikly-pro/v1/multi-currency/rates/update`
- `GET /ambikly-pro/v1/multi-currency/report`
- `GET /ambikly-pro/v1/multi-currency/products/{id}`
- `POST /ambikly-pro/v1/multi-currency/products/{id}`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_active_currency`
- `ambikly_currency_rate`
- `ambikly_currency_convert`
- `ambikly_money_format`
- `ambikly_payment_gateway_allowed`
- `ambikly_checkout_order_meta`
- `ambikly_order_created`
- `ambikly_subscription_renewed`
- `ambikly_subscription_renewal_failed`
- `ambikly_pro_currency_rates`
- `template_redirect`
- `wp_head`
- `send_headers`
- `rest_post_dispatch`
- `wp_nav_menu_items`
- `wp_footer`
- `wp_enqueue_scripts`
- `init`
- `litespeed_vary_cookies`
- `rocket_cache_dynamic_cookies`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### How is a shopper's currency chosen?

In this order: a choice made in the switcher (kept in a cookie), then, with country detection on, the country of a signed-in customer's billing address or the country your host or CDN reports in a request header, and otherwise the store currency. A shopper's own choice always wins.

### Which payment methods charge in the shopper's currency?

The order is placed in the shopper's currency, and the payment method charges that currency in its smallest unit. You can limit each currency to the payment methods that take it; a method that does not support a currency is not offered for it.

### What happens to gift cards, store credit and loyalty points?

A gift card stays in the currency it was bought in and is used when the shopper pays in that currency. Store credit is a store-currency balance, used when paying in the store currency. Loyalty points are worth the same everywhere: their value is converted.

### Do my reports get mixed currencies?

No. Each order keeps the rate it was sold at, and the reports add orders up in your store currency at those rates, never today's.

### Will a page cache show the wrong currency?

No. A page drawn in another currency is never cached, so every cached page is in the store currency, and a small script reloads a cached page once in the shopper's currency when their cookie names another one.

## Works well with

[Subscriptions](/addons/subscriptions) · [Flash Sales](/addons/flash-sales) · [Dynamic Pricing](/addons/dynamic-pricing) · [Gift Cards](/addons/gift-cards) · [Loyalty Points](/addons/loyalty-points) · [Quick View](/addons/quick-view)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Multi-Currency is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
