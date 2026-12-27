---
title: "Advanced Variations"
description: "Turns product variation options into color chips, image thumbnails or your own text, on product pages and shop cards. Stores one swatch per attribute term in its own…"
prev:
  text: "Advanced Shipping"
  link: /addons/advanced-shipping
next:
  text: "Affiliate System"
  link: /addons/affiliate
---

# Advanced Variations <span class="pro-pill">PRO</span>

> Turns product variation options into color chips, image thumbnails or your own text, on product pages and shop cards.

<p><strong>Category:</strong> Store · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Advanced Variations</span></p>

## What it does

Stores one swatch per attribute term in its own ambikly_attribute_swatches table, keyed on attribute slug and term slug, with a type of color, image or text and a value, shared by every product that uses that attribute. GET /ambikly-pro/v1/variation-swatches returns the whole map publicly; POST upserts a row atomically and is limited to the manage-store capability. On product pages the script fetches the map once and decorates the option buttons the core already draws: each one keeps its real radio input, so choosing, arrow keys, the unavailable state and the form value all stay with the core, and only the face changes to a color, an image or your own wording. Attributes shown as a dropdown get a row of swatch buttons that drive the hidden select. On shop pages the product cards ask the add-on, in PHP, for each option's face, so a card arrives already showing its color dots. Choosing an option can also switch the main product image to that variation's picture.

## Capabilities

- Three swatch types: color, image and text
- One swatch per attribute term in a dedicated table, shared across the catalog
- Atomic upsert so concurrent saves are never lost
- Swatch type validated; image values URL-sanitized
- Decorates the core's own option buttons — the real radio inputs stay, for keyboard and screen readers
- Color dots and image faces on shop-grid product cards, rendered server-side so nothing shifts on load
- Optional option names under color and image swatches
- Optional switch of the main product image to the chosen variation's picture
- Swatch size on product pages exposed as a CSS variable
- Attributes with no swatch configured keep exactly the core's control

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Advanced Variations</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: swatches on variable product pages, with selected and unavailable states.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Advanced Variations</span>.

| Setting | What it controls |
| --- | --- |
| **Swatch size** | Width and height of each swatch on product pages. Default 32 px. |
| **Show the option name under each swatch** | Prints the option's name, such as Navy, under color and image swatches. On by default. |
| **Change the product image when a swatch is chosen** | Uses the picture you set for that swatch. On by default. |

## Where it appears

**On the storefront**

- Swatches on variable product pages, with selected and unavailable states
- Color dots and image faces on product cards in the shop grid
- Main product image follows the chosen option when the variation has an image

**In the admin**

- Swatch mapping saved per attribute term over the POST route, from a list of every attribute term in the catalog

## When to use it

### Apparel with color options

A T-shirt store maps each color term to a hex value once. Every variable product with a Color attribute then shows chips instead of plain buttons, the shop grid shows the same color dots on each card, and shoppers see the whole palette at a glance before choosing a size.

### Materials shown as photographs

A furniture store sells sofas in fabrics that a name cannot convey. Image swatches show a photo of each fabric as a tile under the product, so the shopper picks by look rather than by reading 'Oatmeal Boucle' in a list of options.

### Mixed attributes on one product

A store's product has Color and Size attributes. Color terms carry swatches and become chips; Size has none configured and keeps the core's ordinary buttons, so the page mixes both controls sensibly without any extra configuration per product.

## For developers

**REST routes**

- `GET /ambikly-pro/v1/variation-swatches`
- `POST /ambikly-pro/v1/variation-swatches`
- `GET /ambikly-pro/v1/variation-swatches/terms`

Every route enforces the same capability checks as the rest of the API — see the [REST API guide](/developers/rest-api).

**Core hooks it listens to**

- `ambikly_product_card_options`
- `wp_enqueue_scripts`
- `rest_api_init`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What if I haven't configured a swatch for a term?

If no term of an attribute has a swatch, that attribute is left exactly as the core draws it. If some terms have swatches and others do not, the unconfigured terms keep their plain text button beside the color or image swatches, so nothing is missing from the picker.

### Can two admins save the same swatch at once?

Yes. Saves run as a single INSERT ... ON DUPLICATE KEY UPDATE against the unique attribute-plus-term key, so simultaneous writes from two tabs or an import script cannot race; the last write wins and the response reports a failure if the database rejects it.

### Do swatches break variation selection or screen readers?

No. Each swatch is the core's own option button with its real radio input, so choosing, the arrow keys and the unavailable state keep working, and the option's name stays in the button for screen readers. For an attribute shown as a dropdown, the select stays in the page and receives the value and a change event.

### Does choosing a swatch change the product image?

Yes, with the image setting on: when the variation an option belongs to has its own image, choosing the option shows that image as the main product picture.

## Works well with

[Size Chart](/addons/size-chart) · [Quick View](/addons/quick-view) · [Product Badges](/addons/product-badges)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Advanced Variations is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
