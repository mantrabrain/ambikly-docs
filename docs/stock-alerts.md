---
title: Back-in-stock alerts
description: Let shoppers ask to be emailed when a sold-out product or variant is back. Double opt-in for guests, batched sending, the Stock alerts list, CSV export and the settings.
prev:
  text: Inventory & stock
  link: /inventory
next:
  text: Import & export (CSV)
  link: /import-export
---

# Back-in-stock alerts

Since Ambikly 1.2.4, a sold-out product, or a sold-out variant once it is chosen, offers **Email me when it's back** instead of Add to cart. Each shopper who asks gets one email when it returns. The feature is in the free plugin and on by default.

## What the shopper sees

- **On the product page** (the classic page, the `[ambikly_product]` shortcode and the Single Product blocks alike), a sold-out product shows the alert form where Add to cart would be. For a variable product, the form appears once a sold-out variant is chosen, or from the start when every variant is sold out. A product on backorder counts as in stock, so it never shows the form.
- **On product cards, the Add to cart block and the page-builder button** (since 1.2.5), a sold-out item shows **Notify me**, which opens the same form in a dialog, with no page load. Without JavaScript it links to the product page. After the shopper asks, keyboard focus moves to the answer.
- **Without JavaScript**, a variable product's page offers a list of its sold-out options to choose from.
- A variant is named by its options ("Size: 7, Color: White") in the form, the email, the Stock alerts list, the CSV and the personal data export.

### Guests confirm first, signed-in shoppers don't

| Who asks | What happens |
|---|---|
| A guest | They are sent a **Stock alert confirmation** email and are on the list only after clicking **Confirm my alert**. Nobody can sign someone else up. The page tells every guest the same thing, "Almost done: check your inbox and click the link to confirm. If you already confirmed, you are on the list.", so it never reveals whether an address has an account or was already on the list. |
| A signed-in shopper, for their own account address | On the list at once: "You are on the list. We will email … once, when it is back." |

Asking again for something already asked for changes nothing. Asking after an alert went out, or after unsubscribing, starts over. To stop abuse, one IP address can ask 10 times in 15 minutes and one email address 5 times an hour; past that the shopper sees "Too many requests. Please wait a few minutes and try again."

## When the alerts go out

The moment stock returns, from any source (the product editor, the Stock & prices grid, bulk edit, a CSV import, the REST API, a refund restock or a cancelled order), Ambikly starts sending:

- Alerts go out **in batches of 50**, each run scheduling the next while more are waiting, so a long list never slows the store.
- An hourly sweep catches stock that came back another way, such as a status written straight to the database.
- Each shopper is emailed **once**. Two runs never email the same shopper twice, and a send the mail server refuses is tried again on the next run.

Every email carries a one-click unsubscribe link (which asks to confirm first) and a `List-Unsubscribe` header for mail apps.

## The emails

Both are customer emails on <span class="screen-path">Ambikly → Settings → Emails &amp; notifications</span>, each with its own switch, subject, wording, preview and test send. See [Emails](/emails).

| Email | Default subject | Sent |
|---|---|---|
| **Back in stock** | It is back: {{product_name}} | Once to each shopper on the list, with the product's name, picture, price and a **Shop it now** button |
| **Stock alert confirmation** | Confirm your alert for {{product_name}} | To a guest who asks, with the **Confirm my alert** button |

Turning off **Stock alert confirmation** means guests can no longer ask for alerts; signed-in shoppers still can. With **Back in stock** off, requests are kept, but nobody is emailed until it is turned on again.

## See who is waiting

Go to <span class="screen-path">Ambikly → Products → Stock &amp; prices</span> and switch to **Stock alerts**. "Alerts go out by themselves when stock comes back, 50 at a time. Guests are counted once they confirm their address."

- Each product or variant shows how many shoppers are **Waiting** (and how many guests have not confirmed yet), the **Oldest request** and its **Stock**. Filter by **All**, **Back in stock** or **Still sold out**.
- **View list** shows each shopper's **Email**, **Status**, the date they **Asked on** and the date they were **Emailed on**.
- **Send now** sends the alerts of an item that is back without waiting for the next run ("%1$d sent. The other %2$d go out in the next few minutes." for a long list).
- **Export CSV** downloads the list. **Delete** removes requests.
- Search by product or SKU.

A product's editor also notes how many shoppers are waiting for it, with the oldest request and a **View stock alerts** link.

## Turn it on or off

The switch is **Back-in-stock alerts** under <span class="screen-path">Ambikly → Settings → Products &amp; inventory</span>, on by default. Off, shoppers cannot ask for alerts and none are sent; the Stock alerts view says so. Existing requests are kept.

## Privacy

The list holds the shopper's email address, the product or variant, and the dates. It is included in WordPress's personal data export and erasure (<span class="screen-path">Tools → Export Personal Data</span> and <span class="screen-path">Erase Personal Data</span>), with each variant named by its options.

## For developers

- Table: `ambikly_stock_alerts` (schema 2.26.0). See [Database schema](/developers/database).
- Routes: the storefront form posts to a public `ambikly/v1` route; the admin list, send and export routes need the store permissions. See [Endpoint reference](/developers/endpoints).
- Hooks: `ambikly_stock_alerts_enabled`, `ambikly_stock_alerts_offered`, `ambikly_stock_alert_page`, and the actions `ambikly_stock_alert_subscribed`, `ambikly_stock_alert_confirmed`, `ambikly_stock_alert_sent` and `ambikly_stock_alert_unsubscribed`. See [Hooks & filters](/developers/hooks).

## Next

- [Inventory & stock](/inventory): tracked stock, backorders and low-stock alerts to the store
- [Emails](/emails)
