---
title: Page builders
description: Ambikly's native widgets for Elementor, Bricks, Divi 4 and 5 and Beaver Builder. 36 in the free plugin, 47 with Pro add-ons on. The Bricks query loop and dynamic tags, and how to design one page as the product page.
prev:
  text: Blocks & store pages
  link: /blocks
next:
  text: Shortcodes
  link: /shortcodes
---

# Page builders

Since 1.2.0, Ambikly has native store widgets for four page builders: **Elementor**, **Bricks**, **Divi** (Divi 4 and Divi 5) and **Beaver Builder** (Lite or paid). They come with the free plugin, and you don't install anything extra. Each builder's support loads only when that builder is active.

| | Free plugin | With Ambikly Pro |
|---|---|---|
| Store widgets in every builder | **36** | **47**. The 11 extra widgets appear while their add-on is on |
| Blocks in the block editor | 65 | 77 |

Every builder gets the same widget list, with the same settings and defaults. Every widget draws its output with the same code the storefront uses for the shop, the product page, the cart and the rest. A page looks the same whichever builder you made it in, and a storefront fix reaches every builder at once. The same list also feeds the block editor's blocks (see [Blocks & store pages](/blocks)).

## Where to find them

| Builder | Where the widgets are |
|---|---|
| Elementor | Two panel groups, **Ambikly Store** and **Ambikly Product**. Works with free Elementor; Elementor Pro is not needed. |
| Bricks | Elements in the **Ambikly Store** and **Ambikly Product** groups, plus an **Ambikly products** query type and **Ambikly** dynamic tags (below). |
| Divi 4 and Divi 5 | Modules named after each widget (for example "Shop with filters"). Divi 5 runs them through its Divi 4 module support. The Visual Builder preview shows the real store markup. |
| Beaver Builder | Modules in the **Ambikly Store** and **Ambikly Product** categories, under the **Ambikly** group. |

Every widget has its **Settings** (the fields listed below) and a style section. All four builders get **Store colors** (Accent (buttons, links), Text on buttons, Headings, Text, Card background, Borders) and **Button corners**. Elementor and Bricks add Secondary text, **Card corners** (Elementor), typography for the widget's main text and its buttons, and **Space between items** on grids. Divi adds the typography controls too. Colors you set on one widget apply to that widget only; the store-wide defaults are under <span class="screen-path">Ambikly → Settings → Storefront appearance</span>.

## The 36 free widgets

### Ambikly Store: 18 widgets

| Widget | What it shows | Its settings |
|---|---|---|
| Products | A grid or carousel of products | Show (All products, Featured products, Products on sale, Products in a category, Products with a tag, Hand-picked products), Products to show, Columns, Sort by, Direction, Layout (Grid or Carousel (swipe)) |
| Shop with filters | The full catalog with search, sorting, filters and pages. Opens a product in place when one is chosen | Products per page, Columns (0 fits as many as the screen allows), Only this category, Show filters, Show sorting, Show search, View (Grid or List) |
| Product categories | Categories as picture tiles that open the shop filtered to each one | Subcategories of, Categories to show, Columns, Sort by (Your order, Name, Most products), Show product count, Show image, Hide empty categories |
| Add to cart | A buy button for one product | Product (empty means the product the page shows), Show options, quantity and stock, Button label |
| Mini cart | A cart icon with its count that opens the cart drawer, for a header | Show subtotal |
| Cart | The cart page: items, quantities, coupons, shipping and totals | Layout (Two columns or Stacked), Show coupon field, Show shipping, Checkout button label |
| Checkout | The checkout form, order summary and payment methods | None |
| My account | The customer area, or a sign-in form | None |
| Order received | The thank-you page after paying | None |
| Product search | A search box that opens the shop with matching products | Placeholder, Button label |
| Featured product | One product in the spotlight: large picture, price and buy button | Product, Picture (Left, Right, Top), Show description, Show price, Show buy button, Button label |
| Reviews | Recent approved reviews, store-wide or for one product, with the rating summary | Product, Reviews to show, Lowest rating shown, Show rating summary |
| Product page | A whole product page: gallery, options, add to cart, description, reviews and related products | Product |
| Product carousel | A row of product cards that swipes | The Products settings, with Cards in view instead of Columns and Layout |
| Product card | One product as its shop card | Product |
| Category list | Categories as a list of links with product counts, for a sidebar or menu | Subcategories of, Categories to show, Sort by, Show product count, Hide empty categories |
| Account button | A link to the customer area, for a header | Label (empty says "My account"), Show icon, Look (Link or Button) |
| Order tracking | A shopper finds an order by its number and email without signing in, and gets a secure link by email | None |

The **Product page** widget sits in the Ambikly Product group in the builders, with the parts below.

### Ambikly Product: 18 product parts

Each part draws one piece of the product page, on its own. Each has one setting, **Product**. Leave it empty and the part shows the product the page is open on, which is what a product page layout needs (see below).

| Widget | Shows |
|---|---|
| Product breadcrumb | The breadcrumb trail |
| Product badges | Sale and other badges |
| Product gallery | The images, with the full-screen viewer |
| Product title | The product name |
| Product rating | The star rating |
| Product price | The price, or the price range for a product with options |
| Product short description | The short description |
| Product stock | The stock line |
| Product add to cart with options | Options, quantity and the buy buttons |
| Product SKU and tags | The SKU and tags line |
| Product SKU | The SKU on its own |
| Product tags | The tags on their own |
| Product description | The full description |
| Product reviews | The whole reviews section |
| Product rating summary | The rating summary, with a count for each star rating |
| Product review list | The reviews |
| Product review form | The form to write a review |
| Product related products | The related products row |

## The 11 Pro widgets

These are added to every builder, and as blocks, while their [Pro add-on](/addons/) is on. Turn an add-on off and its widget leaves the list. A page that still holds that widget shows nothing in its place.

| Widget | Add-on | Its settings |
|---|---|---|
| Wishlist | Wishlist | None |
| Wishlist button | Wishlist | Label (empty says "Wishlist"). A heart with the number of saved items that opens the wishlist, made for a header |
| Product comparison | Product Compare | None |
| Recently viewed | Recently Viewed | Products to show, Heading |
| Recommended products | Frequently Bought Together | Product, Products to show, Heading |
| Sale countdown | Flash Sales | Text before the time |
| Loyalty points balance | Loyalty Points | None |
| Store credit balance | Store Credit Wallet | None |
| Size chart | Size Chart | Product |
| Instant search | Smart Search | Placeholder |
| Shop filters | AJAX Filters | None. Put it beside a Shop with filters widget |

In the builder's editor, an add-on widget that has nothing to show yet (an empty wishlist, no running sale) says what it will show instead of being an invisible box.

## Bricks: query loop and dynamic tags

Bricks gets two extras on top of the elements.

**The Ambikly products query.** Turn on **Use query loop** on any Bricks container, block or div and pick **Ambikly products** as the query type. The loop's own settings appear right under the query control: Show (all, featured, on sale, a category, a tag or hand-picked), Products to show, Sort by and Direction. Lay each product out with Bricks' own elements.

**Dynamic tags.** Under the **Ambikly** group in the dynamic data list there are 14 tags. Inside an Ambikly products loop they read the loop's product; anywhere else, they read the product the page is open on.

| Tag | Value |
|---|---|
| `{ambikly_product_title}` | Product name |
| `{ambikly_product_price}` | Product price |
| `{ambikly_product_regular_price}` | Product regular price |
| `{ambikly_product_sale_price}` | Product sale price |
| `{ambikly_product_url}` | Product link |
| `{ambikly_product_image}` | Product image |
| `{ambikly_product_excerpt}` | Product short description |
| `{ambikly_product_sku}` | Product SKU |
| `{ambikly_product_stock}` | Product stock status |
| `{ambikly_product_rating}` | Product average rating |
| `{ambikly_product_review_count}` | Product review count |
| `{ambikly_product_category}` | Product category |
| `{ambikly_product_add_to_cart}` | Add to cart button |
| `{ambikly_product_id}` | Product ID |

## Design one page as the product page

By default a product opens inside the Shop page (`/shop/?ambikly_product=blue-mug`) and the store draws it. To draw it yourself, build one ordinary WordPress page from the product parts and tell Ambikly to use it for every product.

<ol class="step-list">
  <li>Create a page, for example "Product", and open it in your builder.</li>
  <li>Lay it out with the <strong>Ambikly Product</strong> widgets: gallery, title, price, add to cart with options, description, reviews, related products. Mix in your own sections, headings and images. Leave each widget's Product setting empty so it shows the product being viewed. In the builder's editor, the parts show your newest featured product (or, without one, your newest product) so you can see the design.</li>
  <li>Publish the page.</li>
  <li>Make it the product page, by either route:
    <ul>
      <li><strong>Elementor</strong>: open the page settings (the gear), section <strong>Ambikly</strong>, and turn on <strong>Use as the product page</strong>.</li>
      <li><strong>Block editor</strong>: in the page sidebar, panel <strong>Ambikly</strong>, turn on <strong>Use as the product page</strong>.</li>
      <li><strong>Any builder</strong> (Bricks, Divi, Beaver Builder): go to <span class="screen-path">Ambikly → Settings → Products &amp; inventory</span>, section <strong>Product page</strong>, and choose the page under <strong>Product page layout</strong>. The same field has <strong>Edit this layout page</strong> and <strong>Create a layout page</strong> links.</li>
    </ul>
  </li>
  <li>Open any product on the storefront. It now opens in your page.</li>
</ol>

What happens from then on:

- Only one page can be the product page. Turning it on for another page moves it there. Choosing **The store's own product page** in the setting turns the layout off.
- Every product link points at your page with `?ambikly_product=<slug>`. An old Shop page link to a product redirects (301) to the same product on your page, so bookmarks and search results keep working.
- Opening the layout page with no product sends visitors to the Shop. You still see the page itself while you are signed in and can edit it.
- A product that does not exist, or is a draft, gets a real 404 from the layout page, as it does on the store's own product page.
- Only staff who can manage the store can change which page is the product page. Editing the page itself needs only the usual page permission.
- In code, the `ambikly_product_layout_page` filter returns the page ID (0 for the store's own product page).

<div class="ui-tip"><strong>Tip:</strong> The page must be a published WordPress <em>page</em>. A draft, a post or a builder template does not count, and the store quietly goes back to its own product page until the page is published.</div>

## Styles and speed

A builder keeps its layout outside the page content, so Ambikly reads each builder's own storage: Elementor's and Beaver Builder's data, Bricks' content, header and footer, and Divi's shortcodes. A page with any Ambikly widget gets the storefront stylesheet in the page head, so nothing flashes unstyled. Inside a builder's editor, the whole store stylesheet loads, so every widget previews correctly.

Inside a builder, store pages stay in the builder's column width rather than breaking out to the store's own width.

## For developers

The widget list is one filter, `ambikly_builder_widgets`. An add-on can add a widget with a title, description, fields and a `render` callable taking the settings array, and it then appears in all four builders and as a block. See [Hooks & filters](/developers/hooks).

## Where to go next

- [Blocks & store pages](/blocks): the same widgets as blocks in the block editor.
- [Shortcodes](/shortcodes): the store pages as shortcodes, for any editor.
- [Themes & template overrides](/themes): CSS, template copies and filters.
