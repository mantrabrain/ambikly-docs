---
title: "Social Login"
description: "Sign in with Google or Facebook using the store's own app credentials, with accounts connected safely. Adds Continue with Google and Continue with Facebook buttons to the…"
prev:
  text: "Smart Search"
  link: /addons/smart-search
next:
  text: "Software Licensing Pro"
  link: /addons/license-pro
---

# Social Login <span class="pro-pill">PRO</span>

> Sign in with Google or Facebook using the store's own app credentials, with accounts connected safely.

<p><strong>Category:</strong> Customer · <strong>Enable at:</strong> <span class="screen-path">Ambikly → Add-ons → Social Login</span></p>

## What it does

Adds Continue with Google and Continue with Facebook buttons to the WordPress login form, the store's own sign-in form and anywhere the [ambikly_social_login_buttons] shortcode is placed. A button first goes through the store, which sets a state value bound to the shopper's browser; the callback checks that state, confirms the provider is switched on, and exchanges the code with the provider server to server. Who the shopper becomes is decided in order: the account already connected to that Google or Facebook identity; otherwise the customer account with the same email, connected now, but only when the provider says the address is verified, never a staff account and never one already connected to a different identity; otherwise a new customer account for a verified address. Anything else lands on the sign-in page with a message saying what to do. Signed-in customers connect or disconnect each provider under Profile, Connected accounts, and return to the page they started from after signing in.

## Capabilities

- Google (OpenID Connect) and Facebook sign-in with your own app credentials
- State value bound to the shopper's browser, checked on return
- Switched-off providers refused at the callback, not just hidden
- Existing customer accounts connected by email only when the provider confirms the address is verified
- Staff accounts never connected by email; staff connect from their own account page
- New customer accounts created only for verified addresses
- Connected accounts section in the customer's profile, to connect or disconnect each provider
- Clear messages when a sign-in cannot go ahead, with what to do instead
- Return to the page the shopper started from after signing in
- Client secrets masked in every settings response

## Turn it on

<ol class="step-list">
  <li>Make sure <strong>Ambikly Pro</strong> is active and your license is activated under <span class="screen-path">Ambikly → Settings → License</span>.</li>
  <li>Go to <span class="screen-path">Ambikly → Add-ons</span>, find <strong>Social Login</strong> and switch it on. There is nothing else to install.</li>
  <li>Open its settings panel and set the options listed below.</li>
  <li>Visit your storefront to confirm the new surface appears: continue with google and continue with facebook buttons on the sign-in forms.</li>
</ol>

## Settings

Open the add-on's settings panel from <span class="screen-path">Ambikly → Add-ons → Social Login</span>.

| Setting | What it controls |
| --- | --- |
| **Offer "Continue with Google"** | Shows the Google button on the sign-in forms once a client ID is set. Off by default. |
| **Google client ID** | From an OAuth client in Google Cloud Console. Under Authorized redirect URIs, add your site address followed by /?ambikly_social=google (the settings panel shows the exact address). Shown when “Offer ‘Continue with Google’” is on. |
| **Google client secret** | From the same OAuth client in Google Cloud Console. Stored on your server and masked in the admin. Shown when “Offer ‘Continue with Google’” is on. |
| **Offer "Continue with Facebook"** | Shows the Facebook button on the sign-in forms once an app ID is set. Off by default. |
| **Facebook app ID** | From your Facebook app. Under Facebook Login settings, add your site address followed by /?ambikly_social=facebook as a Valid OAuth Redirect URI (the settings panel shows the exact address). Shown when “Offer ‘Continue with Facebook’” is on. |
| **Facebook app secret** | From your Facebook app's basic settings. Stored on your server and masked in the admin. Shown when “Offer ‘Continue with Facebook’” is on. |

## Where it appears

**On the storefront**

- Continue with Google and Continue with Facebook buttons on the sign-in forms
- [ambikly_social_login_buttons] shortcode
- Connected accounts section under Profile in the customer account

**In the admin**

- Provider switches, client IDs and secrets in the add-on settings panel, with the redirect address to register at each provider

## Third-party services

This add-on talks to:

- Google OAuth 2.0 and OpenID Connect
- Facebook Login (Graph API)

You supply your own credentials; they are stored on your server and masked in the admin. Nothing is proxied through Ambikly.

## For developers

**Core hooks it listens to**

- `init`
- `login_form`
- `ambikly_login_form_after`
- `ambikly_account_tab_profile`
- `ambikly_storefront_content_shortcodes`

The full list is in the [hooks reference](/developers/hooks).

## Questions

### What if I already have an account with that email?

If the provider confirms the address is verified (Google says so explicitly; Facebook only returns confirmed addresses), a customer account with that email is connected and signed in. A staff account is never connected this way: sign in with your password and connect the provider under Profile, Connected accounts.

### Which redirect address do I register with Google and Facebook?

Your site's address with ?ambikly_social=google or ?ambikly_social=facebook added, for example your-site/?ambikly_social=google. The settings panel shows the exact address for your site next to each client ID.

### Can a customer stop using Google or Facebook later?

Yes. Under Profile, Connected accounts, each connected provider has a Disconnect button, and a provider can be connected again the same way.

### Is Apple Sign In supported?

No. It needs a signed client-secret token and its own review, so it was left out rather than shipped as a switch that does nothing.

## Works well with

[Wishlist](/addons/wishlist) · [Loyalty Points](/addons/loyalty-points)

## Turning it off

Switch the add-on off from <span class="screen-path">Ambikly → Add-ons</span>. Its settings and data stay in the database, so turning it back on restores exactly what you had. A lapsed license pauses it the same way — the store keeps selling on the free core, and nothing is deleted.

<div class="pro-callout">
  <div class="pro-callout__head"><span class="pro-callout__badge">PRO</span><span class="pro-callout__title">Social Login is part of Ambikly Pro</span></div>
  <p class="pro-callout__desc">One license covers all 42 add-ons — $99 a year or $199 once for one site, or $249 a year or $599 once for up to 10 sites with Agency. Nothing here is sold separately.</p>
  <a class="pro-callout__cta" href="https://ambikly.com/pricing/">See pricing →</a>
</div>
