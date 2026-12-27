---
title: Template overrides
description: The seven templates a theme can override (the product card, four email templates, the invoice and the packing slip), how the lookup resolves them, @version and the outdated-copy check, and what is customized another way.
prev:
  text: Database schema
  link: /developers/database
next:
  text: Payment gateway API
  link: /developers/payment-gateways
---

# Template overrides

Ambikly ships a small template system borrowed from the familiar WooCommerce pattern: a helper looks for your file in the theme first and falls back to the plugin's own copy.

As of Ambikly 1.2.5 it covers **seven files**: the product card used in every product grid, the four email templates, the invoice and the packing slip. Everything else is customized a different way, and this page is explicit about which is which so you do not spend an afternoon creating a `wp-content/themes/your-theme/ambikly/checkout.php` that will never be read.

## What is overridable

The list lives in `Ambikly\Support\Templates::CORE`.

| Template name | Plugin file | Copy to | Renders |
|---|---|---|---|
| `shop/product-card.php` | `templates/shop/product-card.php` | `{theme}/ambikly/shop/product-card.php` | One product in a grid: the shop, search results, categories, related products, the product grid and featured product blocks, recently viewed |
| `emails/header.php` | `templates/emails/header.php` | `{theme}/ambikly/emails/header.php` | The opening HTML document and inline styles shared by every transactional email |
| `emails/footer.php` | `templates/emails/footer.php` | `{theme}/ambikly/emails/footer.php` | The closing container and footer for every transactional email |
| `emails/order/notification.php` | `templates/emails/order/notification.php` | `{theme}/ambikly/emails/order/notification.php` | The body of every order email, to the customer and to the admin |
| `emails/store/notification.php` | `templates/emails/store/notification.php` | `{theme}/ambikly/emails/store/notification.php` | The body of an add-on's email (an affiliate application, a vendor payout, an abandoned-cart reminder), with its own optional button |
| `documents/invoice.php` | `src/Templates/invoice.php` | `{theme}/ambikly/documents/invoice.php` | The printable invoice |
| `documents/packing-slip.php` | `src/Templates/packing-slip.php` | `{theme}/ambikly/documents/packing-slip.php` | The packing slip |

Note the two documents: the plugin keeps them under `src/Templates/`, but the theme copy goes under `ambikly/documents/`.

::: warning Keep the product card's hooks
The product card's class names and `data-ambikly-*` attributes are how the add-to-cart button, Quick View, Compare and Wishlist find the card. Keep them in your copy. The variables it receives (`$product`, `$url`, `$inStock`, `$onSale`, `$badges`, `$extras` and the rest) are listed in the file's docblock.
:::

## Versions and the outdated-copy check

Every template carries an `@version` line in its docblock saying when its markup last changed — in Ambikly 1.2.5 that is `@version 1.2.1` for the product card, `1.2.2` for the invoice and the packing slip, and `1.2.0` for the four email templates. Keep that line in your copy, and update it when you bring the copy up to date.

Ambikly scans the active theme (child first, then parent) for files under `ambikly/` and compares each copy's `@version` with the plugin's:

- A copy with **no** `@version` line, or an older one, is **outdated**. Staff who can change the theme see a warning listing each outdated copy on the Plugins, Themes and Dashboard screens and on Ambikly's own screens.
- A file under `ambikly/` that is not one of the seven is listed as **unknown** — usually a typo in the path, or a template that does not exist.

The same data is available over REST for administrators:

```bash
curl -u 'admin:app password' \
  'https://example.com/wp-json/ambikly/v1/system/template-overrides?fresh=1'
```

```json
{
  "success": true,
  "data": {
    "templates": [{ "name": "shop/product-card.php", "version": "1.2.1" }],
    "overrides": [{
      "template": "shop/product-card.php",
      "theme_file": "themes/acme-child/ambikly/shop/product-card.php",
      "theme_version": "1.1.0",
      "core_version": "1.2.1",
      "outdated": true,
      "unknown": false
    }],
    "outdated_count": 1,
    "theme": { "name": "Acme Child", "stylesheet": "acme-child", "template": "acme" }
  }
}
```

The scan is cached for a day in the `ambikly_template_overrides` transient and cleared on a theme switch and after any plugin or theme update; `?fresh=1` rescans now.

## The lookup

The product card and the two documents resolve through `Ambikly\Support\Templates::locate()` (the card renders through `Templates::render()`). The emails resolve through two global functions, `ambikly_locate_template()` and `ambikly_get_template()`, defined in `src/Support/email-helpers.php` inside `if (!function_exists())` guards, so a child theme can replace the functions themselves if it needs to. Both paths use the same theme lookup and the same `ambikly_locate_template` filter.

### `ambikly_locate_template()`

```php
ambikly_locate_template($template_name, $theme_path = '', $default_path = '')
```

Returns the absolute path of the file that should be used. It does not include anything.

The lookup order is:

<ol class="step-list">
  <li><strong>Child theme</strong> — <code>{child theme}/ambikly/{template_name}</code></li>
  <li><strong>Parent theme</strong> — <code>{parent theme}/ambikly/{template_name}</code></li>
  <li><strong>Plugin</strong> — <code>{plugin}/templates/{template_name}</code></li>
</ol>

Steps 1 and 2 are a single call to WordPress's `locate_template()`, which always prefers the child theme's stylesheet directory over the parent's template directory. Step 3 is the fallback, and it is returned even if the file does not exist.

| Argument | Default | Effect |
|---|---|---|
| `$template_name` | required | Path relative to the `ambikly/` folder, for example `emails/order/notification.php` |
| `$theme_path` | `'ambikly/'` | The folder inside the theme to look in |
| `$default_path` | `{plugin}/templates/` | Where to fall back to |

The result passes through the `ambikly_locate_template` filter before it is returned.

### `ambikly_get_template()`

```php
ambikly_get_template($template_name, $args = [], $theme_path = '', $default_path = '')
```

Locates the file, then includes it.

1. Calls `ambikly_locate_template()` with the same arguments.
2. If the located file does not exist, calls `_doing_it_wrong()` with a message naming the template and returns without output.
3. `extract()`s `$args` into the template's scope, so each key becomes a local variable.
4. Fires `ambikly_before_template_part`.
5. `include`s the file.
6. Fires `ambikly_after_template_part`.

Because `$args` is extracted rather than passed as an array, a template reads `$heading`, not `$args['heading']`. Always null-coalesce in your own copies — `<?php echo esc_html($heading ?? ''); ?>` — because an arg can be absent.

## Hooks around the system

| Hook | Type | Arguments | Fires |
|---|---|---|---|
| `ambikly_locate_template` | filter | `string $template`, `string $template_name`, `string $theme_path`, `string $default_path` | On every lookup, for all seven templates, before the path is returned |
| `ambikly_template_args` | filter | `array $args`, `string $template_name` | Before the product card renders: change the variables it receives |
| `ambikly_before_template_part` | action | `string $template_name`, `string $located`, `array $args` | Immediately before an email template or the product card is included |
| `ambikly_after_template_part` | action | `string $template_name`, `string $located`, `array $args` | Immediately after an email template or the product card is included |

The invoice and packing slip are included directly after `Templates::locate()`, so `ambikly_template_args` and the two actions do not fire for them; use their context filters (below).

### Redirecting a template from a plugin

Use the filter when the file lives somewhere other than a theme — in your own plugin, for example.

```php
add_filter('ambikly_locate_template', function ($template, $template_name) {
    if ($template_name === 'emails/order/notification.php') {
        $mine = plugin_dir_path(__FILE__) . 'templates/ambikly-order-notification.php';
        if (file_exists($mine)) {
            return $mine;
        }
    }
    return $template;
}, 10, 2);
```

Always check `file_exists()` before returning your path. Returning a path that does not exist produces a `_doing_it_wrong()` notice and an empty email body.

### Appending without copying the file

The two actions let you add markup around a template without maintaining a copy of it, which means you keep getting upstream fixes.

```php
add_action('ambikly_after_template_part', function ($template_name, $located, $args) {
    if ($template_name !== 'emails/order/notification.php') {
        return;
    }
    if (($args['email_to'] ?? '') !== 'customer') {
        return;
    }
    echo '<tr><td class="content-block aligncenter" style="padding:16px;">'
       . '<a href="https://acme.example/returns">Start a return</a>'
       . '</td></tr>';
}, 10, 3);
```

This fires inside `ambikly_get_template()`'s output buffer, so the markup lands in the email body in document order.

For order emails specifically, `ambikly_order_email_extras` is usually the better tool — it is a filter designed for exactly this, takes the `Order` object, and does not require you to know the table markup.

## What is **not** overridable

### The rest of the storefront

Apart from the product card, storefront markup — the product page, cart, checkout and account area — is generated in `src/Frontend/Storefront.php` and emitted by the blocks and shortcodes. There is no `templates/single-product.php`, no template hierarchy; creating `{theme}/ambikly/single-product.php` has no effect (it is listed as an unknown copy).

The cart and checkout are left out on purpose: the browser redraws them after every change, so a PHP copy would be replaced the moment a shopper touched a quantity.

Customize the storefront with these, in roughly increasing order of effort:

| Tool | Good for |
|---|---|
| CSS in your theme | Colors, spacing, typography, hiding elements, layout tweaks |
| Block attributes | Column counts, product counts, which sections a page shows — see [Blocks & store pages](/blocks) |
| Shortcode attributes | The same, outside the block editor — see [Shortcodes](/shortcodes) |
| `ambikly_*` filters | Adding badges, buttons, account tabs, checkout fields, extra HTML at defined points |
| `ambikly_product_detail_body` action | Injecting a block of markup into the product detail layout |
| The product card template | Restructuring the card itself |

The storefront markup carries stable class names, so CSS reaches most of what you would otherwise want a template for. [Themes & template overrides](/themes) covers the storefront side in more detail for non-developers.

The filters most often reached for:

```php
// A badge on every product card in a grid.
add_filter('ambikly_product_card_badges', function (array $badges, $product) {
    if (!empty($product->featured)) {
        $badges[] = ['key' => 'featured', 'label' => __('Staff pick', 'acme')];
    }
    return $badges;
}, 10, 2);

// An extra button beneath the add-to-cart form.
add_filter('ambikly_product_detail_actions', function (array $extras, $productId) {
    $url = add_query_arg('product', (int) $productId, home_url('/contact'));
    $extras[] = '<a class="acme-ask" href="' . esc_url($url) . '">Ask a question</a>';
    return $extras;
}, 10, 2);

// An extra tab in the account area.
add_filter('ambikly_account_tabs', function (array $tabs) {
    $tabs['warranty'] = __('Warranty', 'acme');
    return $tabs;
});
```

See [Hooks & filters](/developers/hooks) for the full list.

### Invoices and packing slips: data first

Both documents can be copied into the theme (above), but the context filters are usually the better extension point: they receive the array that becomes the template's variables, so you add or replace data rather than maintain a copy of the markup.

| Document | Filters and actions |
|---|---|
| Invoice | `ambikly_invoice_context`, `ambikly_invoice_logo_url`, `ambikly_invoice_after`, `ambikly_invoice_pdf_renderer` |
| Packing slip | `ambikly_packing_slip_context`, `ambikly_packing_slip_after` |

```php
add_filter('ambikly_invoice_context', function (array $context) {
    $context['company_registration'] = 'Acme Ltd — Reg. 12345678';
    $context['payment_terms']        = 'Net 30';
    return $context;
});

add_filter('ambikly_invoice_logo_url', function () {
    return 'https://acme.example/wp-content/uploads/invoice-logo.png';
});

add_action('ambikly_invoice_after', function ($order) {
    echo '<p class="acme-invoice-note">Questions? billing@acme.example</p>';
});
```

::: warning `ambikly_invoice_pdf_renderer` has no core implementation
Requesting `?format=pdf` on an invoice applies this filter, gets `null` back, and falls back to rendering HTML. To get real PDFs, return PDF bytes from a renderer of your own:

```php
add_filter('ambikly_invoice_pdf_renderer', function ($pdf, $html, $order) {
    $dompdf = new \Dompdf\Dompdf();
    $dompdf->loadHtml($html);
    $dompdf->render();
    return $dompdf->output();
}, 10, 3);
```
:::

### Admin screens

The admin is a compiled React application. There is no PHP template layer and no override mechanism. Extend it through the [REST API](/developers/rest-api) and, on the Pro side, through the [Addon SDK](/developers/addon-sdk).

## Worked example: overriding the order notification email

Change the customer's order confirmation to add a delivery-estimate line and a support footer, keeping the shared header and footer.

### 1. Copy the file

```bash
cd wp-content
mkdir -p themes/your-child-theme/ambikly/emails/order
cp plugins/ambikly/templates/emails/order/notification.php \
   themes/your-child-theme/ambikly/emails/order/notification.php
```

The directory structure inside `ambikly/` must match the plugin's `templates/` exactly. `emails/order/notification.php`, not `notification.php`.

### 2. Know what you receive

`ambikly_get_template()` extracts these into scope:

| Variable | Type | Contains |
|---|---|---|
| `$heading` | string | The large heading above the greeting |
| `$greetings` | string | The "Hi {name}," line |
| `$byline_text` | string | The body paragraph. Limited HTML is allowed |
| `$email_to` | string | `'customer'` or `'admin'`. Toggles the admin-only "View order" link |

Any variable can be absent. Null-coalesce every one.

### 3. Edit your copy

```php
<?php
/**
 * Order notification body — Acme override.
 *
 * @var string $heading
 * @var string $greetings
 * @var string $byline_text
 * @var string $email_to  'customer' or 'admin'
 */
if (!defined('ABSPATH')) {
    exit;
}

$allowed = [
    'a'      => ['href' => [], 'target' => [], 'rel' => []],
    'br'     => [],
    'strong' => [],
    'em'     => [],
    'b'      => [],
    'i'      => [],
];
?>
<table class="main" width="100%" cellpadding="0" cellspacing="0">
    <tr>
        <td class="content-wrap aligncenter">
            <table width="100%" cellpadding="0" cellspacing="0">
                <tr>
                    <td class="content-block">
                        <h1 class="aligncenter"><?php echo esc_html($heading ?? ''); ?></h1>
                    </td>
                </tr>
                <tr>
                    <td class="content-block aligncenter">
                        <?php echo esc_html($greetings ?? ''); ?><br><br>
                        <?php echo wp_kses($byline_text ?? '', $allowed); ?>
                    </td>
                </tr>

                <?php if (($email_to ?? '') === 'customer') : ?>
                <tr>
                    <td class="content-block aligncenter">
                        <p><strong><?php esc_html_e('Estimated delivery: 3–5 business days.', 'acme'); ?></strong></p>
                        <p>
                            <?php esc_html_e('Questions about this order?', 'acme'); ?>
                            <a href="https://acme.example/support">acme.example/support</a>
                        </p>
                    </td>
                </tr>
                <?php endif; ?>
            </table>
        </td>
    </tr>
</table>
```

Escape everything. `esc_html()` for plain strings, `wp_kses()` with an allow-list for anything that may legitimately contain markup.

### 4. Smart tags still work

Smart tags such as `{{order_number}}` and `{{order_total}}` are substituted **after** the template renders, so a literal tag in your template resolves normally.

```php
<p><?php echo esc_html__('Order', 'acme') . ' {{order_number}}'; ?></p>
```

Available tags on every order email: `{{order_number}}`, `{{order_total}}`, `{{order_status}}`, `{{payment_method}}`, `{{customer_email}}`, `{{customer_first_name}}`, `{{customer_name}}`, `{{order_items}}`, `{{order_details}}`, `{{order_url}}`, `{{invoice_url}}`, `{{order_admin_url}}`, `{{payment_instructions}}`, `{{payment_url}}`, `{{payment_link}}`, `{{home_url}}`, `{{blog_info}}`. The status change email adds `{{old_status}}` and `{{new_status}}`; the refund email adds `{{refund_amount}}`, `{{refund_items}}`, `{{refund_reason}}` and `{{refunded_total}}`. The Emails screen lists the tags each email takes. Add your own with `ambikly_all_smart_tags`:

```php
add_filter('ambikly_all_smart_tags', function (array $tags, $order) {
    $tags['{{tracking_url}}'] = $order ? acme_tracking_url($order->id) : '';
    return $tags;
}, 10, 2);
```

### 5. Test it

Send a test from <span class="screen-path">Ambikly → Emails</span>, or place a real test order. If your copy is not picked up, check the path — it must be `{theme}/ambikly/emails/order/notification.php`. A copy in the child theme wins over the parent's. `GET /system/template-overrides` lists the copy Ambikly found, so a wrong path shows up there as an unknown file.

### 6. Keep it maintained

A copied template is frozen. When a plugin update changes the original, its `@version` goes up and Ambikly lists your copy as outdated (see [Versions and the outdated-copy check](#versions-and-the-outdated-copy-check)) — but your copy keeps the old markup until you update it. Diff yours against `plugins/ambikly/templates/emails/order/notification.php` after each update:

```bash
diff wp-content/themes/your-child-theme/ambikly/emails/order/notification.php \
     wp-content/plugins/ambikly/templates/emails/order/notification.php
```

This is the reason to prefer `ambikly_order_email_extras` or `ambikly_after_template_part` when you are only appending something. Neither one goes stale.

## Which emails exist

The free core's editable order emails are listed on <span class="screen-path">Ambikly → Emails</span>, and all of them render through the same `emails/order/notification.php` body:

| Email | Audience |
|---|---|
| Order notification | Customer, admin |
| Order status change | Customer, admin |
| Order refund | Customer, admin |

Each has its own on/off switch, subject and body, preview and test send. Subject and body text can be changed there without touching a template at all, or through the [email filters](/developers/hooks). The customer also receives a payment link email for an unpaid order, sent from the order screen.

Add-on emails — Pro's affiliate, vendor, abandoned-cart and similar messages, or your own — are registered on the `ambikly_store_emails` filter and render through `emails/store/notification.php`. Once registered, they appear on the same Emails screen with the same switch, subject, body, preview and test send.

## Next

[Payment gateway API](/developers/payment-gateways) covers adding a payment method to checkout.
