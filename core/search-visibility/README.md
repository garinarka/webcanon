# Search Visibility and Technical SEO

- Status: Proposed
- Maturity: `in-progress` (baseline principles documented; structured data and platform-specific modules pending)
- Scope: Helping search systems discover, crawl, interpret, and present useful web content
- Last reviewed: 2027-01-02

## 1. Purpose

Search engine optimization (SEO) should help people discover useful content and understand whether a result meets their needs. It does not guarantee indexing, ranking, traffic, or business outcomes. Search engines make independent decisions and can change their systems.

## 2. Content and information quality

- Publish useful, original content for an identifiable audience and purpose.
- Use clear titles, descriptive headings, meaningful link text, and understandable page structure.
- Keep important information available as crawlable text rather than only in images or inaccessible client-side interactions.
- Maintain accurate, useful content and update or retire material when it becomes stale.
- Avoid keyword stuffing, doorway pages, deceptive redirects, and content created primarily to manipulate rankings.
- Do not fabricate expertise, reviews, authorship, or structured-data claims.

## 3. Technical foundations

- Ensure intended public pages can be discovered through crawlable links.
- Use stable, descriptive URLs and consistent canonicalization where duplicate or alternate URLs exist. Treat `rel="canonical"` as a strong hint rather than an absolute directive: conflicting redirects, internal links, or sitemaps may cause a search engine to select a different canonical URL.
- Provide accurate page titles and useful descriptions where appropriate; search engines may rewrite snippets.
- Use robots directives and sitemap files deliberately. A sitemap is a discovery hint, not a guarantee of indexing. `robots.txt` controls **crawling**, not indexing: a disallowed URL may still be indexed if linked elsewhere, and blocking a URL in `robots.txt` prevents crawlers from seeing a `noindex` meta tag or `X-Robots-Tag` header. Use `noindex` on crawlable pages to request exclusion from search results, and use server-side authentication and authorization (not `robots.txt` or `noindex`) for access control.
- Handle redirects, not-found responses, and status codes consistently.
- Make mobile and responsive content equivalent in substance to desktop content.
- Use structured data only when it accurately represents visible page content and follows the relevant search engine policies. Valid structured data establishes eligibility for supported search features, not a guarantee that rich results will appear.
- Consider localization, language targeting, and alternate representations where relevant.

## 4. Search-specific claims

Do not promise first-page ranking, guaranteed indexing, or a fixed traffic uplift. Do not present one search engine's guidance as a universal web standard. Search policies and features are vendor-specific and can change; check current official documentation for the target search engine.

## 5. Verification

Inspect crawl access, rendered content, status codes, canonical URLs, internal linking, sitemap and robots behavior, structured-data validity, and mobile rendering. Search Console and crawler reports are evidence for their stated scope, not proof that every URL is indexed or will rank.

## 6. References

- [SRC-GOOGLE-SEO-STARTER](../../sources/registry.md#src-google-seo-starter)
- [SRC-WHATWG-HTML](../../sources/registry.md#src-whatwg-html)
- [Core responsive design](../responsive-design/README.md)
