# Example Output

*This output was generated using the Website SEO and Indexing skill applied to the example input in `example-input.md`.*

---

## Head additions

**`index.html`** — add to `<head>` after the existing meta tags:
```html
<link rel="canonical" href="https://www.powrdata.com.au/" />
```

**`ai-agent-skills.html`** — add to `<head>` after the existing meta tags:
```html
<link rel="canonical" href="https://www.powrdata.com.au/ai-agent-skills" />
```

**`index.html`**: add one JSON-LD block with `Organization` (logo, legalName, sameAs, email `contactPoint`, locality-only `address`, `areaServed`) and `WebSite` in a single `@graph` (template: *Structured data* in `reference.md`). Both pages sit at the top level, so no `BreadcrumbList` is needed yet.

---

## `sitemap.xml`

Place at the site root (`/sitemap.xml`):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://www.powrdata.com.au/</loc>
    <lastmod>2026-05-15</lastmod>
  </url>
  <url>
    <loc>https://www.powrdata.com.au/ai-agent-skills</loc>
    <lastmod>2026-05-15</lastmod>
  </url>
</urlset>
```

Only `lastmod` is kept: Google ignores `priority` and `changefreq`.

---

## `robots.txt`

Place at the site root (`/robots.txt`):

```
User-agent: *
Allow: /

Sitemap: https://www.powrdata.com.au/sitemap.xml
```

---

## `staticwebapp.config.json` changes required

The Azure SWA SPA fallback would intercept `sitemap.xml` requests without an explicit route. Add the following to `staticwebapp.config.json`:

```json
{
  "routes": [
    {
      "route": "/sitemap.xml",
      "headers": { "Content-Type": "application/xml" }
    }
  ],
  "mimeTypes": {
    ".xml": "application/xml"
  }
}
```

---

## Per-page meta tag review

| Page | Title | Description | Issues |
|---|---|---|---|
| Homepage | `POWR Data \| Data engineering, architecture and analytics advisory` | 65 chars. Present. | Over 60 chars and brand-first: rewrite keyword-first with the brand last, e.g. `Data Engineering and Analytics Advisory \| POWR Data` |
| AI Agent Skills | `AI Agent Skills for Data Engineering \| PowerData` | 48 chars. Present. | Good length, keyword-first; check the brand name matches the homepage |
| Homepage | *(description)* `POWR Data provides principal-led data engineering...` | 120 chars. Present. | Below 140: extend to 140–160 chars |
| AI Agent Skills | *(description)* `Reusable AI agent skills and lightweight delivery...` | 107 chars. Present. | Below 140: extend to 140–160 chars |

Both pages have unique titles and descriptions and one `h1` each. Fix the homepage title, align the brand name, and lengthen both descriptions; keep each title consistent with its page's `h1`.

---

## Google Search Console setup

### 1. Create a Domain property

1. Go to [Google Search Console](https://search.google.com/search-console)
2. Click **Add property**
3. Choose **Domain** (not URL prefix)
4. Enter: `powrdata.com.au` (no protocol, no www)
5. Google will show a DNS TXT record to add — copy the value (format: `google-site-verification=<token>`)

### 2. Add DNS TXT record at VentraIP

1. Log in to VentraIP → **Domains** → `powrdata.com.au` → **Manage DNS**
2. Add a new TXT record:
   - **Host/Name:** `@`
   - **Value:** `google-site-verification=<token from GSC>`
   - **TTL:** 3600
3. Save

### 3. Verify in GSC

1. Return to Google Search Console
2. Click **Verify**
3. Allow up to 24–48 hours for DNS propagation if verification fails immediately

### 4. Submit the sitemap

1. In GSC, go to **Sitemaps** (left sidebar)
2. Enter `sitemap.xml` in the input field
3. Click **Submit**
4. Status should change to **Success** within 24–72 hours

### 5. Inspect key URLs

After 24 hours, use the **URL Inspection** tool:
- Enter `https://www.powrdata.com.au/` → should show as indexed or indexable
- Enter `https://www.powrdata.com.au/ai-agent-skills` → same check
- Confirm Google reports the canonical URL matches what is in the `<link rel="canonical">` tag
- Press **Request Indexing** for both URLs (well inside the ~10 per day quota). If they later show "Crawled – currently not indexed", that is normal for a new domain: recheck the Pages report after about a week rather than changing the pages

### 6. Add IndexNow for Bing

Commit `/<key>.txt` at the site root, add a non-fatal post-deploy step that POSTs both sitemap URLs to `https://api.indexnow.org/indexnow` (expect 202), and import the site into Bing Webmaster Tools from Search Console.

---

## Verification checklist

- [ ] `<link rel="canonical">` present in `<head>` on both pages
- [ ] `https://www.powrdata.com.au/sitemap.xml` returns `Content-Type: application/xml`
- [ ] `https://www.powrdata.com.au/robots.txt` returns `Content-Type: text/plain` and contains `Sitemap:` directive
- [ ] Google Search Console Domain property created for `powrdata.com.au`
- [ ] DNS TXT verification record added at VentraIP
- [ ] GSC property verified
- [ ] Sitemap submitted and showing Success in GSC
- [ ] URL Inspection confirms both pages are crawlable
