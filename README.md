# Click ID Capture by New North Digital

A Google Tag Manager (web) template that captures advertising click identifiers on landing and keeps them available so they travel with an offline lead or order into your CRM, sheet, or warehouse.

It captures, in one tag:

- **Google Ads:** `gclid`, `gbraid`, `wbraid` from the URL
- **GA4:** `client_id` from the `_ga` cookie
- **Meta:** `fbclid` from the URL, formatted into the `_fbc` value (`fb.1.<click-time-ms>.<fbclid>`, the format Meta's Conversions API matches on), plus the pixel's `_fbp`

The captured ids are written to first-party cookies, pushed to the `dataLayer`, and exposed on a `window` object so page code can read them.

### fbclid vs _fbc

You send `fbc` to Meta's Conversions API, not the raw `fbclid`, and it must be in the `_fbc` format `fb.1.<click-time-ms>.<fbclid>`. The timestamp has to be the click time, so this tag builds it at landing. If the Meta pixel is present it also writes its own `_fbc`; prefer that one at conversion time when it exists.

### Timing: capture at landing, read cookie-ids at conversion

The identifiers split into two kinds, and they behave differently:

- **URL-derived** (`gclid`, `gbraid`, `wbraid`, `fbclid`) are in the address bar the moment the page loads. This tag captures and persists them at landing. No dependency, no race.
- **Cookie-owned by other tags** (`client_id` from `_ga`, `_fbp` from the Meta pixel) are written by gtag / the pixel, which may not have run yet when this tag fires. On a single-page lead form the visitor can submit before those cookies exist, so this tag's snapshot can be missing `client_id` / `_fbp`.

So read the cookie-owned ids **at the moment of conversion** (form submit, or server-side at ingest), when gtag and the pixel have definitely run. The on-submit snippet below does exactly that. Firing this tag on **Window Loaded** rather than the first page event also makes the snapshot more complete. If `analytics_storage` consent is denied, `_ga` never exists client-side, so there is simply no `client_id` to read (GA4's consent-mode modeling covers attribution there).

## How the id reaches your CRM

This tag makes the click ids **available and stored**. Getting them **into** your CRM is a per-form step, because a GTM web template runs in a sandbox with no DOM access and cannot inject or fill form fields itself. Two reliable options:

1. **Fill hidden fields you already created.** Add hidden fields (`gclid`, `client_id`, `fbc`, `fbp`, …) to your form in your CRM / form builder, then an on-submit snippet fills them. A hidden field the form builder does not know about is often dropped, so create it in the form first. The snippet below reads the cookie-owned ids (`client_id`, `_fbp`, `_fbc`) **live at submit time** so they are current even for a same-page lead (see Timing above), and merges the URL ids from `window.nndClickIds`:

```html
<script>
(function () {
  function cookie(name) {
    var m = document.cookie.match('(^|;)\\s*' + name + '\\s*=\\s*([^;]+)');
    return m ? decodeURIComponent(m.pop()) : '';
  }
  function clickIds() {
    var ids = window.nndClickIds ? Object.assign({}, window.nndClickIds) : {};
    var ga = cookie('_ga'); // GA1.<n>.<part1>.<part2>
    if (ga) { var p = ga.split('.'); if (p.length >= 4) ids.client_id = p[2] + '.' + p[3]; }
    var fbc = cookie('_fbc') || cookie('nnd_fbc'); // prefer the pixel's _fbc
    if (fbc) ids.fbc = fbc;
    var fbp = cookie('_fbp');
    if (fbp) ids.fbp = fbp;
    return ids;
  }
  function fill(form, ids) {
    Object.keys(ids).forEach(function (k) {
      if (!ids[k]) return;
      var input = form.querySelector('[name="' + k + '"]');
      if (input) input.value = ids[k]; // fill an existing hidden field only
    });
  }
  document.addEventListener('submit', function (e) {
    if (e.target && e.target.tagName === 'FORM') fill(e.target, clickIds());
  }, true);
})();
</script>
```

   This handles standard forms that submit their DOM. AJAX / SPA / form-builder forms serialize a known field list rather than the DOM, so for those use option 2 instead.
2. **Read the cookie server-side.** When the order or lead is submitted, your server reads the `nnd_gclid`, `_ga`, `_fbp`, `_fbc` cookies off the request and stamps them onto the record. This does not depend on the form carrying the field, is immune to the timing race, and survives longer on Safari (see below). It is the most robust option.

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
