---
title: Demo store
description: Import a complete sample shop in one click (products with photos, categories, variations, a digital download, reviews, coupons and pages) and remove exactly what it made.
prev:
  text: Setup wizard
  link: /setup-wizard
next:
  text: Store pages
  link: /store-pages
---

# Demo store

Since Ambikly 1.2.1, one click makes a complete-looking home-and-lifestyle shop, so you can see the storefront, checkout and admin with real-looking data before you add your own. **Remove demo content** takes away only what the import made.

## What an import makes

| Kind | What you get |
|---|---|
| **Products** | 16 products with photos, in four categories (Ceramics, Candles, Linen & textiles, Home & living): simple products, variable products with real options and one variant sold out, a digital download, items on sale, one out of stock and a few featured |
| **Photos** | Imported into the Media Library. They are CC0 and credited in the plugin's readme |
| **Reviews** | Approved reviews in a mix of ratings |
| **Coupons** | `WELCOMEHOME` (15% off orders of $50 or more) and `FREESHIP` (free shipping on any order), in your store currency |
| **Menu** | A header menu of the shop, its categories and the demo pages, made only when the site has no menu of its own |
| **Pages** | With the [Ambikly Shop theme](/themes) active: a store **Home** page and **About**, **Contact** and **FAQ** pages, made from the theme's patterns as real blocks you can edit |

With another theme active, only the products, reviews and coupons are added; the screen says so.

Making the demo Home page your front page is opt-in. Removing the demo puts your front page back.

## Import it

Three ways, each doing the same thing:

- **Ambikly → Tools → Demo store**: click **Import demo store**. Tick **Make the demo Home page my front page** first if you want it.
- **The setup wizard's last step**: under "Or see a complete demo store", with **Use the demo home page as my front page**. See [Setup wizard](/setup-wizard).
- **WP-CLI**: `wp ambikly demo import`, or `wp ambikly demo import --home` for the front page. See [WP-CLI](/developers/wp-cli).

Importing is safe to run again. A second import adds only what is missing (a demo product you deleted comes back) and never a duplicate. A category or coupon code that already existed is reused or left alone. When nothing is missing, the screen says "The demo store is already complete. Nothing new to add."

## Remove it

On <span class="screen-path">Ambikly → Tools → Demo store</span>, click **Remove demo content**, or run `wp ambikly demo remove`. "This deletes the demo products with their photos and reviews, the demo categories and coupons, and moves the demo pages to the Trash. Products, pages and coupons you added yourself are not touched."

- Every record the import made is remembered by id and marked as demo content, and is removed only while it is still the thing the import made.
- A demo category that now holds products of your own is kept, and the screen names it.
- If the import made the demo Home page your front page, the front page goes back to what it was.

<div class="ui-tip"><strong>Tip:</strong> Import the demo on a staging copy or a fresh site, look around, then remove it before you add your own catalog. Orders you place while trying it out are real orders; use <a href="/test-mode">store test mode</a> for test payments.</div>

## Live preview on WordPress.org

The **Live Preview** button on the plugin's WordPress.org page opens a demo store in WordPress Playground, with nothing to install. It is built with the same import.

## Next

- [Store pages](/store-pages)
- [Your first product](/first-product)
