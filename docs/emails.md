---
title: Emails
description: The Emails & notifications screen, every email Ambikly sends, the complete smart-tag table, every option key, deliverability notes, and how to preview and test.
prev:
  text: "Invoices & packing slips"
  link: /invoices
next:
  text: "Customers"
  link: /customers
---

# Emails

Ambikly sends transactional email through WordPress's own `wp_mail()`. This page covers the Emails screen, exactly which emails exist, the smart tags you can put in them, and how to test that they arrive.

## The Emails screen

Open <span class="screen-path">Ambikly → Settings → Emails & notifications</span> (in the Operations group of Settings). The screen is a list of every email your store sends and who gets it, grouped by what it is about, with the shared **General** settings summed up at the top. Each row shows whether the email is on for the customer and for the store, and opens a screen of its own for that email, where you change its subject and wording, preview it or send yourself a test. Changes are saved with the **Save changes** button; nothing saves as you type.

The free core sends these emails, each with a customer and a store (admin) copy where it makes sense:

| Email | Sent to | When |
|---|---|---|
| Order notification | Customer and store | An order is placed, and for the customer again when it is paid |
| Order status change | Customer and store | An order moves to a new status |
| Order refund | Customer and store | A refund is recorded on the order, full or partial |
| Order note | Customer | Staff add a note marked for the customer to an order |
| Low stock | Store | An order drops a tracked product to or below its low-stock threshold |
| Out of stock | Store | An order sells a tracked product's last unit |
| Back in stock | Customer | A sold-out product or variant a shopper asked about is back. See [Back-in-stock alerts](/stock-alerts) |
| Stock alert confirmation | Customer | A guest asks for a back-in-stock email, to confirm the address is theirs |
| Store digest | Store | A summary of the store's sales, every day or every week at the time you choose |

Pro add-ons that email people about something other than an order (an affiliate's application, a gift card, an abandoned-cart reminder) add their own emails to the same list, with the same switch, wording, preview and test send, while the add-on is on.

::: warning What there is no email for
There is **no shipping-notification email** in the free core. Moving an order to a shipped or completed status sends the status-change email, which you can word as you like. For tracking numbers and a shipping email, use the [Shipment Tracking](/addons/shipment-tracking) add-on.

The customer's copy of a paid order's email lists the buyer's download links, inside the order card, with the date each link stops working where there is one. The same `ambikly_order_email_extras` hook lets an add-on add content there.
:::

## General settings

| Setting | Option key | What it does | Default |
|---|---|---|---|
| Disable all emails | `ambikly_disable_all_email` | Master kill switch. Stops every Ambikly transactional email. | Off (`no`) |
| Admin email recipients | `ambikly_admin_email_recipient_lists` | One address per line. Receives every admin-targeted Ambikly email. Falls back to the WordPress admin email when empty. | Empty |
| "From" name | `ambikly_email_from_name` | Display name on outgoing customer email. Falls back to the store's `from_name` setting, then to the site title. | Empty |
| "From" email address | `ambikly_email_from_address` | From and Reply-To address on outgoing customer email. Falls back to the store's `from_email` setting, then to the WordPress admin email. | Empty |
| Hide "Powered by Ambikly" footer | `ambikly_disable_powered_by_link_on_email` | Removes the credit line from every transactional email footer. | Off (`no`) |

The three toggles store the literal strings `yes` and `no`, not booleans. The recipient list is split on newlines and commas, and each entry is sanitized as an email — invalid entries are dropped silently.

<div class="ui-tip"><strong>Tip:</strong> An empty From name or From address is not simply "unset" — PHPMailer rejects a message with a blank From outright. Ambikly guards against this by falling through to the store settings and then to the site defaults whenever either field is an empty string.</div>

## Per-email settings

Each email has three settings for each of its recipients.

| Setting | Option key pattern |
|---|---|
| Enabled | `ambikly_enable_email_{event}_{audience}` |
| Subject | `ambikly_{event}_subject_for_{audience}` |
| Content | `ambikly_{event}_content_for_{audience}` |

`{event}` is the email's id — `order`, `order_status_change`, `order_refund`, or the id an add-on or the store registered on the `ambikly_store_emails` filter. `{audience}` is `customer` or `admin`. So, for example, the order notification's enable keys are:

- `ambikly_enable_email_order_customer`
- `ambikly_enable_email_order_admin`

The order emails default to on. An email only sends when both the master switch is off *and* its own toggle is on.

**Leaving a subject or content field blank restores the built-in default.** The plugin deletes the option row rather than storing an empty string, which is what makes the fallback work. The placeholder text in each field shows you what the default is.

Content is filtered through `wp_kses_post`, so ordinary HTML survives but scripts do not. You supply only the inner body — the shared header and footer wrap it, so you cannot break the email's outer HTML by editing a subject line.

## When each email fires

| Email | Fires on | Notes |
|---|---|---|
| Order notification → customer | Order created, **and** again when the order is paid | Skipped at creation time for a digital-only order, because the real confirmation goes out at payment time. |
| Order notification → admin | Order created | Only at creation, not again on payment. |
| Order status change → customer | Every status transition | Needs a `customer_email` on the order. |
| Order status change → admin | Every status transition | Skipped when the admin recipient list resolves to nothing. |
| Order refund → customer | A refund is recorded on the order | After everything the refund sets off (stock, licenses, add-ons), so the email describes the order as it ends up. Needs a `customer_email`. The `ambikly_send_order_refund_email` filter can stop it. |
| Order refund → admin | A refund is recorded on the order | Skipped when the admin recipient list resolves to nothing. |

The customer order email splices in anything returned by the `ambikly_order_email_extras` filter just before the closing table of the body shell. Nothing in the free core hooks it; it is there so an add-on can add content, such as license keys, without forking the layout.

## Smart tags

Smart tags are `{{double_brace}}` tokens replaced in both the subject and the body at send time.

| Tag | Expands to | Shown in the UI |
|---|---|---|
| `{{order_number}}` | The order number, falling back to the order id | Yes |
| `{{order_total}}` | The order total, formatted in the order's currency | Yes |
| `{{customer_email}}` | The order's customer email | Yes |
| `{{customer_first_name}}` | The billing first name, or "there" when unknown | Yes |
| `{{customer_name}}` | The billing full name, falling back to the email, then "there" | Yes |
| `{{invoice_url}}` | The tokenized invoice URL for this order | Yes |
| `{{blog_info}}` | The site title | Yes |
| `{{home_url}}` | The site home URL | Yes |
| `{{order_items}}` | A table of the order's items | Yes |
| `{{order_details}}` | The order's totals and addresses block | Yes |
| `{{order_url}}` | The customer's link to the order | Yes |
| `{{payment_url}}` | The pay-for-order address of an unpaid order | Yes |
| `{{payment_link}}` | A ready-made payment button block for an unpaid order | Yes |
| `{{payment_instructions}}` | The payment method's instructions, such as bank details | Yes |
| `{{old_status}}` | The status the order left | Status-change emails only |
| `{{new_status}}` | The status the order moved to | Status-change emails only |
| `{{refund_amount}}`, `{{refund_items}}`, `{{refunded_total}}`, `{{refund_reason}}` | This refund's amount and lines, everything refunded so far, and the reason given | Refund emails only |
| `{{order_status}}` | The order's current status slug | **No** |
| `{{payment_method}}` | The payment method title, e.g. "Direct Bank Transfer" | **No** |
| `{{order_admin_url}}` | A deep link to the order in the Ambikly admin | **No** |

The last three work in every Ambikly email even though the token chips on the Emails screen do not list them. `{{order_admin_url}}` is particularly useful in the admin templates — it takes a staff member straight to the order.

`{{old_status}}` and `{{new_status}}` expand to the status in plain words ("on hold", not `on-hold`). `{{order_status}}` is still the raw slug.

<div class="ui-tip"><strong>Tip:</strong> Click any token chip under a template's content field to copy it.</div>

Add your own tags with the `ambikly_all_smart_tags` filter. Keys arrive already wrapped in braces:

```php
add_filter('ambikly_all_smart_tags', function ($tags, $order) {
    $tags['{{tracking_url}}'] = 'https://track.example.com/' . $order->order_number;
    return $tags;
}, 10, 2);
```

## Subject and message filters

Every subject and body passes through a filter, giving eight hooks in total. They run after the stored option and before smart-tag substitution, so a filtered value can still contain tags.

| Hook | Type | Changes |
|---|---|---|
| `ambikly_order_subject_to_customer` | Filter | Order notification subject, customer |
| `ambikly_order_message_to_customer` | Filter | Order notification body, customer |
| `ambikly_order_subject_to_admin` | Filter | Order notification subject, admin |
| `ambikly_order_message_to_admin` | Filter | Order notification body, admin |
| `ambikly_order_status_change_subject_to_customer` | Filter | Status change subject, customer |
| `ambikly_order_status_change_message_to_customer` | Filter | Status change body, customer |
| `ambikly_order_status_change_subject_to_admin` | Filter | Status change subject, admin |
| `ambikly_order_status_change_message_to_admin` | Filter | Status change body, admin |

Two more hooks wrap every send: `ambikly_email_send_before` and `ambikly_email_send_after`, both with no arguments. They are useful for swapping in an SMTP configuration around Ambikly's mail only.

<div class="ui-warn"><strong>Careful:</strong> <code>ambikly_email_from_name</code> and <code>ambikly_email_from_address</code> are WordPress <strong>options</strong>, not filters. Use <code>update_option()</code>, not <code>add_filter()</code>.</div>

## Stock alerts and the store digest

**Low stock** and **Out of stock** are on the Emails screen like the order emails, with a switch, a subject and wording you can change, a preview and a test send. They go to the store's admin recipients.

- The threshold comes from the product's own low-stock threshold when set, otherwise from **Low stock threshold** under <span class="screen-path">Ambikly → Settings → Products & inventory</span>.
- Digital line items are skipped — they have no stock.
- Their smart tags are `{{product_name}}`, `{{product_sku}}`, `{{stock_quantity}}`, `{{low_stock_threshold}}` and `{{product_edit_url}}`.

**Store digest** is a summary for the owner. Its screen adds **How often** (every day or every week), the day of the week and the time.

All three obey "Disable all emails". See [Inventory & stock](/inventory).

## The hard-coded company invitation

One email is not on the Emails screen and cannot be edited there: the **company buyer invitation**, sent when you invite someone onto a B2B company account. Subject: "You've been added to {company} on {site}". The body tells them they can now place orders on that company's terms and asks them to sign in or register with that email address. It has no toggle. See [B2B companies & Net Terms](/b2b-companies).

## Deliverability

Customer email and admin email are sent with deliberately different headers.

| | Customer email | Admin email |
|---|---|---|
| `From` header | Set to your configured From name and address | **Not set** |
| `Reply-To` | Your configured From address | Your configured From address |
| `Content-Type` | `text/html; charset=UTF-8` | `text/html; charset=UTF-8` |

Admin notifications deliberately omit the From header so WordPress's own default sender applies — an address on the site's own domain. That keeps admin mail SPF-aligned and stops it being filed as spoofed when your From address is on a different domain from the server sending the mail.

Recipients are sent one message each, not one message with multiple recipients, so a single bad address in the admin list cannot suppress the rest.

Further deliverability notes:

- Ambikly does not bundle an SMTP layer. If your host's PHP mail is unreliable, install a dedicated SMTP plugin — it will pick up these messages like any other `wp_mail()` call.
- Set a From address on a domain you control and that your SPF record authorizes.
- The "Powered by Ambikly" footer link is the only outbound link in the default templates. Removing it with the General toggle is fine and does not affect anything else.

## Previewing

Each template has a **Preview ↗** link that opens the resolved HTML body in a new tab, with smart tags already expanded.

- The preview uses your **most recently created real order** as sample data. If the store has no orders yet, a stub order numbered `SAMPLE-1001` totalling $19.00 is used instead.
- Status-change previews always substitute "processing" for `{{old_status}}` and "completed" for `{{new_status}}`. Refund previews use a refund of the whole sample order.
- An add-on's email previews with its own sample values.
- The preview URL is on the front end, in the form `?action=ambikly-email-preview&email_type={event}&email_to={audience}`, and requires `manage_options`.

<div class="ui-warn"><strong>Careful:</strong> Preview renders the <strong>saved</strong> template, not the unsaved text in the editor. Save before previewing.</div>

## Sending a test

Each template has a **Send test** field and button.

<ol class="step-list">
  <li>Enter a recipient address under the template you want to test.</li>
  <li>Click <strong>Send test</strong>. The screen saves your current edits first, so the test reflects what is on screen.</li>
  <li>Check the inbox. A test uses the same sample-order data as the preview.</li>
</ol>

A test is a real send through `wp_mail()`, with the same headers the live email would use — an admin-audience test omits the From header just as the real one does. If `wp_mail()` returns false you get an explicit "wp_mail() returned false. Check your mail configuration." error, which almost always points at the host's mail setup rather than at Ambikly.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| No Ambikly email arrives at all | `ambikly_disable_all_email` is set to `yes`, or the host cannot send mail. Send a test to distinguish the two. |
| Customer emails arrive, admin ones do not | The admin recipient list is empty or contains only invalid addresses. |
| Subject arrives empty | The subject was saved with content that sanitized down to nothing. Clear the field entirely to restore the default. |
| A status-change email did not send | The order has no `customer_email`, or that event's toggle is off. |
| Digital order sent no confirmation at checkout | Expected. The confirmation for a digital-only order goes out at payment time. The customer downloads from the order-received page or their account. |
| A tag printed literally as `{{tag}}` | It is not a real tag. Check the spelling against the table above. |

See also [Troubleshooting](/troubleshooting).

## Permissions

The Emails screen and its REST routes require `manage_options`. Neither the Store Manager nor the Support Agent role, nor a custom role, can reach it — raw HTML editing is deliberately kept to Administrators. See [Roles & permissions](/roles).

## Where to go next

- [Customers](/customers) — the account area customers land in from these emails.
- [Invoices & packing slips](/invoices) — what `{{invoice_url}}` points at.
- [Orders](/orders) — the status transitions that trigger the status-change email.
- [Hooks & filters](/developers/hooks) — the complete hook reference.
