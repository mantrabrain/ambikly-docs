---
title: Roles & permissions
description: Ambikly's three capabilities, the Store Manager and Support Agent roles, custom roles built from the areas of the store, the finance permission, what stays Administrator-only, and how to give someone store access.
prev:
  text: "Customers"
  link: /customers
next:
  text: "B2B companies & Net Terms"
  link: /b2b-companies
---

# Roles & permissions

Ambikly lets you give a bookkeeper, a support agent, a packer or a contractor access to the store without making them a WordPress Administrator. There are two built-in roles, a separate finance permission for anything that creates or releases money, and, since 1.2.0, custom roles you build yourself under <span class="screen-path">Ambikly → Settings → Team & roles</span>.

## The three capabilities

| Capability | Grants |
|---|---|
| `ambikly_manage_store` | Full create, edit and delete on store operations: orders, refunds, customers, products, variations, attributes, categories, coupons, reviews, shipping, tax, companies and the job queue. |
| `ambikly_view_store` | Read-only equivalent — list and view, no writes. Also required to see the Ambikly menu item at all. |
| `ambikly_manage_finance` | Operations that create money or release it: issuing store credit, granting loyalty points, approving a vendor or affiliate payout, and creating a 100%-off coupon. Added in 1.1.0. |

Administrators hold all three. The finance permission is **not** part of the Store Manager role: a store manager can process orders and refunds, but cannot hand out unlimited credit or a free-goods coupon unless you allow it for that person. Someone without it is refused with a message such as `A 100% discount requires finance permissions. Ask an administrator, or lower the amount.`, and the refusal is recorded in the audit log.

None of the three covers Payments, plugins and the Pro add-on switches, file storage, the team screen, webhook configuration, System Status, Import/Export, Email Templates, the audit log or the Setup wizard. Those remain `manage_options` — see [What stays Administrator-only](#what-stays-administrator-only).

## The two built-in roles

| Role | Slug | Capabilities |
|---|---|---|
| Store Manager | `ambikly_store_manager` | `read`, `upload_files`, `ambikly_manage_store`, `ambikly_view_store` |
| Support Agent | `ambikly_support_agent` | `read`, `ambikly_view_store` |

The Team & roles screen describes them in one line each:

- **Store manager** — runs the store: orders, refunds, products, customers, coupons, shipping and tax. Not settings, payments or plugins.
- **Support agent** — looks things up: orders, customers, products and reports. Cannot change anything.

`upload_files` is on Store Manager because the product image and gallery picker needs it. Support Agent does not get it, and does not need it.

A store manager can also be allowed finance work: tick **Also allow finance work** when you give the role, or switch it in the **Finance** column of the team list. That adds `ambikly_manage_finance` to that one person. Only a store manager can hold it; a support agent never keeps it.

## Custom roles

When neither built-in role fits — a packer who sees orders and changes stock, a marketer who only runs coupons — build your own role under <span class="screen-path">Ambikly → Settings → Team & roles</span>, in the **Custom roles** card.

<ol class="step-list">
  <li>Click <strong>New role</strong>.</li>
  <li>Give it a <strong>Name</strong> (up to 60 characters, for example <em>Warehouse</em>) and, optionally, a <strong>Description</strong>, shown beside the role when you give it to someone.</li>
  <li>Under <strong>What this role can do</strong>, set each area of the store to <strong>Manage</strong>, <strong>View</strong> or <strong>No access</strong>. Manage includes view.</li>
  <li>Click <strong>Save role</strong>.</li>
  <li>Give the role to a person in the <strong>Give store access</strong> card above, as described in <a href="#giving-someone-store-access">Giving someone store access</a>.</li>
</ol>

The areas, in the order the editor lists them:

| Area | Covers | Levels |
|---|---|---|
| **Orders** | Orders, invoices, packing slips and download access | View, Manage |
| **Products and stock** | Products, categories, attributes, tags, brands, stock levels, stock history and reviews | View, Manage |
| **Customers** | Customers and companies | View, Manage |
| **Coupons** | Coupons, below 100% off. A full discount also needs finance | View, Manage |
| **Reports** | The dashboard and every report | View only |
| **Refunds and money** | Refunds, store credit, loyalty points, payouts and discounts that make an order free | Manage only |
| **Store settings** | Store, shipping, tax, invoice and storefront settings. Never payments, email, file storage, plugins or the team | View, Manage |
| **Pro add-ons** | The screens Pro add-ons add: subscriptions, gift cards, affiliates and the rest. Not switching add-ons on or off | View, Manage |

A role set to **View** in every area it has is a read-only staff role: the person can open those screens and see everything in them, and every save is refused.

Rules the editor enforces:

- A role needs access to at least one area.
- Its name must be unique and cannot be a built-in name (Administrator, Store Manager, Support Agent).
- A store can have up to 30 custom roles.
- A role with **Manage** on Products and stock also gets `upload_files`, for the product image picker.
- Payments, plugins, file storage and the team screen stay with administrators, whatever the role says.

Editing a role changes it for everyone who holds it at once. Deleting a role takes it away from those people; they keep their other WordPress roles, and anyone left with no role at all gets the site's default role (usually Subscriber).

### How a custom role is enforced

A custom role is a real WordPress role (`ambikly_role_{slug}`) that carries one capability per area and level, such as `ambikly_orders_view` and `ambikly_orders_manage`. A person with a custom role is never given `ambikly_view_store` or `ambikly_manage_store` outright. While a REST request is being answered, those capabilities are true for them only when the route belongs to an area their role reaches at that level. A route that is in no area answers 403 to them. So every existing permission check enforces the custom role without being changed, and the admin turns off what the server would refuse.

## What each role can reach

Read access is enough for a screen to load; write access is checked separately on every save.

| Area | Administrator | Store Manager | Support Agent | Custom role |
|---|---|---|---|---|
| Ambikly menu and Dashboard | Full | Full | View | With any area |
| Products, variations, attributes, stock | Full | Full | View | Products and stock |
| Categories, tags, brands | Full | Full | View | Products and stock |
| Reviews | Full | Full | View | Products and stock |
| Orders, invoices, packing slips | Full | Full | View | Orders |
| Refunds | Yes | Yes | No | Refunds and money |
| Customers and addresses | Full | Full | View | Customers |
| B2B companies and buyers | Full | Full | View | Customers |
| Coupons below 100% off | Full | Full | View | Coupons |
| 100%-off coupons, store credit, points, payouts | Yes | Only with finance allowed | No | Refunds and money |
| Reports | Yes | Yes | Yes | Reports |
| Shipping zones and methods, tax rates | Full | Full, through the API | View, through the API | Store settings |
| Store settings (store, checkout, products, shipping, tax, invoices, appearance) | Full | **No** | **No** | Store settings |
| Pro add-on screens | Full | Full | View | Pro add-ons |
| Webhook delivery logs | Yes | View, through the API | View, through the API | No |
| Job queue | Full | Retry/manage | View | No |
| **Payments** | Full | **No** | **No** | **No** |
| **Team & roles** | Full | **No** | **No** | **No** |
| **File storage** | Full | **No** | **No** | **No** |
| **Add-ons on/off, License** | Full | **No** | **No** | **No** |
| **Webhook configuration** | Full | **No** | **No** | **No** |
| **Emails & templates** | Full | **No** | **No** | **No** |
| **Audit log** | Full | **No** | **No** | **No** |
| **System Status, Import / Export, Setup wizard** | Full | **No** | **No** | **No** |

In the admin, shipping zones and tax rates live under Settings, which the built-in roles cannot open, so a store manager or support agent reaches them only through the REST API. To let staff work on shipping and tax in the admin, give them a custom role with the Store settings area.

### What stays Administrator-only

Each of these is `manage_options` for a reason, not by oversight:

- **Payments** — gateway API keys and secrets.
- **File storage** — the storage bucket's access keys.
- **Team & roles** — whoever can change roles can give themselves anything.
- **Add-ons and License** — switching Pro add-ons on or off, the license and updates.
- **Webhook configuration** — an external endpoint and its signing secret means being able to send store events anywhere. The delivery logs are readable with `ambikly_view_store`, with the secret masked.
- **Emails & templates** — raw HTML editing.
- **Audit log** — the record of what staff did.
- **System Status** — server diagnostics.
- **Import / Export** — bulk access to every product and order in one request.
- **Setup** — re-running store bootstrap.

No role other than Administrator can reach any of them, through the UI or through the REST API.

## Capabilities by REST namespace

Every admin route in `ambikly/v1` gates on one of three checks.

| Check | Passes for | Used by |
|---|---|---|
| `store_view_permission` | `ambikly_view_store`, `ambikly_manage_store`, `manage_options` | List and read endpoints for orders, customers, products, categories, coupons, reviews, companies, reports, shipping, tax, webhook logs, jobs |
| `store_permission` | `ambikly_manage_store`, `manage_options` | Create, update and delete endpoints; refunds; record-payment; shipping and tax changes |
| `admin_permission` | `manage_options` only | Payments, Team & roles, file storage, webhook configuration, System Status, Import/Export, Email Templates, audit log, Setup |

The store settings routes accept administrators, and people whose custom role has the Store settings area (view to read, manage to save, and only the store's own settings groups). Money-making routes also ask for the finance permission on top of their usual check. Because `store_view_permission` falls through to `store_permission`, anyone who can write can always read. See [Endpoint reference](/developers/endpoints).

## Giving someone store access

The person needs a WordPress account first (<span class="screen-path">Users → Add New</span>). Then:

<ol class="step-list">
  <li>Go to <span class="screen-path">Ambikly → Settings → Team & roles</span>. Only administrators see this screen.</li>
  <li>In <strong>Give store access</strong>, enter the <strong>Email of a user of this site</strong>.</li>
  <li>Choose a <strong>Role</strong>: Store manager, Support agent, or one of your custom roles.</li>
  <li>For a store manager, tick <strong>Also allow finance work</strong> if they should issue store credit and loyalty points, approve vendor and affiliate payouts, and create 100%-off discounts.</li>
  <li>Click <strong>Give access</strong>. Each change on this screen is saved at once.</li>
</ol>

The store role is added beside the person's other WordPress roles, so an Editor stays an Editor. **People with store access** lists everyone who has it, with their role and finance permission; change a role from the list, or click **Remove access** to take away only what this screen gave. Administrators are listed but always have full access, and nobody can change their own access.

The screen never creates an account and sends no email. You can also give the built-in roles from <span class="screen-path">Users → All Users</span>, because Store Manager and Support Agent are real WordPress roles that appear in WordPress's own role dropdown.

<div class="ui-tip"><strong>Tip:</strong> Capabilities are what the plugin actually checks — the roles are convenient bundles. You can add a single Ambikly capability to an existing role with <code>get_role('editor')->add_cap('ambikly_view_store')</code>, and anyone given store access some other way, such as by a role plugin, is still listed on the team screen.</div>

## Self-healing on `admin_init`

The built-in roles are registered when the plugin is activated, and re-checked on every `admin_init`. If one has gone missing — a plugin conflict, a botched multisite step, a user-management plugin that rebuilt the role table — it is recreated on the next admin page load.

The same pass re-grants `ambikly_manage_store`, `ambikly_view_store` and `ambikly_manage_finance` to the Administrator role. These operations are no-ops when the role and capability already exist, so this costs effectively nothing. It never adds the finance permission to Store Manager, so giving it stays a per-person choice.

Practical consequence: **you cannot permanently remove these capabilities from Administrator**. Strip one and it comes back on the next admin request. Restrict access by moving people off the Administrator role instead.

The same is true of the two built-in roles. Deleting `ambikly_store_manager` with a role editor recreates it, with its original capability set, on the next admin load. To narrow what someone can do, give them a custom role instead.

## Removing the roles

The roles, the custom roles and the Administrator's capabilities are removed only by uninstalling the plugin **and** only when you have opted into full data removal under <span class="screen-path">Ambikly → Settings → Advanced</span>.

Deactivating the plugin leaves every role in place. Users keep the role assignment, and it takes effect again the moment the plugin is reactivated.

## These roles are not the same as B2B buyer roles

Ambikly uses the word "role" in two unrelated places, and they do not interact.

| | Staff roles | Company buyer roles |
|---|---|---|
| Names | Store Manager, Support Agent, your custom roles | Owner, Buyer |
| Where they live | The WordPress user table | `ambikly_company_users` |
| Who they describe | Your staff | Your B2B customers |
| Assigned from | <span class="screen-path">Settings → Team & roles</span> | The company's Buyers panel, or an invitation |
| What they grant | Access to the Ambikly admin | The ability to order on a company's credit line, and for an owner, to invite other buyers |

A company owner has no WordPress capability of any kind beyond being logged in. Their self-service routes check membership of that specific company directly, because there is no WordPress capability for "owns company #4". See [B2B companies & Net Terms](/b2b-companies).

## Choosing a role

**Support agent** suits anyone who answers customer questions: they can look up an order, read its notes, see a customer's history and open an invoice, but they cannot change a status, issue a refund, or edit a product.

**Store manager** suits anyone who runs day-to-day operations: fulfilling orders, issuing refunds, editing the catalog and managing coupons. They cannot touch payment credentials, webhooks or the store's settings, and they cannot create money unless you allow finance work.

**A custom role** suits anyone who needs a different mix: manage in one area, view in another, nothing elsewhere.

If someone needs to change a payment gateway, an email template or who is on the team, they need Administrator.

## The menu itself is capability-gated

The **Ambikly** item in the WordPress admin menu, and the page it opens, both require `ambikly_view_store`, which a custom role has whenever it reaches at least one area. Screens a person cannot reach are left out of their menu.

Legacy `?page=ambikly-{module}` links are redirected to the single-page app's own route, carrying any `action` and `id` parameters across, so an old bookmark still lands on the right screen for whichever role follows it.

## Common setups

**A support desk.** Support agent for every agent. They can answer "where is my order", read notes, look up a customer's history and open an invoice, and cannot accidentally change anything. Escalate status changes and refunds to a store manager.

**A warehouse or fulfillment contractor.** A custom role such as *Warehouse*: Orders on Manage, Products and stock on Manage, everything else No access. They can move orders along, print packing slips and change stock, and they cannot see customers' lists, coupons or reports.

**A bookkeeper.** A custom role with Orders and Reports on View, and Refunds and money on Manage if they issue refunds. Or Support agent, if they only read.

**A marketer.** A custom role with Coupons on Manage and Reports on View.

**An agency or developer.** Administrator, because Payments, add-ons and webhook configuration are all `manage_options`.

## Troubleshooting

| Symptom | Cause |
|---|---|
| A new staff member sees no Ambikly menu | The page was cached. Reload the admin; the capability check runs per request. |
| A store manager gets no Settings screens | Expected. The store settings need Administrator or a custom role with the Store settings area. |
| A store manager cannot create a 100%-off coupon or issue store credit | Expected. That needs the finance permission: tick **Also allow finance work** for them on the team screen. |
| "Only a store manager can be allowed to issue credit, points, payouts and full discounts." | Finance work was asked for a support agent or a custom role. For a custom role, use the Refunds and money area instead. |
| Someone with a custom role gets 403 on a screen | Their role does not reach that area, or not at Manage. Edit the role; the change applies at once. |
| A capability removed from Administrator keeps coming back | Expected. All three capabilities are re-granted to Administrator on every `admin_init`. |
| A built-in role deleted with a role-editor plugin reappears | Expected. Both built-in roles are recreated on every `admin_init` if missing. |
| A store manager cannot upload a product image | Check that the role still carries `upload_files` — a role-editor plugin may have stripped it, and the self-heal recreates only a missing role, not a modified one. |

## What a read-only role cannot see on an order

Order transactions carry the gateway's full, unredacted payload — the complete Stripe payment intent or PayPal capture, including gateway customer ids, payer name and address, and the receipt email. Those fields are stripped from the order response before it is sent, for every caller. The admin UI never rendered them, so nothing is lost, and a read-only role is not handed raw payment-gateway internals.

## For developers

Check capabilities directly rather than checking for a role:

```php
if (current_user_can('ambikly_manage_store')) {
    // create, update, delete
}
if (current_user_can('ambikly_view_store')) {
    // list, view
}
if (\Ambikly\Services\Capabilities::currentUserCanManageFinance()) {
    // store credit, points, payouts, full discounts
}
```

The constants are `Ambikly\Services\Capabilities::MANAGE_STORE`, `::VIEW_STORE`, `::MANAGE_FINANCE`, `::ROLE_STORE_MANAGER` and `::ROLE_SUPPORT_AGENT`. The `ambikly_user_can_manage_finance` filter lets a site widen the finance check deliberately.

When adding your own REST route, gate it with the same helpers the core controllers use — `store_permission()` for writes, `store_view_permission()` for reads, `admin_permission()` for anything that exposes credentials. A route in `ambikly/v1` that is not in one of the custom-role areas answers 403 to people with a custom role; routes in `ambikly-pro/v1` count as the Pro add-ons area (reports as Reports). See [REST API](/developers/rest-api) and [Addon SDK](/developers/addon-sdk).

<div class="ui-warn"><strong>Careful:</strong> A Pro add-on that registers its own routes is responsible for its own permission checks. The custom-role areas decide when <code>ambikly_view_store</code> and <code>ambikly_manage_store</code> are true, so they only protect a route that asks for one of them.</div>

The team screen's routes are `GET`/`POST /team`, `POST`/`DELETE /team/{id}`, `GET`/`POST /team/roles` and `POST`/`DELETE /team/roles/{slug}`, all Administrator-only.

## Where to go next

- [B2B companies & Net Terms](/b2b-companies) — company accounts and buyer roles, which are separate from these staff roles.
- [Customers](/customers) — what a support agent can look up.
- [Settings reference](/settings) — the Administrator-only screens.
- [Endpoint reference](/developers/endpoints) — per-route permissions.
