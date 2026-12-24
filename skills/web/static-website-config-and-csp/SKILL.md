---
name: static-website-config-and-csp
description: Configure and safely change a live static site on Azure Static Web Apps — staticwebapp.config.json routes, headers, caching and MIME types, Content Security Policy, and the front-end gotchas of editing a static HTML site in production
author: PowerData
version: 1.6.0
license: MIT
---

# Static Website Config and CSP

## Purpose

Own the `staticwebapp.config.json` and front-end layer of a live static site: security headers, cache policy, MIME types and routes (hidden files, redirects, rewrites), a Content Security Policy that is tightened without breaking pages, and the hard-won rules for editing a multi-page static HTML site that is already in production. Split from `static-website-hosting`, which provisions and deploys the site.

## When to use

After the site is live (see `static-website-hosting`), whenever you:

- Add or change headers, cache rules, MIME types, redirects, or rewrites in `staticwebapp.config.json`
- Introduce or tighten a CSP, or add JavaScript/CSS to a CSP-protected site
- Reuse another site's icons or images under `img-src 'self'` — copy the files into the repo; do not hotlink
- Reorganise pages into subfolders, add a mobile menu, or edit shared markup across pages
- Need to hide committed internal files, serve unusual file types (`.vcf`, extensionless well-known files), or host an auth page on the static site

## Inputs expected

Partial inputs are fine — infer from the repo and ask only where needed.

- The current `staticwebapp.config.json` and the site's folder layout
- The current CSP (if any) and where scripts/styles live (inline vs external)
- Which pages/URLs are public, transient (auth), or app deep-link targets
- What is being changed (new page, moved page, new script, header change, new file type)

---

## Guiding principles

- **Keep `staticwebapp.config.json` in source control** and use it for headers, MIME types, and explicit routes for files (e.g. `sitemap.xml`) that the SPA fallback would otherwise intercept.
- **Security headers go in `globalHeaders`, not a `/*` route.** Route-based headers apply only to HTML responses; `globalHeaders` covers CSS, JS, images — every response type.
- **Cache: `Cache-Control: public, must-revalidate, max-age=30` globally on Free tier** (no long-lived invalidation), then override per asset type with routes placed *before* the `/*` catch-all: `/*.css` and `/*.js` at `max-age=3600`, `/assets/*` at `max-age=86400`, HTML at `max-age=0, must-revalidate`. Route order matters — the catch-all must be last.
- **Everything under `app_location` is public unless a route hides it.** A committed doc, script or infra file is fetchable; a route with `"statusCode": 404` and no rewrite/redirect returns 404 without serving the body (verified live). Wildcards match only at the END of a route (`/docs/*`), so `/*.md` is unreliable — block directories plus exact-match root files (`/OPERATIONS.md`, `/.gitignore`). Dot-path routes work (`/.github/*`); the built-in `/.well-known/assetlinks.json` route proves it. See *Hiding internal files* in [`reference.md`](reference.md).
- **SWA rejects `statusCode` combined with `rewrite` on a route** ("Status code cannot be specified for a rule with Rewrite") — the deploy fails config validation in about 30 seconds and the site keeps serving the previous version. To mask blocked paths as a branded 404 page, put `"allowedRoles": ["administrator"]` on the routes plus a `"401": { "rewrite": "/404.html", "statusCode": 404 }` responseOverride — `statusCode` plus `rewrite` IS allowed inside `responseOverrides`.
- **An `<iframe srcDoc=...>` (about:srcdoc) inherits the EMBEDDING page's CSP**, so images/fonts loaded inside the iframe from an external host (e.g. an email preview pulling template images from the marketing site) are blocked unless the parent page's `img-src` allows that host — widen the global CSP `img-src`, not anything on the iframe.
- **A strict `img-src 'self'` CSP blocks hotlinking any cross-origin image**, so to reuse another site's icons or images you must copy the asset files into the repo and reference them same-origin. Widening `img-src` (the iframe case above) is for hosts that must load at runtime — not a substitute for copying assets you intend to serve.
- **Register MIME types explicitly** — `.xml application/xml`, `.txt text/plain` (crawlers), `.json`, `.vcf text/vcard` (iOS/Android "add to contacts" is unreliable on octet-stream). Extensionless files such as `apple-app-site-association` are served with the wrong content type unless an explicit route sets `Content-Type: application/json`.
- **A static `redirect` route drops the query string** (`/x?a=1` → bare target). Fine for a QR encoding a bare path; revisit if a link needs UTM pass-through.
- **`script-src 'self'` silently blocks inline `<script>` blocks *and* inline handler attributes (`onclick`, `onchange`).** They work locally (`file://` has no CSP) and fail on the live site. All JS lives in external same-origin `.js` files (`public/*.js` in a framework build); attach handlers with `addEventListener`. Keeping inline head scripts instead needs a `sha256-` hash per script in the policy, and each hash changes whenever that script's text changes — moving the scripts out is the sturdier route.
- **`style-src` still needs `'unsafe-inline'` until every `<style>` block and `style=` attribute is externalised** — extracting scripts alone does not let you tighten it. Deploy any new CSP as `Content-Security-Policy-Report-Only` first and clear the DevTools Console violations before enforcing. Give a page that will need a looser policy (e.g. a future ad page) its own route with its own header rather than loosening the site-wide one.
- **Guard every shared-script DOM lookup with a null check.** `document.getElementById('year').textContent = …` on a page without that element throws and halts *all* later script on the page. Write `var el = …; if (el) el.textContent = …`.
- **Cache-bust JS/CSS with a version query string** (`scripts.js?v=2`) and bump it whenever a change would break cached behaviour; after deploying, verify against the live URL (or hard refresh, Ctrl+Shift+R) — at `max-age=3600` the user may still be seeing the old file. A manually bumped `?v=` is easy to forget (the owner kept seeing old styles after a deploy): when pages come from a generator script, have it stamp each CSS/JS reference with a short hash of the file's content, so every changed asset gets a new URL automatically and unchanged ones stay cached. A shared script such as a header/footer web component has the same problem: the owner's browser keeps serving the old file under `max-age=3600, must-revalidate`, so a fixed layout still looks broken to them. Tell reviewers to hard-refresh before reporting a regression, and expect real visitors to pick the change up within the cache lifetime. See *Cache-busting* in `reference.md`.
- **On a templating-free static site every shared component is a separate copy per page.** Read each page's actual nav markup before editing — CTA text, hrefs and aria attributes routinely differ.
- **Mobile menu dropdowns live inside `<header>`, not after it** — a sticky header is a containing block; a nav outside it loses `backdrop-filter` and sticky positioning. When adding a hamburger menu, audit and replace stale mobile media-query rules for the nav rather than appending.
- **Reorganising into subfolders: redirect every old URL** — 301 for public/SEO pages, 302 for transient/auth pages — so links and app deep-links keep working. SWA serves `index.html` for a directory and `foo.html` for `/foo`; add an explicit `rewrite` for the no-trailing-slash folder URL to pin the canonical. Convert relative asset references (`styles.css`, `assets/…`) to root-absolute (`/styles.css`) on any relocated page — they otherwise 404. When `products.html` sits beside a `products/` folder of sub-pages, add an explicit `{"route": "/products", "rewrite": "/products.html"}` next to the `.html` to clean-URL 301, and give each sub-page its own rewrite and `.html` 301 (verified on the PR preview, where `/products` kept serving the hub). See *Hub page beside its folder* in `reference.md`.
- **SWA treats a path and its trailing-slash form as the same route**, so listing both fails the deploy as a duplicate route; define only one. When a wildcard route would also match a more specific child path, list the specific route first so the wildcard does not swallow it. Otherwise routes match exactly: retire a legacy landing page by changing its rewrite to a 301 to the replacement (and 301 its `/index.html` too) while leaving child auth routes such as `/apps/x/reset-password` untouched, so emailed auth links keep working.
- **Replace the SPA navigation fallback with a real 404.** A fallback answers every unknown path with HTTP 200 and the home page, which crawlers and ad reviewers treat as a soft 404. Remove it and use a `404` response override that serves a real not-found page with status 404, then check that dynamic routes, rewrites, short links and API paths still resolve. See *Real 404 instead of a fallback* in `reference.md`.
- **Fail the build when a required root file is missing.** A file such as `ads.txt` can be missing in production simply because the draft that added it was never merged, while a sibling file with the same content has been live for weeks. Make the web export fail if the built output lacks the file, has the wrong body, or the host config no longer excludes the path from the SPA fallback or no longer serves it as `text/plain`, and run the same check against the live site after deploy.
- **Test routing on the PR preview environment before merging**, because a plain local static server ignores `staticwebapp.config.json`. A short Python server that applies the exact rewrites and redirects from the config is a good local stand-in. For a private repo the deploy action may not post the preview URL as a PR comment, so grep the run log for `azurestaticapps.net`.
- **`Referrer-Policy: same-origin` sends no referrer on outbound links**, so product sites cannot see visits from the company site. Tag outbound links (`?ref=…` or `utm_source=…&utm_medium=referral`, and `&referrer=utm_source%3D…` for Google Play), and get explicit approval first, since this counts as click tracking.
- **A static page can double as a Supabase auth page** (password reset): read the recovery token from the URL hash, load supabase-js from a CDN, `setSession` then `updateUser`; give its route a `rewrite` to the `.html` and a per-route CSP allowing `connect-src https://<project-ref>.supabase.co` and `script-src … https://cdn.jsdelivr.net`. See `supabase-auth-email` for hardening those pages.
- **A page that is an App Link / Universal Link target is verified domain-wide by `.well-known/assetlinks.json`** (`handle_all_urls`) — moving its URL needs no assetlinks edit, but the app's intent-filter paths and any auth redirect URLs must be updated app-side.
- **The SWA edge serves the previous HTML for a minute or two after a successful deploy.** A check run straight after `gh run watch` showed five of seven pages still on old content and looked like a partial deploy. Verify with a cache-busting query string plus a `Cache-Control: no-cache` request header before concluding anything failed.
- **Scope every bulk edit to its own block.** A site's nav and footer can contain the same link pairs, so a regex meant to add a footer link also rewrote the nav and put a fifth item in the main nav on seven pages — pages whose nav link carried `aria-current` escaped only by accident. Anchor the edit inside `<nav ...>...</nav>` or the footer `<div>`, and afterwards verify the nav's exact item list rather than checking the new link exists somewhere on the page.
- **Specificity turns a span into a nav link the moment you make it an anchor.** `.site-nav a` (0,1,1) beats a bare `.nav-pill` (0,1,0), so a pill silently adopts the nav link's padding, radius and colour; carry both selectors (`.nav-pill, .site-nav a.nav-pill`). New components layered on a legacy stylesheet are overridden the same way: `.prose p { margin: 0 0 1.1em }` (0,1,1) beat `.article-body > * { margin-inline: auto }` (0,1,0) and left the text column off-centre, and a legacy `.prose th { text-transform: uppercase }` leaked into a new table. Raise specificity deliberately (`.prose.article-body > *`, `.prose .article-table th`) and check the computed style, not just the new rule. For a two-row mobile header, put the login link outside `<nav>` as a sibling of the brand, give the header wrapper `flex-wrap: wrap`, let `.brand { margin-right: auto }` push the login link right on row one with the nav at `width: 100%` on row two, and swap `order` at desktop widths so the login link sits furthest right.
- **A shortened link label must still appear in its `aria-label`.** WCAG 2.5.3 (Label in Name) means voice-control users saying "click Login" match nothing if the accessible name says "Practitioner portal". Changing a visible label from "Portal" to "Login" therefore also means changing `aria-label="Practitioner portal"` to `aria-label="Practitioner login"`.
- **Self-hosted MP4s need an explicit MIME mapping to stream.** Map `.mp4` to `video/mp4` in `mimeTypes` and byte-range requests return 206; set CSS `aspect-ratio` to the encoded dimensions so the player reserves its space before the poster loads. Because `/assets/*` carries a long cache, reference videos and posters with `?v=N` and bump it whenever a file is replaced.
- **Check that every referenced asset actually resolves when touching a page's head.** Pages carried a `<script src="/canonical.js">` for a file that did not exist, so it 404ed on every load of three pages and left them with no canonical tag at all. Prefer a static `<link rel="canonical">` over a script-injected one.
- **A narrow headless window is not a phone viewport.** Headless Edge/Chrome will not lay out below roughly 500 px with `--window-size`, and an iframe wrapper can render blank — and on the deployed site the production `frame-ancestors` / `X-Frame-Options` headers block the frame anyway. Emulate the device over the DevTools protocol instead (see the `headless-browser-review-screenshots` skill), or ask the owner for a phone screenshot of a deployed URL.
- **Fit a headline to one line by measuring it.** Compute the title's width at the current font size, scale the `clamp()` maximum so the full title fits the column, and add `text-wrap: balance` so smaller screens wrap into even lines instead of orphaning the last word. For text overlaid on an aspect-locked photo, set the overlay's bottom padding as a percentage (padding % is relative to width) to keep a byline level with a logo inside the image at every width.
- **`auto-fit` grids orphan cards in a fixed set.** `repeat(auto-fit, minmax(240px, 1fr))` cannot fit four cards in a 992 px content width (four cards plus gaps exceed it), so a four-plan pricing grid wrapped 3 + 1 with one orphaned card. For a fixed set of cards use explicit breakpoints — one column, two from about 560 px, four from about 960 px. See *Fixed card grid* in `reference.md`.

## Process

1. **Read the current config and CSP**, and list every page and its shared components (nav, footer, scripts).
2. **Headers & cache** — security headers in `globalHeaders`; global short cache; per-asset routes before `/*`.
3. **MIME & routes** — sitemap/robots/well-known/`.vcf` entries; 404 routes for internal files (directory + exact-match); redirects/rewrites for moved pages, one form per path (not both `/x` and `/x/`), specific routes before wildcards; a real `404` override instead of an SPA fallback; a build check for required root files such as `ads.txt`.
4. **CSP** — externalise scripts (to same-origin files, not `sha256-` hashes) and handlers, then styles; copy reused third-party images into the repo (same-origin) rather than hotlinking under `img-src 'self'`; deploy Report-Only, clear violations, enforce; per-route CSP for pages that need CDN/Supabase or a looser policy.
5. **Front-end edits** — inspect each page's markup, place mobile nav in `<header>`, replace stale media rules, null-guard shared scripts, root-absolute assets on moved pages, explicit breakpoints for fixed card sets, deliberate specificity over legacy rules, bump `?v=` (or content-hash stamp from the generator), tag outbound links only with approval.
6. **Test routing on the PR preview** (or a local server that applies the config) before merging.
7. **Deploy and verify live** — fetch the live URL for headers, 404s on hidden files, redirects, CSP console; hard refresh for cached JS/CSS; for phone layout on a deployed URL, ask the owner for a phone screenshot.
8. **Verify the deploy past the edge cache** — cache-busting query plus `Cache-Control: no-cache`, on every page you changed, not just one; unknown paths return 404 and required root files serve as `text/plain`.
9. **Re-check the nav's exact item list** after any bulk markup edit, and confirm every asset referenced from a changed `<head>` resolves.

## Output format

1. **`staticwebapp.config.json`** — complete file (routes in order, `globalHeaders`, `mimeTypes`, `responseOverrides`)
2. **CSP plan** — current → target policy, what must be externalised, Report-Only → enforce steps
3. **Page change list** — per page: markup/script/CSS edits, moved-page redirects and asset path fixes
4. **Live verification** — headers on non-HTML assets, hidden files and unknown paths 404, required root files served, redirects, console clean, cache-busting confirmed

## Quality checklist

- [ ] Security headers in `globalHeaders`, present on CSS/JS/image responses
- [ ] Per-asset `Cache-Control` routes precede the `/*` catch-all
- [ ] Internal files return 404 live via directory + exact-match routes (no `/*.md` wildcards)
- [ ] `sitemap.xml`, `robots.txt`, extensionless well-known files, and `.vcf` served with correct `Content-Type`
- [ ] No inline `<script>` blocks (moved to same-origin files, not hashed) or `onclick`-style attributes on a CSP site; new CSP deployed Report-Only first, console clean; looser-policy pages on their own route
- [ ] Reused third-party images/icons copied into the repo and referenced same-origin — not hotlinked under `img-src 'self'`
- [ ] Shared-script DOM lookups null-guarded
- [ ] Relocated pages: 301/302 redirects from old URLs, rewrite for the folder URL, root-absolute asset paths
- [ ] Mobile nav inside `<header>`; stale mobile media rules replaced
- [ ] `?v=` bumped (or content-hash stamped by the generator) on changed JS/CSS and behaviour verified against the live URL
- [ ] No duplicate `/x` and `/x/` routes; specific routes precede wildcards; hub pages beside a folder have explicit rewrites; legacy pages 301 without touching child auth routes
- [ ] Unknown paths return a real 404 (no SPA fallback); required root files checked in the build and live
- [ ] Routing tested on the PR preview or a config-aware local server before merge
- [ ] Outbound attribution tags added only with explicit approval
- [ ] Post-deploy verification used a cache-busting query and `no-cache`, not a bare fetch
- [ ] Bulk edits anchored inside their own block; nav item list verified exactly afterwards
- [ ] New nav anchors carry both selectors so nav-link specificity does not override them
- [ ] Headlines meant to fit one line are measured, with `clamp()` scaled to fit and `text-wrap: balance`
- [ ] `aria-label` contains the visible label text (WCAG 2.5.3)
- [ ] `.mp4` mapped in `mimeTypes`, `aspect-ratio` set, media referenced with `?v=N`
- [ ] Every asset referenced from a changed `<head>` resolves; canonical is a static `<link>`
- [ ] Fixed card sets use explicit breakpoints, not `auto-fit` + `minmax`
- [ ] Phone layout checked by DevTools device emulation or the owner's phone screenshot, not a narrow window or framed render

## Avoid

- Adding security headers to the `/*` route — they only reach HTML responses
- Hiding files with `/*.md`-style wildcards — wildcards match only at the end of a route
- Combining `statusCode` with `rewrite` on a route — config validation rejects it and the deploy fails; that combination lives in `responseOverrides` only
- Adding CSP directives to an `<iframe srcDoc>` — it inherits the parent page's policy; fix the parent's `img-src`
- Hotlinking a cross-origin image on an `img-src 'self'` site — copy the file into the repo and reference it same-origin
- Assuming a `redirect` route forwards the query string — it drops it
- Adding inline scripts or handler attributes to a `script-src 'self'` site (they pass locally and fail live), or hashing inline head scripts into the CSP (every text change breaks the hash) — move them to same-origin files
- Loosening the site-wide CSP for one page (an ad page) — give it its own route and header
- Dropping `'unsafe-inline'` from `style-src` before every inline style is extracted
- Enforcing a new CSP without a Report-Only pass
- Leaving shared-script DOM lookups unguarded — one missing element halts the page's JS
- Keeping relative asset paths when moving a page into a subfolder — they 404
- Assuming nav markup is identical across pages, or placing a mobile menu after `</header>`
- Judging a JS/CSS deploy, or reporting a regression in a shared script, from a normally-cached tab (verify the live URL or hard refresh), or concluding a deploy half-failed from a fetch made seconds after it completed (the edge is still serving the old HTML)
- Running a link-pair regex across a whole page when nav and footer share the same pairs
- Styling a new nav pill, or a new component on a legacy stylesheet, with a bare class and expecting it to win — check the computed style
- Shortening a visible link label without updating its `aria-label`
- Serving self-hosted MP4s without a `mimeTypes` entry, replacing a cached asset without bumping `?v=`, or bumping `?v=` by hand when a generator could stamp a content hash
- Injecting the canonical tag from a script, or leaving a reference to a deleted file in `<head>`
- Taking phone screenshots by shrinking the headless window or framing the page — emulate the device over the DevTools protocol, or ask the owner for a phone screenshot of a deployed URL
- `repeat(auto-fit, minmax(240px, 1fr))` for a fixed set of four cards — it wraps 3 + 1 in a 992 px container
- Listing both `/x` and `/x/` as routes (duplicate route, failed deploy), or a wildcard above the specific route it would swallow
- An SPA navigation fallback that answers unknown paths with 200 and the home page (a soft 404)
- Trusting a plain local static server for routing, or assuming a required root file is live because a sibling file is

## Example usage

> "Our marketing site is live on Azure Static Web Apps. I need to move `/reset-password.html` into `/account/`, add a hamburger menu, tighten the CSP to `script-src 'self'`, and make sure the `docs/` folder and `OPERATIONS.md` in the repo aren't publicly fetchable — without breaking the app's deep links."

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
