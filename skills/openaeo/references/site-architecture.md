# Site architecture, URLs, and internal linking

Use this reference when planning a new site, restructuring an existing one, auditing internal links, or planning a URL migration.

## Page hierarchy and depth

- **3-click rule:** Every commercially important page (product, pricing, top comparisons, key docs) should be reachable within 3 clicks of the homepage.
- **Stay as flat as clean navigation allows:**
  - Flat (2 levels): small sites and portfolios.
  - Moderate (3 levels): most SaaS and content sites.
  - Deep (4+ levels): large e-commerce or extensive documentation.
- **Header navigation:** 4–7 primary items max, ordered by priority, logo linking to `/`, primary CTA rightmost. Limit mega-menus to 3–4 columns.
- **Breadcrumbs:** Mirror the URL hierarchy (`Home > Features > Analytics`) and pair with `BreadcrumbList` JSON-LD (see `references/seo-and-schema.md`).

## URL structure rules

1. **Human-readable slugs:** `/features/analytics`, not `/f/a123` or `/product/12345`.
2. **Lowercase, hyphen-separated:** `/blog/seo-guide`, never underscores or mixed case (redirect `/About` → `/about`).
3. **Reflect hierarchy consistently:** Do not mix `/features/analytics` and `/product/automation`.
4. **Enforce one trailing-slash policy** across URLs, canonicals, internal links, and sitemaps.
5. **Avoid date clutter and query parameters for content:** `/blog/post-title` instead of `/blog/2026/01/15/post-title` or `/blog?id=123`.
6. **Common patterns:** `/features/{name}`, `/pricing`, `/blog/{slug}`, `/customers/{slug}`, `/docs/{section}/{page}`, `/compare/{competitor}` (or `/vs/{competitor}`), `/integrations/{name}`, `/templates/{slug}`.

## Internal linking strategy

- **Zero orphan pages:** Every indexable page must have at least one inbound internal link.
- **Descriptive anchor text:** Use specific phrases ("our SAML SSO guide"), never "click here" or "read more."
- **Hub-and-spoke model:** Pillar/hub pages link to all supporting spokes; spokes link back to the hub and to related spokes.
- **Cross-section links:** Connect blog guides to product pages, feature pages to customer case studies, and comparison pages to pricing.
- **Point authority where it matters:** Your homepage, pricing page, and top commercial pages should have the most internal inbound links.

## Migrations and URL changes

- **301 redirect every changed URL** directly to its closest live equivalent (no redirect chains or loops, and never bulk-redirect everything to the homepage).
- **Preserve high-value URLs** that already earn backlinks or AI citations (`aeo/results.json`).
- **Update internal links, canonicals, hreflang, and XML sitemaps** to the new URLs on launch day so crawlers don't waste hops on redirects.
