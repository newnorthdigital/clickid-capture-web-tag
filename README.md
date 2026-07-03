# Click ID Capture by New North Digital

A Google Tag Manager (web) template that captures advertising click identifiers on landing and keeps them available so they travel with an offline lead or order into your CRM, sheet, or warehouse.

It captures, in one tag:

- **Google Ads:** `gclid`, `gbraid`, `wbraid` from the URL
- **GA4:** `client_id` from the `_ga` cookie
- **Meta:** `fbclid` from the URL (built into the `_fbc` value, `fb.1.<ms>.<fbclid>`) and the pixel's `_fbp`

The captured ids are written to first-party cookies, pushed to the `dataLayer`, and exposed on a `window` object so page code can read them.

## How the id reaches your CRM

This tag makes the click ids **available and stored**. Getting them **into** your CRM is a per-form step, because a GTM web template runs in a sandbox with no DOM access and cannot inject or fill form fields itself. Two reliable options:

1. **Fill a hidden field you already created.** Add a hidden `gclid` field to your form (in your CRM / form builder), then a small on-submit snippet copies `window.nndClickIds.gclid` into it. A hidden field that the form builder does not know about is often dropped, so create it in the form first.
2. **Read the cookie server-side.** When the order or lead is submitted, your server reads the `nnd_gclid` (and `_ga`, `_fbp`) cookie off the request and stamps it onto the record. This does not depend on the form carrying the field and survives longer on Safari (see below).

## A note on Safari / ITP durability

Cookies written by JavaScript (including this tag) are capped by Safari's Intelligent Tracking Prevention to about **7 days**, regardless of the lifetime you set. `localStorage` is capped the same way. For durable storage past 7 days, set the cookie **server-side** from a genuinely first-party endpoint (same-origin server-side GTM), which is exempt from that cap, or persist the id onto the order server-side at checkout.

## Installation

### From the Community Template Gallery

1. In GTM: **Templates → Search Gallery → "Click ID Capture by New North Digital"**.
2. Add it to your workspace.

### Manual

1. **Templates → New → Import**, select `template.tpl`.

## Setup

1. Create a new tag from the template.
2. Leave the defaults, or adjust the cookie prefix / lifetime and which platforms to capture.
3. Trigger it on **All Pages** (or at least on every landing page and the pages your forms live on).
4. To deliver the id into a form or record, use one of the two options under "How the id reaches your CRM" above.

## Field reference

| Field | Default | Purpose |
|---|---|---|
| Cookie name prefix | `nnd_` | Prefix for the cookies written (`nnd_gclid`, …). |
| Cookie lifetime (days) | `90` | Cookie expiry (Safari caps JS cookies to ~7 days). |
| Capture Google click ids | on | `gclid`, `gbraid`, `wbraid`. |
| Capture GA4 client_id | on | From the `_ga` cookie. |
| Capture Meta identifiers | on | `fbclid` to `_fbc`, and `_fbp`. |
| Expose on a window object | on | Read via `window.nndClickIds`. |
| Window object name | `nndClickIds` | The global to expose. |
| Push a dataLayer event | on | Ids under `nnd_click_ids`. |
| dataLayer event name | `nnd_clickid_capture` | The event pushed. |
| Log debug messages | off | Console logging in preview. |

## Permissions

- Read URL query parameters
- Read cookies: `_ga`, `_fbp`, `_fbc`, `nnd_gclid`, `nnd_gbraid`, `nnd_wbraid`, `nnd_fbc`
- Set cookies: `nnd_gclid`, `nnd_gbraid`, `nnd_wbraid`, `nnd_fbc`
- Access globals: `nndClickIds`, `dataLayer`
- Logging (preview only)

## Resources

- Google Ads click ids: https://support.google.com/google-ads/answer/9744275
- Meta `_fbc` / `_fbp` parameters: https://developers.facebook.com/docs/marketing-api/conversions-api/parameters/fbp-and-fbc

## Author

Created and maintained by [Freek Kampen](https://freekkampen.com) at [New North Digital](https://newnorth.nl).

## License

Apache 2.0. See [LICENSE](LICENSE).
