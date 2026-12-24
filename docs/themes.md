---
title: Themes & template overrides
description: What your theme can change in Ambikly. Copy the product card, an email, the invoice or the packing slip into yourtheme/ambikly/, and see outdated copies flagged. The rest is CSS, settings and filters.
prev:
  text: Shortcodes
  link: /shortcodes
next:
  text: Settings reference
  link: /settings
---

# Themes & template overrides

Ambikly works with any WordPress theme. The storefront is rendered by shortcodes and blocks inside your theme's normal page template, so your header, footer, container widths and typography all apply without configuration.

Ambikly has a small set of templates your theme can copy and change: the product card, the emails, the invoice and the packing slip. The rest of the storefront is changed through settings, CSS and filters. This page is precise about where the line falls, because it matters when you plan customization work.

## What you can override, and what you cannot

| Area | Override method |
|---|---|
| Product card (shop, search, categories, related products, the product grid and featured product blocks, recently viewed) | Theme template copy: `shop/product-card.php` |
| Transactional emails | Theme template copies: header, footer, order email body, add-on email body |
| Invoice and packing slip | Theme template copies: `documents/invoice.php`, `documents/packing-slip.php` |
| Product page | Design your own [product page layout](/page-builders#design-one-page-as-the-product-page) with blocks or a page builder |
| Cart and checkout | **No template copy.** CSS, block settings and `ambikly_*` filters and actions |
| Shop, account and thank-you markup | CSS, block, widget and shortcode settings, and `ambikly_*` filters |
| Product URLs | `ambikly_product_permalink` filter |
| Colors, button corners | <span class="screen-path">Settings → Storefront appearance</span>, then your theme's CSS |

::: info Why there is no cart or checkout template
The browser redraws the cart and checkout after every change, so a PHP copy would be replaced the moment a shopper touched a quantity. Change them through their filters and actions and through CSS.
:::

## The template loader

Every template is looked up with WordPress's own `locate_template()`, which checks the child theme first and then the parent theme:

<ol class="step-list">
  <li><code>{child-theme}/ambikly/{template}</code></li>
  <li><code>{parent-theme}/ambikly/{template}</code></li>
  <li>The plugin's own copy</li>
</ol>

The first file that exists wins. The resolved path then passes through the `ambikly_locate_template` filter, so a plugin can supply its own. Before a template runs, its variables pass through `ambikly_template_args`, and `ambikly_before_template_part` and `ambikly_after_template_part` fire around it.

For emails, the same lookup is available as `ambikly_locate_template()` and `ambikly_get_template()`. Both are declared inside `if (!function_exists())` guards, so a theme can replace either one by declaring it first.

## The templates you can override

| Template | Plugin file | Your copy |
|---|---|---|
| Product card | `templates/shop/product-card.php` | `yourtheme/ambikly/shop/product-card.php` |
| Email header | `templates/emails/header.php` | `yourtheme/ambikly/emails/header.php` |
| Email footer | `templates/emails/footer.php` | `yourtheme/ambikly/emails/footer.php` |
| Order email body | `templates/emails/order/notification.php` | `yourtheme/ambikly/emails/order/notification.php` |
| Add-on email body (affiliate, vendor, abandoned cart and other add-on emails) | `templates/emails/store/notification.php` | `yourtheme/ambikly/emails/store/notification.php` |
| Invoice | `src/Templates/invoice.php` | `yourtheme/ambikly/documents/invoice.php` |
| Packing slip | `src/Templates/packing-slip.php` | `yourtheme/ambikly/documents/packing-slip.php` |

To override one, copy the file from the plugin into your child theme at the path in the last column and edit your copy. Keep the folder structure: `ambikly/shop/product-card.php`, not `ambikly/product-card.php`.

Each template's comment block lists the variables it receives. In the product card, keep the class names and the `data-ambikly-*` attributes: the add-to-cart button, Quick View, Compare and Wishlist find the card by them.

### Outdated copies are flagged

Every template carries an `@version` line saying when its markup last changed (all are `1.2.0` in this release). When the plugin's version of a template is newer than your copy's, or your copy has no `@version` line, the copy is listed as outdated:

- in a notice on the **Plugins**, **Themes** and **Dashboard** screens and on Ambikly's own screens: "Your theme overrides Ambikly templates that have changed.", with each file and both versions;
- in the store checks on the Tools screen;
- through `GET /ambikly/v1/system/template-overrides`.

Compare your copy with the plugin's file of the same name and bring it up to date, or delete your copy to use Ambikly's own. After you update the copy, raise its `@version` line to match. A file under `yourtheme/ambikly/` that is not one of these templates (a typo, or a template that was removed) is listed too.

<div class="ui-tip"><strong>Tip:</strong> Override the email header and footer to wrap every transactional email in your own branding once, rather than editing message bodies individually. Message text itself is editable without any code. See <a href="/emails">Emails</a>.</div>

## Customizing the storefront

Beyond the product card, storefront customization comes down to three things: CSS, settings, and filters.

### 1. CSS

All storefront markup carries stable, prefixed class names. The stylesheet is registered as `ambikly-storefront` and enqueued by every shortcode and block, so you can enqueue your own stylesheet after it and override freely.

The classes you will use most:

| Class | Element |
|---|---|
| `.ambikly-shop` | Shop wrapper. Carries `data-columns`. |
| `.ambikly-shop__grid` | The product grid. Column count is the `--cols` CSS variable. |
| `.ambikly-product-card` | One product card. Carries `data-ambikly-product-id`. |
| `.ambikly-product-card--out-of-stock` | Added to cards for products that are not in stock. |
| `.ambikly-product-card__badges` / `__badge` | Badge container and individual badges. |
| `.ambikly-product-detail` | Single product page wrapper. |
| `.ambikly-product-gallery` | Product gallery, main image and thumbnails. |
| `.ambikly-cart` / `#ambikly-cart-app` | Cart mount node. |
| `.ambikly-checkout` / `#ambikly-checkout-app` | Checkout mount node. |
| `.ambikly-account` | Account wrapper. `.ambikly-account--guest` for the sign-in card. |
| `.ambikly-thankyou` | Order confirmation wrapper. |
| `.ambikly-btn`, `.ambikly-btn--primary`, `.ambikly-btn--outline`, `.ambikly-btn--block` | Buttons. |
| `.ambikly-pagination` / `.ambikly-page` | Pagination nav and links. |
| `.ambikly-reviews__list` / `.ambikly-review` | Reviews list and one review. |

Put your rules in your theme's stylesheet or a child theme. The plugin has no "Custom CSS" field. The accent color and button corners are set under <span class="screen-path">Settings → Storefront appearance</span>.

### 2. Block, widget and shortcode settings

Columns, products per page, whether the filters, sort and search controls appear, cart layout, media position, button labels: a lot of what looks like it needs a template change is a setting. Check [Blocks & store pages](/blocks), [Page builders](/page-builders) and [Shortcodes](/shortcodes) before writing any PHP.

### 3. Filters and actions

These are the storefront extension points in the free core. Register them with plain `add_action()` and `add_filter()` in your theme's `functions.php` or a small site plugin.

| Hook | Type | Fires | Arguments |
|---|---|---|---|
| `ambikly_product_card_badges` | filter | On every product card, before rendering badges | `array $badges`, `Product $product` |
| `ambikly_product_card_actions` | filter | On every product card, after the View and add-to-cart buttons | `array $actions`, `int $product_id`, `Product $product` |
| `ambikly_product_detail_body` | action | Inside the product detail info column, after the short description | `Product $product` |
| `ambikly_product_detail_actions` | filter | Inside the add-to-cart form on the product detail page | `array $extras`, `int $product_id`, `Product $product` |
| `ambikly_product_permalink` | filter | Whenever a product URL is built | `string $url`, `Product $product` |
| `ambikly_account_tabs` | filter | When the account page builds its sidebar | `array $tabs` (key => label) |
| `ambikly_account_tab_{tab}` | action | After the account page renders the selected tab | `array $customer` |
| `ambikly_account_order_extras` | filter | Per order row in the account Orders table | `string $html`, `Order $order` |
| `ambikly_login_form_after` | filter | Directly after the sign-in form on a logged-out account page | `string $html` |
| `ambikly_locate_template` | filter | Every template lookup | `string $template`, `string $name`, `string $theme_path`, `string $default_path` |
| `ambikly_before_template_part` | action | Before a template file is included | `string $name`, `string $located`, `array $args` |
| `ambikly_after_template_part` | action | After a template file is included | `string $name`, `string $located`, `array $args` |

Note what each is for:

- **`ambikly_product_card_badges`** is the only supported way to add a ribbon to a product card. Each badge is an array with a `key` (used in the CSS class) and a `label`.
- **`ambikly_product_card_actions`** and **`ambikly_product_detail_actions`** both take an array of ready-made HTML strings and join them with a space. Escape your own output — the plugin does not.
- **`ambikly_product_detail_body`** is an action, not a filter: echo your markup directly.
- **`ambikly_product_permalink`** is where you would add pretty permalinks. Ambikly's own URLs are `{shop page}?ambikly_product={slug}` and there is no rewrite in the free core.
- **`ambikly_account_tabs`** plus **`ambikly_account_tab_{tab}`** are a pair: add the tab to the array with the first, render its body with the second.
- **`ambikly_login_form_after`** takes and returns a string of HTML appended below the login form.

### A real example

Add a "Free shipping" badge to every product over $50, and a small "Ships in 24h" note under the add-to-cart button on product pages.

```php
<?php
// In your child theme's functions.php, or a small site plugin.

add_filter('ambikly_product_card_badges', function (array $badges, $product) {
    $price = (float) ($product->sale_price ?: $product->price);
    if ($price >= 50.0) {
        $badges[] = [
            'key'   => 'free-shipping',
            'label' => __('Free shipping', 'my-theme'),
        ];
    }
    return $badges;
}, 10, 2);

add_filter('ambikly_product_detail_actions', function (array $extras, $product_id, $product) {
    if ($product->type !== 'digital') {
        $extras[] = '<p class="my-ships-fast">'
            . esc_html__('Ships in 24 hours', 'my-theme')
            . '</p>';
    }
    return $extras;
}, 10, 3);
```

Then style the new badge with the class the plugin generates for it:

```css
.ambikly-product-card__badge--free-shipping {
  background: #0f766e;
  color: #fff;
}
```

<div class="ui-warn"><strong>Careful:</strong> Do not use the helper class <code>Ambikly\Support\Hooks</code> to register these. It exists in the source but has no call sites. Use plain <code>add_action()</code> and <code>add_filter()</code>.</div>

## Using Ambikly in a block theme

Block themes work with the blocks directly. Every Ambikly block is in the inserter under **Ambikly**, with its settings in the sidebar and a live preview.

<ol class="step-list">
  <li>Leave the five store pages as the activation seeder created them, or rebuild them from the matching blocks (Shop with filters, Cart, Checkout, Customer Account, Order received). See <a href="/blocks#which-block-belongs-on-which-store-page">which block belongs on which page</a>.</li>
  <li>Make sure your theme's <strong>Page</strong> template gives the content enough width for a product grid and a two-column cart.</li>
  <li>For a cart icon in the site header, add the <strong>Mini Cart</strong> block (and the <strong>Account button</strong> block, if you want one) to your <strong>Header</strong> template part. Without a mini cart, the storefront shows a <a href="/store-pages#floating-cart-button">floating cart button</a> instead.</li>
  <li>For a product page of your own design, build a page from <strong>Product part</strong> blocks and turn on <strong>Use as the product page</strong>. See <a href="/blocks#build-the-product-page-from-blocks">Build the product page from blocks</a>.</li>
</ol>

<div class="ui-warn"><strong>Careful:</strong> Do not build a site-editor template for "single product". There is no product post type and no product template in the hierarchy. A product page is either the Shop page drawing the product (from <code>?ambikly_product=</code>) or your product page layout, which is an ordinary page.</div>

## Overriding an email template

Here is what you get inside the email templates.

The order email body is rendered with the order in scope and its content passed through the smart-tag parser. Smart tags are `{{double_brace_tokens}}` replaced at send time. These are the core order tags; each email has more of its own (refund, status change, stock and digest tags), listed on [Emails](/emails):

| Smart tag | Value |
|---|---|
| `{{order_number}}` | The order number, falling back to the order ID |
| `{{order_total}}` | The order total, formatted in the order's currency |
| `{{order_status}}` | The order's current status |
| `{{payment_method}}` | The customer-facing payment method title |
| `{{customer_email}}` | The order's email address |
| `{{customer_first_name}}` | Billing first name, falling back to "there" |
| `{{customer_name}}` | Billing full name, falling back to the email address |
| `{{invoice_url}}` | Link to the order's invoice |
| `{{order_admin_url}}` | Link to the order in wp-admin |
| `{{home_url}}` | The site home URL |
| `{{blog_info}}` | The site name |

Add your own with the `ambikly_all_smart_tags` filter — it receives the tag map, the order, and any extra tags the caller supplied, and whatever you return is what gets substituted.

<ol class="step-list">
  <li>Copy <code>templates/emails/header.php</code> and <code>templates/emails/footer.php</code> from the plugin into <code>your-child-theme/ambikly/emails/</code>.</li>
  <li>Edit your copies to wrap every email in your own table-based layout, logo and footer text.</li>
  <li>Send a test order to yourself and check the result in a real email client, not just a browser.</li>
</ol>

<div class="ui-tip"><strong>Tip:</strong> Override the header and footer, not the notification body. Message text is editable under <span class="screen-path">Settings → Emails &amp; notifications</span> without any code, and a merchant editing copy there should not have to touch a PHP file you own.</div>

## Practical advice for theme authors

- **Give the shortcodes room.** The shop grid, cart and checkout expect a reasonably wide content column. A narrow blog-post container will squeeze the two-column cart layout.
- **Do not fight the column variable.** The grid sets `--cols` inline from the `columns` attribute. Read it in your own CSS rather than hard-coding a column count.
- **Style the disabled state.** Out-of-stock cards get `.ambikly-product-card--out-of-stock` and a disabled button. If your theme's button styles ignore `[disabled]`, an unbuyable product will look buyable.
- **Check the guest account page.** The logged-out account page uses `.ambikly-account--guest` and renders WordPress's own `wp_login_form()` markup. That form inherits core styles, not yours, unless you style it.
- **Test the 404.** A missing or unpublished product sends a real 404 header from inside the Shop page. Make sure your theme does not swallow that.

## Where to go next

- [Hooks & filters](/developers/hooks) — the complete hook reference, including the order, cart, checkout and email hooks not listed here.
- [Template overrides](/developers/templates) — the loader in more detail.
- [Emails](/emails) — editing email content without touching a template file.
