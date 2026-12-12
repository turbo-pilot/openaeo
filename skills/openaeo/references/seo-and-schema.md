# Technical SEO and schema foundations

Strong traditional SEO is the foundation for Google AI Overviews, AI Mode, and web-grounded AI search. Fix issues in this priority order:

1. **Crawlability & indexation** (can engines find and index the page?)
2. **Technical foundations** (HTTPS, Core Web Vitals, mobile, clean URLs)
3. **On-page optimization** (titles, meta descriptions, heading hierarchy, internal links)
4. **Structured data** (accurate JSON-LD matching visible content)
5. **Rankings push** (moving positions 8–20 onto page 1)

## Technical SEO checklist

- **Crawlability & indexation:** Confirm key pages are indexed in Google Search Console and Bing Webmaster Tools (`site:domain.com` as a quick spot check). Eliminate accidental `noindex`, redirect chains/loops, soft 404s, and canonical mismatches (HTTP vs. HTTPS, `www` vs. non-`www`, trailing slashes).
- **Core Web Vitals & speed:** Target `LCP < 2.5s`, `INP < 200ms`, `CLS < 0.1` (check PageSpeed Insights and GSC). Sub-2s load times also matter for Bing/Copilot.
- **HTTPS & mobile:** Full HTTPS with valid cert, no mixed content, responsive layout with identical primary content on mobile and desktop.
- **URL structure:** Lowercase, hyphen-separated, descriptive paths without session IDs or date clutter (`/blog/post-title`).

## On-page SEO checklist

`site_check.py --crawl N` flags missing or duplicate `<title>` tags, missing meta descriptions, and missing or multiple `<h1>` tags. Also verify:

- **Title tags:** Unique per page, primary query near the front, ~50–60 characters, aligned with the `<h1>`. Watch for Google title rewrites caused by keyword stuffing, boilerplate repetition, or titles that contradict the `<h1>`.
- **Meta descriptions:** Unique, ~150–160 characters, clear value proposition.
- **Heading hierarchy:** Exactly one `<h1>` per page, logical `H1 → H2 → H3` nesting, headings phrased to match buyer questions.
- **Internal linking:** Key commercial and answer pages within 3 clicks of the homepage, descriptive anchor text, zero orphan pages, and hub-and-spoke links between pillar guides and supporting pages.
- **Rankings push (fastest organic win):** In Search Console, filter for commercial queries ranking in positions 8–20 with high impressions. Compare your page against the top 3 results for missing sub-topics, fresher data, clearer headings, and internal links from your strongest pages.

## International & hreflang sanity checks

If the site serves multiple languages or regions (`site_check.py` reports detected `hreflang` values):

- Every locale page must **self-canonical** (never cross-locale canonical French to English — it suppresses the non-canonical locale).
- Every `hreflang` set must be **self-referencing** and **reciprocal** (A points to B and B points to A), using valid ISO 639-1 + optional ISO 3166-1 Alpha-2 codes (`en-GB`, never `en-UK`), plus `x-default` for a fallback.
- Every target URL must return `200`, be indexable, and match its canonical URL.
- Translate **all** visible content (title, headings, body), not just navigation chrome. Avoid IP/Accept-Language auto-redirects that hide locales from Googlebot.

## Schema markup (JSON-LD)

### Detection caveat (important)

Static HTML fetchers (`site_check.py`, `curl`, `web_fetch`) **cannot see JSON-LD injected by client-side JavaScript** (common in SPAs and some CMS plugins). Never report "no schema found" from a static fetch alone — verify in a rendered browser (`document.querySelectorAll('script[type="application/ld+json"]')`) or Google's [Rich Results Test](https://search.google.com/test/rich-results).

### Google rich-result eligibility vs. semantic value

Schema.org validity does not guarantee a Google rich result. Check Google's [supported structured data gallery](https://developers.google.com/search/docs/appearance/structured-data/search-gallery) before promising a SERP appearance:

- **FAQPage:** Google stopped showing FAQ rich results on **May 7, 2026** (including the earlier gov/health exception). Keep `FAQPage` only as optional semantic markup for visible Q&A (Perplexity and other parsers still read it), not for Google rich results.
- **HowTo:** Retired by Google in September 2023.
- **WebSite / SearchAction (sitelinks search box):** Retired by Google in November 2024 (`WebSite` still supports site names).
- **AI Overviews note:** Google states structured data is not required for AI Overviews, but recommends it for overall SEO. Never mark up content that is hidden from visible HTML.

### Core JSON-LD types and `@graph` pattern

Combine multiple types on a page inside one `@graph` block:

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "Organization",
      "name": "Example Corp",
      "url": "https://example.com",
      "logo": "https://example.com/logo.png",
      "sameAs": [
        "https://www.linkedin.com/company/example",
        "https://github.com/example"
      ]
    },
    {
      "@type": "SoftwareApplication",
      "name": "Example App",
      "applicationCategory": "BusinessApplication",
      "operatingSystem": "Web",
      "offers": {
        "@type": "Offer",
        "price": "49",
        "priceCurrency": "USD"
      }
    }
  ]
}
```

Priority types by page:
- **Homepage / About:** `Organization` (`name`, `url`, `logo`, `sameAs`) + `WebSite`.
- **Product / SaaS:** `SoftwareApplication` or `Product` with `Offer` (`price`, `priceCurrency`, `availability`).
- **Blog / Guides:** `Article` or `BlogPosting` (`headline`, `author`, `datePublished`, `dateModified`).
- **Site navigation:** `BreadcrumbList` mirroring URL hierarchy.
- **About and team pages:** `Person` per named owner or expert, linked to the business (template below).

### Person and LocalBusiness for About and team pages

Mark up each named owner or expert on the About or team page as a `Person` linked to the business ([ChrisSimpson on X, 2026-12-10](https://x.com/ChrisSimpson/status/2131092080503980401)). Use the most specific `LocalBusiness` subtype that fits (`ProfessionalService`, `LegalService`, `Dentist`, and so on). The names below are invented, and the Wikipedia and Wikidata entities are real.

```json
{
  "@context": "https://schema.org",
  "@graph": [
    {
      "@type": "ProfessionalService",
      "@id": "https://example.com/#business",
      "name": "Example Studio Architects",
      "url": "https://example.com",
      "image": "https://example.com/studio.jpg",
      "telephone": "+1-604-555-0100",
      "address": {
        "@type": "PostalAddress",
        "streetAddress": "100 Example St",
        "addressLocality": "Vancouver",
        "addressRegion": "BC",
        "postalCode": "V6K 0A1",
        "addressCountry": "CA"
      },
      "sameAs": ["https://www.linkedin.com/company/example-studio-architects"]
    },
    {
      "@type": "Person",
      "@id": "https://example.com/about/#jane-doe",
      "name": "Jane Doe",
      "jobTitle": "Principal Architect",
      "worksFor": { "@id": "https://example.com/#business" },
      "image": "https://example.com/team/jane-doe.jpg",
      "alumniOf": {
        "@type": "CollegeOrUniversity",
        "name": "University of British Columbia",
        "sameAs": ["https://en.wikipedia.org/wiki/University_of_British_Columbia", "https://www.wikidata.org/wiki/Q391028"]
      },
      "memberOf": {
        "@type": "Organization",
        "name": "Architectural Institute of British Columbia",
        "url": "https://aibc.ca"
      },
      "sameAs": ["https://www.linkedin.com/in/jane-doe-example"],
      "knowsAbout": [
        { "@type": "Thing", "name": "Passive house", "sameAs": ["https://en.wikipedia.org/wiki/Passive_house", "https://www.wikidata.org/wiki/Q464221"] },
        { "@type": "Thing", "name": "Sustainable architecture", "sameAs": ["https://en.wikipedia.org/wiki/Sustainable_architecture", "https://www.wikidata.org/wiki/Q185035"] }
      ]
    }
  ]
}
```

- Every value must match what the page shows: the name, job title, photo, school, memberships and topics. Don't mark up a credential the page doesn't state.
- Link `worksFor` to the business by its `@id`, so engines read one graph, not two loose entities.
- Point `alumniOf`, `knowsAbout` and `sameAs` at stable entity pages: Wikipedia, Wikidata and the person's own profiles. Use real photos, not AI-generated ones.

Validate all markup with both [Schema.org Validator](https://validator.schema.org/) and Google's [Rich Results Test](https://search.google.com/test/rich-results).
