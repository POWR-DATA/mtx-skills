# Static Website Config and CSP — Reference

Load-on-demand excerpts for [`SKILL.md`](SKILL.md). Illustrative — load-bearing lines only; replace `<...>` placeholders.

---

## Route order: hidden files, MIME routes, per-asset cache, catch-all

```json
{
  "routes": [
    { "route": "/sitemap.xml", "headers": { "Content-Type": "application/xml" } },
    { "route": "/.well-known/apple-app-site-association", "headers": { "Content-Type": "application/json" } },

    { "route": "/docs/*",        "statusCode": 404 },
    { "route": "/infra/*",       "statusCode": 404 },
    { "route": "/scripts/*",     "statusCode": 404 },
    { "route": "/.github/*",     "statusCode": 404 },
    { "route": "/OPERATIONS.md", "statusCode": 404 },
    { "route": "/.gitignore",    "statusCode": 404 },

    { "route": "/*.css",   "headers": { "Cache-Control": "public, max-age=3600" } },
    { "route": "/*.js",    "headers": { "Cache-Control": "public, max-age=3600" } },
    { "route": "/assets/*", "headers": { "Cache-Control": "public, max-age=86400" } },

    { "route": "/old-page", "redirect": "/new/page", "statusCode": 301 },
    { "route": "/account",  "rewrite": "/account/index.html" },
    { "route": "/*",        "headers": { "Cache-Control": "public, max-age=0, must-revalidate" } }
  ],
  "globalHeaders": {
    "X-Content-Type-Options": "nosniff",
    "X-Frame-Options": "SAMEORIGIN",
    "Referrer-Policy": "same-origin",
    "Cache-Control": "public, must-revalidate, max-age=30",
    "Content-Security-Policy-Report-Only": "default-src 'self'; script-src 'self'; style-src 'self' 'unsafe-inline'; img-src 'self' data:"
  },
  "mimeTypes": {
    ".json": "application/json",
    ".xml":  "application/xml",
    ".txt":  "text/plain",
    ".vcf":  "text/vcard"
  }
}
```

Hidden files: wildcards match only at the end of a route, so list root files exactly. Verify live: `curl -sI https://<host>/OPERATIONS.md` → `404`, body not served.

To mask hidden paths as the branded 404 page instead (a bare `statusCode` + `rewrite` on a route fails config validation), gate with roles and map the 401:

```json
{ "route": "/docs/*", "allowedRoles": ["administrator"] },
...
"responseOverrides": { "401": { "rewrite": "/404.html", "statusCode": 404 } }
```

## Per-route CSP for a hosted Supabase auth page

```json
{
  "route": "/reset-password",
  "rewrite": "/reset-password.html",
  "headers": {
    "Content-Security-Policy": "default-src 'self'; script-src 'self' https://cdn.jsdelivr.net; connect-src https://<project-ref>.supabase.co; style-src 'self' 'unsafe-inline'"
  }
}
```

## Hub page beside its folder

`products.html` next to a `products/` folder of sub-pages: pin the hub and each sub-page explicitly.

```json
{ "route": "/products",             "rewrite": "/products.html" },
{ "route": "/products.html",        "redirect": "/products", "statusCode": 301 },
{ "route": "/products/widget",      "rewrite": "/products/widget.html" },
{ "route": "/products/widget.html", "redirect": "/products/widget", "statusCode": 301 }
```

List one form per path (`/products` or `/products/`, never both: duplicate route, failed deploy), and put specific routes above any wildcard that would also match them.

## Retiring a legacy landing page

```json
{ "route": "/apps/x",                "redirect": "/new-page", "statusCode": 301 },
{ "route": "/apps/x/index.html",     "redirect": "/new-page", "statusCode": 301 },
{ "route": "/apps/x/reset-password", "rewrite": "/apps/x/reset-password.html" }
```

Routes match exactly, so the child auth route (and emailed auth links) keep working.

## Real 404 instead of a fallback

```json
{
  "responseOverrides": { "404": { "rewrite": "/404.html", "statusCode": 404 } }
}
```

Remove the `navigationFallback` block, then re-check dynamic routes, rewrites, short links and API paths. Verify: `curl -sI https://<host>/no-such-page` returns `404`, not `200`.

## Required root file build check

```python
# run after the web export; point BASE at the live site to reuse it post-deploy
body = open("dist/ads.txt").read().strip()               # fails if missing
assert body == EXPECTED_ADS_TXT, "ads.txt body changed"
cfg = json.load(open("dist/staticwebapp.config.json"))
assert "/ads.txt" in cfg["navigationFallback"]["exclude"]   # if a fallback is still in use
assert cfg["mimeTypes"][".txt"] == "text/plain"
```

## Config-aware local preview

A plain static server ignores `staticwebapp.config.json`. A short stand-in applies its routes:

```python
cfg = json.load(open("staticwebapp.config.json"))
routes = {r["route"]: r for r in cfg["routes"] if "*" not in r["route"]}
# in do_GET: r = routes.get(path); 301/302 with Location for "redirect", serve the file for "rewrite"
```

Preview URL for a private repo when no PR comment appears: `gh run view <run-id> --log | grep azurestaticapps.net`.

## Outbound link attribution

`Referrer-Policy: same-origin` sends no referrer cross-origin, so tag outbound links (approval first, it is click tracking):

```html
<a href="https://<product-site>/?utm_source=<company-site>&utm_medium=referral">…</a>
<a href="https://play.google.com/store/apps/details?id=<app-id>&referrer=utm_source%3D<company-site>">…</a>
```

## Cache-busting and null-guarded shared script

```html
<script src="/scripts.js?v=3"></script>   <!-- bump ?v= whenever cached behaviour would break -->
```

With a page generator, stamp a content hash instead so changed assets get a new URL automatically:

```python
h = hashlib.sha256(open("styles.css", "rb").read()).hexdigest()[:8]
html = html.replace('href="/styles.css"', f'href="/styles.css?v={h}"')
```

```js
var y = document.getElementById('year'); if (y) y.textContent = new Date().getFullYear();
var btn = document.getElementById('menu-toggle'); if (btn) btn.addEventListener('click', toggleMenu);   // never onclick=""
```

## Fixed card grid

`repeat(auto-fit, minmax(240px, 1fr))` wraps four cards 3 + 1 in a 992 px container. For a fixed set, step the columns explicitly.

```css
.pricing { display: grid; gap: 1.5rem; grid-template-columns: 1fr; }
@media (min-width: 560px) { .pricing { grid-template-columns: repeat(2, 1fr); } }
@media (min-width: 960px) { .pricing { grid-template-columns: repeat(4, 1fr); } }
```
