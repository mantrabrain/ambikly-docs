---
title: A tour of the admin
description: A map of the Ambikly admin — the sidebar and its groups, the header, the Dashboard with its Recent activity card and setup checklist, Settings in four groups, filters and saved views on lists, and the Tools screen.
prev:
  text: Go-live checklist
  link: /go-live
next:
  text: Products
  link: /products
---

# A tour of the admin

Ambikly adds one item to the WordPress admin menu, marked with the Ambikly brand tile drawn in the menu's own text color. Click it and the plugin takes over the screen: an app with its own light sidebar, its own header and its own navigation. The WordPress admin bar, sidebar menu and footer are hidden while you are inside it.

This page maps every screen, where it lives and what it is for.

## Getting in and out

| Action | How |
|---|---|
| Open Ambikly | Click **Ambikly** in the WordPress admin sidebar |
| Move between screens | Use Ambikly's own sidebar on the left. There are no WordPress submenus |
| Leave | Click **WordPress** at the top right (Return to WordPress admin) |
| Collapse the sidebar | Click the arrow next to the logo. It shrinks to an icon-only rail and remembers your choice |
| On a phone | Tap **Open menu** at the top left to open the sidebar as a drawer |

The direct URL is `wp-admin/admin.php?page=ambikly`. Each screen adds a `sub` parameter, such as `?page=ambikly&sub=orders`. Old-style links like `?page=ambikly-orders` still work; they are redirected to the new form with any extra query arguments, so bookmarks survive.

You need the `ambikly_view_store` capability to see the menu item at all. Administrators, Store Managers, Support Agents and anyone given a custom role have it. See [Roles & permissions](/roles).

## The header

The bar across the top shows the current screen's title on the left, with a breadcrumb back to the list when you are editing something. On the right:

| Control | What it does |
|---|---|
| **Search** (⌘K or Ctrl+K) | Searches products, orders, customers, coupons and more |
| **Help** | Opens these docs |
| Sun / moon icon | Switches between light and dark mode. The admin is light by default and does not follow your system's dark mode; your choice is kept per browser |
| Wrench icon | Opens **Tools**. See [Tools](#tools) |
| **WordPress** | Returns to the WordPress dashboard |

## The sidebar

The sidebar is light, with an icon for every screen. A screen that has others under it is a group: click its name to open the screen, or its chevron to show the screens under it without leaving the page. The group you are in stays open, and the groups you opened are remembered. With the sidebar collapsed to a rail, hovering or focusing a group's icon shows its screens in a flyout. The arrow keys move through the list; Right opens a group and Left closes it.

| Item | Screens under it |
|---|---|
| **Dashboard** | |
| **Orders** | Abandoned carts <span class="pro-pill">PRO</span>, Subscriptions <span class="pro-pill">PRO</span> |
| **Products** | Categories, Attributes, Stock & prices, Reviews, Bundles <span class="pro-pill">PRO</span>, Licenses <span class="pro-pill">PRO</span> |
| **Customers** | Companies, Vendors <span class="pro-pill">PRO</span> |
| **Marketing** | Coupons, Gift cards <span class="pro-pill">PRO</span>, Pricing rules <span class="pro-pill">PRO</span>, Order bumps <span class="pro-pill">PRO</span>, Upsells <span class="pro-pill">PRO</span>, Affiliates <span class="pro-pill">PRO</span>, Popup leads <span class="pro-pill">PRO</span> |
| **Reports** | Download analytics <span class="pro-pill">PRO</span> |
| **Add-ons** | |
| **Settings** | Every settings screen, listed inside Settings itself. See [Settings](#settings) |

A Pro screen is listed only while its add-on is switched on. A screen the person's role cannot open is not listed either: Settings for a Store Manager, Add-ons and Emails for anyone but an administrator, an area a custom role does not reach. Its address still explains why.

| Screen | What it is for |
|---|---|
| Orders | Every purchase. Open one to see its lines, change status, refund, add notes, edit an unpaid order or print the invoice. See [Orders](/orders) |
| Products | The product list with search, filters, bulk edit and the Trash. See [Products](/products) |
| Categories, Attributes | The category tree and the store's attribute library. See [Categories, tags & brands](/categories) and [Variations](/variations) |
| Stock & prices | Every product and variant in one grid, with its stock history. See [Inventory & stock](/inventory#stock-prices) |
| Reviews | Moderate and reply to reviews. See [Reviews](/reviews) |
| Customers, Companies | Buyers and B2B accounts. See [Customers](/customers) and [B2B companies & Net Terms](/b2b-companies) |
| Coupons | Discount codes. See [Coupons](/coupons) |
| Reports | Twelve built-in reports. See [Reports](/reports) |
| Add-ons | Switch Pro add-ons on and off. See [Managing add-ons](/addons-manage) |

<div class="ui-warn"><strong>Careful:</strong> do not confuse <strong>Licenses</strong> with <strong>License</strong>. Licenses (under Products) manages keys you sell to your customers. License (in Settings) is where you activate your own Ambikly Pro purchase.</div>

## Dashboard

The landing screen. The **Date range** control at the top switches between Last 7 days, Last 30 days, Last 90 days and This year, each compared with the period before it (the same days last year for This year).

| Card | What it shows |
|---|---|
| Figures | **Gross sales** (with the amount after refunds), **Orders** (with the average order), **Awaiting payment** and **New customers**, each with its change against the earlier period |
| **Sales over time** | Money received every day of the period, with the earlier period as a dotted line. Refunds are their own red columns, on the day they were paid back. **Open reports** goes to Reports with the same range |
| **Best-selling products** | By revenue in this period |
| **Recent orders** | The five latest orders. **View all orders** opens the list |
| **Recent activity** | New orders, refunds, new customers, reviews and low stock, newest first. See below |

### Recent activity

One list of what happened in the store, each entry opening its record:

| Entry | Reads like |
|---|---|
| New order | "Order #1042 from Jane Doe", with the amount and status |
| Refund | "Refunded $20.00 on order #1038" |
| New customer | "New customer: Jane Doe" |
| Review | "4-star review of Blue Hoodie", with "Waiting for your approval" while it is pending |
| Stock | "Low stock: Blue Hoodie" or "Out of stock: Blue Hoodie" |

With nothing yet, the card says that orders, refunds, new customers, reviews and low stock will show up there as they happen.

### The setup checklist

A new store opens on a welcome screen with **Set up your store (5 quick steps)**. Once the store has activity, the Dashboard shows the same steps as **Finish setting up your store** until they are done:

<ol class="step-list">
  <li><strong>Add your store details</strong>: your address, currency and email, so orders, invoices and emails look right.</li>
  <li><strong>Add your first product</strong>.</li>
  <li><strong>Turn on a way to get paid</strong>: cash on delivery, bank transfer, Stripe, PayPal and more.</li>
  <li><strong>Set up shipping</strong>: where you deliver and what it costs. A store of downloads only can skip this.</li>
  <li><strong>Place a test order</strong>: buy something from your own shop, as a customer would, to see the checkout and the emails.</li>
</ol>

Each step has a button that takes you to the right screen, and is ticked when it is done. The checklist shows only to someone who can set the store up. The **Finish setting up your store** card can be closed with the × in its header, and it then stays closed for the whole store.

### Notices on the Dashboard

The Dashboard (and the WordPress Plugins screen) also warns when something needs fixing: another plugin answering at the address of an Ambikly store page (WooCommerce does at `/shop/`), and theme template copies made for an older version of Ambikly. See [Themes & template overrides](/themes). A store without Pro sees one closable card about Pro below its figures.

## Lists: filters, views and pages

The list screens share the same controls:

- **Filters.** One **Filters** button holds a screen's quick filters. On **Orders** and **Customers** it also holds **Add condition**, an AND/OR filter: conditions in groups, each group matching all or any of its conditions, and the groups matched all or any. See [Orders](/orders) and [Customers](/customers#search-and-filters).
- **Shareable links.** A filtered list's address holds the filter, so it can be bookmarked or sent to a teammate.
- **Saved views.** On Orders and Customers, **+ Save view** keeps the current filter as a named button above the list, per person, up to 20.
- **Rows per page.** Under each list, **Per page** chooses 25, 50 or 100 rows, and **Page** jumps straight to a page number.
- **Dates.** One date picker is used across the admin, showing dates the way the lists write them. You can also type a date.

## Settings

<span class="screen-path">Ambikly → Settings</span> is one list of screens in four groups (a menu on phones):

| Group | Screens |
|---|---|
| **Store** | Store details, Checkout, Products & inventory, Storefront appearance |
| **Money** | Payments, Tax & duties, Invoices & packing slips |
| **Operations** | Shipping, Emails & notifications, Team & roles |
| **Developer** | Webhooks, Audit log, Advanced, License |

Payments, Team & roles, Audit log and Advanced are listed for administrators only. What each screen holds is in the [Settings reference](/settings).

## Tools

Reached by the wrench icon in the header, or directly at `wp-admin/admin.php?page=ambikly&sub=tools`.

| Section | Cards |
|---|---|
| Get started | **Add sample products**, **Setup wizard**, and **Move from another store** (WooCommerce or Easy Digital Downloads: products, customers, orders and subscriptions, with redirects from the old product links) |
| Export | **Export products**, **Export orders**, **Product feed** |
| Import | **Import products** |
| Diagnostics | **System status**, and checks for other plugins using the store's pages and for **Theme templates** (each copy marked Up to date, Outdated or Not an Ambikly template) |

See [Import & export (CSV)](/import-export), [System status](/system-status) and [Setup wizard](/setup-wizard).

## Who can see what

| Role | Sees the Ambikly menu | Can change store data | Settings |
|---|---|---|---|
| Administrator | Yes | Yes | Every screen |
| Store Manager (`ambikly_store_manager`) | Yes | Yes | Not listed |
| Support Agent (`ambikly_support_agent`) | Yes | Read-only | Not listed |
| A custom role | Yes | As its areas allow (Manage, View or No access) | Only if its Store settings area allows |
| Everyone else | No | No | No |

Payments, plugins, file storage and the team screen stay with administrators whatever role someone has. See [Roles & permissions](/roles).

## Next

You know where everything is. [Products](/products) is the full field-by-field reference for the product editor, and the natural next stop.
