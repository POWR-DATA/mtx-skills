---
name: website-seo-and-indexing
description: Prepare a static website for search engine indexing, covering canonical tags, sitemap, robots.txt, structured data, Google Search Console and IndexNow submission, and a service-area Google Business Profile
author: PowerData
version: 1.10.0
license: MIT
---

# Website SEO and Indexing

## Purpose

Prepare a static website for search engine discovery and indexing by implementing the core technical SEO requirements — canonical URLs, sitemap, robots.txt, meta tags, structured data, and Google Search Console verification — so that pages are crawled correctly and appear in search results. Also covers IndexNow submission for Bing and a Google Business Profile for a service-area business.

## When to use

Use this skill when launching a new website or auditing an existing one for indexing gaps. Apply it after the site is live and accessible via HTTPS on its primary domain.

This skill covers the technical SEO layer. It does not cover content strategy, keyword research, backlink building, or paid search.

## Inputs expected

Provide as many of the following as available. Partial inputs are acceptable — the AI should identify gaps and ask structured follow-up questions only where needed.

- Primary domain (e.g. `https://www.example.com`) — this is the canonical base URL
- List of pages and their URLs
- Hosting platform (affects how `sitemap.xml`, `robots.txt`, and static files are served)
- Whether Google Search Console access is available
- Whether a DNS TXT record can be added to the domain (required for Domain property verification in GSC)
- Any existing `sitemap.xml`, `robots.txt`, or `<meta>` tags in place

## Guiding principles

- The canonical URL should be the `www` version of the domain. Canonical tags must match the domain that actually serves the page — if the site redirects apex to www, the canonical must use `www`.
- Every page needs a `<link rel="canonical">` tag. Even on a single-page site, it prevents duplicate content signals if the page is ever accessible at multiple URLs (apex and www, http and https).
- `sitemap.xml` must be a real static file, not served via a CMS or framework route that could return HTML. Verify it returns `Content-Type: application/xml`. On Azure SWA, this requires an explicit route in `staticwebapp.config.json`.
- `robots.txt` must be a static file at the root. Do not route it through a SPA fallback. The `Sitemap:` directive in `robots.txt` should reference the full absolute URL.
- Use a **Domain property** in Google Search Console, not a URL-prefix property. A Domain property tracks all variants (http, https, www, apex) in a single view and requires a DNS TXT verification record.
- Submit the sitemap in GSC after verification, and use the URL Inspection tool to check individual pages after submission. In a Domain property, enter the full sitemap URL (`https://www.<domain>/sitemap.xml`) to submit or resubmit: typing just `sitemap.xml` returns "Invalid sitemap address", because a Domain property has no URL prefix to resolve it against. Resubmitting updates the existing row, and the discovered-page count catches up within a day. "Invalid sitemap address" with the full URL means you are inside the wrong property (check the property selector top-left) — a sitemap can only be submitted inside a property that covers its host, so create or switch to the Domain property for that domain first.
- Domain-property verification is **per Google account** and anchored to DNS, so ownership survives account changes and a second account simply publishes its own TXT token alongside the first. Expect Google's own check to lag behind public DNS. See *Search Console ownership and verification* in [`reference.md`](reference.md).
- `lastmod` dates in `sitemap.xml` should reflect actual content changes. Do not set future dates. Google ignores sitemap `priority` and `changefreq`, so keep only an accurate `lastmod`.
- Avoid duplicate indexing by ensuring the non-canonical URL (apex, http) redirects to the canonical before Google crawls it. On Azure SWA, the apex → www redirect is automatic but takes 20–30 minutes to activate after domain validation.
- GSC shows a robots.txt entry for every URL variant it has crawled. Only the canonical (HTTPS www) needs to return a valid response. A 404 on the HTTP non-www variant is harmless if the HTTPS www version shows "Fetched".
- A GSC duplicate is usually internal links, not a missing canonical: audit the existing tag first, fix the `.html` links as well as the redirect, and check every page for the same pattern once you find one. See *Diagnosing a GSC duplicate* in `reference.md`.
- OG image must use a solid background and be exactly 1200×630px and under 600KB. Transparent PNGs appear invisible or broken on social share cards — platforms render cards on varying backgrounds. WhatsApp in particular rejects oversized or transparent images. This failure only surfaces when a URL is actually shared, not during local testing. LinkedIn caches the og:image it first scraped, so after changing a page's social image, run the URL through LinkedIn Post Inspector to force a re-scrape before anyone shares it. Keep the `<title>` and og:title keyword-rich (still naming the key search term) even when the on-page h1 is shortened for design, since they serve different readers.
- `width` and `height` attributes on `<img>` elements serve aspect ratio reservation for CLS prevention, not display sizing. The browser uses them to pre-allocate space before the image loads. The ratio matters; exact pixel values do not need to match CSS dimensions.
- **One `h1` per page.** Audit every page for multiple h1s: a hero carousel that uses an h1 per slide is a common culprit, so demote the slides after the first to h2 with a shared class that keeps the styling. Write titles keyword-first with the brand last, at most 60 characters and consistent with the h1, and descriptions of 140 to 160 characters.
- **Structured data:** use `Organization` (logo, legalName, sameAs, email `contactPoint`, locality-only `address`, `areaServed`) plus `WebSite` in one `@graph` on the homepage, and `BreadcrumbList` with matching visible breadcrumbs on nested pages. Do not use `ProfessionalService` (deprecated on schema.org), the sitelinks search box (retired Nov 2024) or expect FAQ rich results (gone May 2026). See *Structured data* in `reference.md`.
- **Articles:** publish `BlogPosting` JSON-LD with `datePublished`/`dateModified` (ISO with timezone), an author `Person` carrying `url` and `jobTitle`, `isPartOf` a `CreativeWorkSeries` for a series, and an `image` array holding both the 16:9 hero and the 1.91:1 social image, plus matching `article:published_time`/`article:author`/`article:tag` Open Graph tags. Validate with the Rich Results Test (expect Article and Breadcrumbs) before announcing. Never publish a provisional date from a draft: add the real date only at sign-off. See *Article structured data* in `reference.md`.
- **Multi-part series:** publish every part at its final URL from day one — the live part plus coming-soon pages with their own title, description, a prominent "not published yet" notice and links to the live part. When a part is written, replace its page in place at the same URL and flip its series card from "Coming soon" to "Read", so links and indexing carry over.
- In the Page indexing report, apex/http/non-canonical variants listed as "not indexed" ("Page with redirect", "Alternative page with proper canonical tag", "Duplicate without user-selected canonical") are canonicalisation working, not defects; the number to watch is indexed pages matching the sitemap. Do not press "Validate fix" on them — nothing is broken, and the recrawl just returns a "Failed" badge on a correct state. Variants keep stale classifications from their last-crawled date until Google recrawls, so a URL that 301s today may still display its old reason. Tagged links from your own sites (`?ref=<source>` or `utm_` parameters pointing at a sister product) make Search Console on the target site email "Alternative page with proper canonical tag": that is the canonical working, so check the listed URLs only carry tags or www/http variants, and do not press Validate fix.
- "Discovered – currently not indexed" in Search Console is not a technical error — it means Google knows the page exists but has not yet crawled it. The fix is URL Inspection → Request Indexing, not Validate Fix. Validate Fix is only for confirmed code changes that resolved a prior error.
- **Request Indexing is capped at about 10 requests per day per property**: the 11th request of the day returned a quota error. For a new site with more pages than that, request the priority pages on day 1 and the rest on following days, and track which pages were requested on which day. "Crawled – currently not indexed" on a brand-new domain is normal while Google builds trust in it, not a technical defect; recheck the Pages report about a week after requesting indexing rather than changing the pages.
- Indexing API credentials depend on the property type: a **Domain** property rejects service-account emails ("email not found"), so use OAuth Desktop credentials, or add a URL-prefix property alongside it and make the service account an Owner there. Whichever route, the credential files (`oauth-client.json`, `token.json`, or the SA key) grant write access to the property and must be gitignored. See *Indexing API credentials* in [`reference.md`](reference.md).
- For a folder that mixes public landing pages with noindex auth/utility pages, do not blanket-noindex the folder. Apply `X-Robots-Tag: noindex` per auth route only, and keep `robots.txt` crawlable (do not `Disallow` the path) — Google must be able to fetch the page to read the noindex directive. Likewise, when a path such as an admin page rewrites to the shared SPA shell, do not put a robots noindex meta tag in that shell, because the home page is served from the same HTML and would be noindexed too; send the `X-Robots-Tag: noindex` header on that route instead.
- Automate indexing on deploy with a post-deploy CI job that submits every `sitemap.xml` URL to the Google Indexing API using a service-account key (stored as a secret), making the sitemap the single source of truth for what gets submitted. Guard the job to no-op when the secret is absent so it never blocks a deploy, and never fail the build on per-URL errors. See *Post-deploy Indexing API CI job* in [`reference.md`](reference.md). The Indexing API officially supports only JobPosting and BroadcastEvent pages, and a job without its secret skips silently: after deploying new pages, confirm the job actually submitted, and otherwise use URL Inspection to Request indexing for each new URL and resubmit the sitemap.
- A service account needs **Owner** on the property (Full/Restricted do not work) and the Web Search Indexing API enabled **in the project that owns the service account** — calls are attributed to the SA's project, so enabling it elsewhere silently fails. Load the key with `gh secret set NAME < key.json` and extract only `client_email` for the owner step. See *reference.md*.
- **Add IndexNow for Bing and Copilot:** commit a `<key>.txt` file containing the key at the site root, and add a non-fatal post-deploy CI step that POSTs every sitemap `<loc>` to `https://api.indexnow.org/indexnow` (a healthy submission returns 202). Bing Webmaster Tools can import a site straight from Search Console, so it needs no separate verification. See *IndexNow* in `reference.md`.
- **Google Business Profile** for a consultancy with no customer premises: set it up as a service-area business, keep the phone off the public profile, skip the Ads credit, and supply flattened JPGs that survive a 4:3 crop. See *Google Business Profile* in `reference.md`.
- Keeping an ad loader off some pages of a single-page app takes two parts: leave the loader script out of those pages' static HTML, and on client-side navigation remove the auto-ad nodes and hide any that the already-loaded script adds back. Verify by counting the loader script in the built HTML of each page type, and keep any account verification meta tag on every page.
- `noindex` never makes a page private — anyone with the URL can read it. It only keeps a binding public document such as the terms out of search results.
- An unlisted public page needs **three** separate exclusions: a `noindex` robots meta tag, omission from the sitemap and navigation, and removal from any automated indexing-submission script's route list. Missing the third submits the page to search engines despite the noindex.
- Making an unlisted page discoverable means undoing all of them: remove `noindex` from **both** the route's `X-Robots-Tag` header and the page's `<meta name="robots">` (both are commonly in force), add it to the sitemap, and link it from the navigation or footer.

## Process

1. **Confirm the canonical base URL** — primary domain, protocol, and the www/apex decision. Everything else derives from it.
2. **Audit existing pages** — canonical tag, `<title>`, `<meta name="description">`, OG tags, the number of `h1`s, and any `.html` URL variants. Titles are invisible in browser UI, so brand-name inconsistencies survive indefinitely without a deliberate pass.
3. **Audit internal links for `.html` references** — Googlebot follows links before it meets redirects, so a nav pointing at `index.html` recreates the duplicate whatever the redirect does.
4. **Add or verify canonical tags** on every page, absolute and pointing at the canonical host.
5. **Write `sitemap.xml` and `robots.txt`** as real static files at the root, with the `Sitemap:` directive absolute and only `lastmod` per URL. See *Sitemap and robots.txt* in [`reference.md`](reference.md).
6. **Verify static file serving** — `sitemap.xml` as `application/xml`, `robots.txt` as `text/plain`; on Azure SWA that needs an explicit route and MIME registration.
7. **Check per-page meta tags and structured data** — unique keyword-first title (at most 60 chars, brand last, consistent with the h1) and description (140–160 chars) on every page; `Organization` + `WebSite` JSON-LD on the homepage, `BreadcrumbList` on nested pages; `BlogPosting` on articles, validated in the Rich Results Test.
8. **Add a favicon** at the root and link it from every `<head>`.
9. **Set up Google Search Console** — Domain property, DNS TXT verification confirmed via DoH before pressing Verify, and a second owner account with its own token. See *Search Console ownership and verification* in `reference.md`.
10. **Submit the sitemap** and allow 24–72 hours for the initial crawl; add IndexNow and import the site into Bing Webmaster Tools from Search Console.
11. **Inspect URLs** — confirm Google renders the page and reports the canonical you intended; Request Indexing for priority pages within the ~10-per-day quota and log which pages went on which day.
12. **Set up a Google Business Profile** if the business wants local presence, as a service-area business where there are no customer premises.

## Output format

The AI should produce:

1. **Head additions** — the exact `<link rel="canonical">` line for each page, and the JSON-LD block for the homepage, nested pages and any articles
2. **`sitemap.xml`** — complete file content with all pages, `lastmod` only
3. **`robots.txt`** — complete file content
4. **`staticwebapp.config.json` changes** (if applicable) — explicit sitemap route and MIME type
5. **Per-page meta tag review** — flag any missing or duplicate titles/descriptions and pages with more than one `h1`
6. **Google Search Console setup steps** — step-by-step for Domain property creation, TXT verification, and sitemap submission
7. **Verification checklist** — what to check and how after setup

## Quality checklist

- [ ] Every HTML page has `<link rel="canonical">` in `<head>`
- [ ] Canonical URLs use the primary domain (www, https) consistently
- [ ] `sitemap.xml` exists at `/sitemap.xml`, returns `Content-Type: application/xml`, and carries an accurate `lastmod` (no `priority`/`changefreq`)
- [ ] `robots.txt` exists at `/robots.txt` with `Sitemap:` directive
- [ ] Every page has a unique `<title>` and `<meta name="description">`
- [ ] Favicon is present and linked on every page
- [ ] Google Search Console Domain property created and verified — by the business account too (second TXT token), and it is Owner on every company property
- [ ] Sitemap submitted in GSC
- [ ] URL Inspection confirms Google can render the homepage
- [ ] Apex and http URLs redirect to the canonical (www, https) before indexing
- [ ] Internal links do not reference `.html` URLs where redirects exist for those paths
- [ ] OG image uses a solid background — no transparency, exactly 1200×630px, under 600KB
- [ ] All `<title>` tags are unique, keyword-first with the correct brand name last (at most 60 chars), including secondary pages; one `h1` per page
- [ ] Homepage has `Organization` + `WebSite` in one `@graph`; nested pages have `BreadcrumbList` matching visible breadcrumbs; no deprecated types
- [ ] Articles carry `BlogPosting` JSON-LD (real dates, author `url`/`jobTitle`, both images) and pass the Rich Results Test; a changed social image is re-scraped in LinkedIn Post Inspector
- [ ] "Discovered – currently not indexed" pages actioned via URL Inspection → Request Indexing, not Validate Fix; requests spread across days within the ~10/day quota and logged
- [ ] IndexNow key file at the root and a non-fatal post-deploy submission returning 202
- [ ] Unlisted pages excluded three ways: `noindex`, out of sitemap/nav, and out of the indexing script's route list
- [ ] A page being made discoverable has `noindex` removed from the `X-Robots-Tag` header *and* the meta tag
- [ ] If using the Indexing API manually: OAuth credentials with `oauth-client.json` and `token.json` gitignored
- [ ] If automating via CI: service account added as **Owner** of the Search Console property, Web Search Indexing API enabled in the SA's own GCP project, key stored as a secret via `gh secret set`
- [ ] Post-deploy index job no-ops when the secret is absent and never fails the build on per-URL errors; after new pages, confirm it actually submitted
- [ ] Mixed public/auth folders and SPA-shell routes use per-route `X-Robots-Tag: noindex`, not a blanket folder rule or a shell meta tag, with `robots.txt` left crawlable

## Avoid

- Do not use the URL-prefix property in GSC unless the DNS TXT record approach is not available — it only covers a single protocol/subdomain variant
- Do not set `lastmod` to future dates or generic dates that don't reflect real content changes, or spend effort on `priority`/`changefreq`, which Google ignores
- Do not omit canonical tags on any public page, even a simple landing page — duplicate content signals accumulate across http/https and www/apex variants
- Do not serve `sitemap.xml` through a SPA fallback — verify the actual `Content-Type` header in a browser dev tools network tab
- Do not add `Disallow: /` to `robots.txt` while testing and forget to remove it before launch — this blocks all crawlers
- Do not assume GSC verification via DNS is instant — confirm the TXT via DoH, then allow Google's own check to lag (~1 h seen), up to 24–48 hours
- Do not type just `sitemap.xml` in a Domain property — enter the full URL; if the full URL is still "Invalid sitemap address", you are in the wrong property, so switch to the Domain property that covers the host
- Do not leave Search Console ownership hanging on a single personal account's verification — verify the business account with its own TXT token
- Do not add a canonical tag without first checking whether one already exists and is correct — if it is, the redirect and internal links are the more likely cause of any GSC duplicate signal
- Do not treat a 301 redirect on `/index.html → /` as a complete fix — internal links pointing to `index.html` must also be updated, or Googlebot will still follow them to the duplicate URL
- Do not stop at the first `.html` duplicate found — check all pages, as the pattern typically exists across the whole site
- Do not assume `<title>` tags are correct — they are invisible in browser UI and brand name inconsistencies on secondary pages can persist indefinitely without a deliberate audit pass
- Do not add a service account to Search Console with Full/Restricted permissions and expect the Indexing API to work — it must be an **Owner** of the property; on a Domain property a non-Owner SA is rejected with "email not found", so use OAuth Desktop credentials, a URL-prefix property, or add the SA as Owner
- Do not `cat` or commit the service-account key, `oauth-client.json` or `token.json` — load the key with `gh secret set NAME < key.json` and extract only `client_email` for the owner step; the OAuth files grant write access to your Search Console property
- Do not blanket-`noindex` a folder that mixes public and auth pages, and do not `Disallow` it in robots.txt — apply `X-Robots-Tag: noindex` per route and keep the path crawlable so Google can read the directive
- Do not use `ProfessionalService`, the sitelinks search box markup, or FAQ markup in the hope of rich results
- Do not publish a provisional `datePublished` carried over from a draft — add the real date only at sign-off
- Do not leave an unlisted page in the indexing script's route list, or remove only one of the two `noindex` mechanisms when publishing it

## Example usage

> My site is live at `https://www.powrdata.com.au` — it has a homepage and one other page (`/ai-agent-skills`). Both are plain HTML files. I want to get the site indexed in Google. What do I need to add or change, and how do I set up Google Search Console?

---

_Source: This skill is sourced from the [Matrix Skills](https://github.com/POWR-DATA/mtx-skills) library. Learn more at the [AI Agent Skills Library](https://powrdata.com.au/ai-agent-skills)._
