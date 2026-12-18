# ZoiQuest Crawl Lab — Test Expectations

This is a deliberately controlled, fictional static website for validating ZoiQuest's HTTP crawler and technical SEO checks.

**Expected hosting base URL:** `https://shreyas0115.github.io/zoiquest-crawl-lab/`

| Test ID | Page | Intentional condition | Expected observation |
|---|---|---|---|
| T01 | `faq.html` | Missing `<title>` | Missing title |
| T02 | `delivery.html` | Missing meta description | Missing description |
| T03 | `about.html`, `duplicate-copy.html` | Same title and substantially identical visible content | Duplicate title/content candidates |
| T04 | `about.html` | Second image has no `alt` attribute | Missing image alt |
| T05 | `index.html` | Link to `missing-seasonal-offer.html` | Broken internal link / 404 |
| T06 | `blog/seasonal-pruning.html` | Link to `products/not-a-real-product.html` | Broken internal link / 404 |
| T07 | `old-workshops.html` | HTML meta-refresh to `events.html` | Meta-refresh redirect pattern; **not an HTTP 301/302** |
| T08 | `returns.html` | Canonical points to `https://example.com/not-this-page` | Canonical points off-site / mismatched canonical |
| T09 | `care-guides.html` | Main page heading is a styled `<div>`, not an `<h1>` | Missing H1 |
| T10 | `events.html` | Two H1 elements | Multiple H1 headings |
| T11 | `privacy.html` | `noindex, nofollow` robots meta | Noindex directive observed |
| T12 | `sitemap.xml` | Sitemap lists site pages | Sitemap discovery and URL extraction |

## Important interpretation notes

- GitHub Pages serves static files. `old-workshops.html` uses a meta refresh because a plain HTML file cannot emit a true HTTP 301/302 response. Do not count this as a server-side redirect-chain test.
- The broken-link targets are intentionally absent and should return GitHub Pages 404 responses.
- `robots.txt` allows all paths so the crawler can reach the noindex test page.
- `privacy.html` is intentionally noindex but remains crawlable. `noindex` is not the same as robots.txt disallow.
- `about.html` and `duplicate-copy.html` are deliberate duplicate-content candidates.
- All pages are fictional. No user data, analytics, tracking, forms or third-party scripts are included.
- Findings should be checked against the actual HTTP responses after publishing. GitHub Pages propagation and 404 handling may affect observed results.
