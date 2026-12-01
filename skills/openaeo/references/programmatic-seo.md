# Programmatic SEO (pSEO)

Use this reference when designing or auditing templated SEO/AEO page sets at scale (integrations, comparisons, personas, templates, directories, locations).

## Core principles

1. **Unique value per page:** Never just swap variables in an identical template. Every page must contain data, insights, or utility specific to that page — otherwise it risks Google's scaled content abuse policy and AI retrieval demotion.
2. **Data defensibility hierarchy (strongest first):**
   1. Proprietary (you created or measured it)
   2. Product-derived (from your platform/product)
   3. User-generated (community)
   4. Licensed (exclusive access)
   5. Public (anyone can scrape — weakest)
3. **Subfolders over subdomains:** Serve pSEO sets on a subfolder (`example.com/integrations/slack`) so they inherit the main site's internal links and structure rather than starting cold on a subdomain.
4. **Quality over quantity:** 100 genuinely useful pages beat 10,000 thin ones.

## The 12 playbooks

| Playbook | Pattern | Example |
|---|---|---|
| Templates | `[Type] template` | `resume template` |
| Curation | `best [category]` | `best website builders` |
| Conversions | `[X] to [Y]` | `$10 USD to GBP` |
| Comparisons | `[X] vs [Y]` | `webflow vs wordpress` |
| Examples | `[type] examples` | `landing page examples` |
| Locations | `[service] in [location]` | `dentists in austin` |
| Personas | `[product] for [audience]` | `crm for real estate` |
| Integrations | `[product A] [product B] integration` | `slack asana integration` |
| Glossary | `what is [term]` | `what is pSEO` |
| Translations | Localized multi-language pages | Localized docs/guides |
| Directory | `[category] tools` | `ai copywriting tools` |
| Profiles | `[entity name]` | `stripe ceo` |

You can layer playbooks where real demand and data exist (e.g., integrations + persona).

## Architecture and indexation

- **Hub-and-spoke internal linking:** Link every spoke page back to its category hub, link from the hub to spokes, and cross-link related spokes. Zero orphan pages.
- **Server-rendered HTML:** Pages must render full text without client-side JS (`AR-READ-01`).
- **Conditional sections:** Branch template sections on underlying data so pages with different attributes actually read differently.
- **Indexation discipline:** Split XML sitemaps by page type; `noindex` or omit very thin variations with no search demand rather than bloating crawl budget.

## Pre-launch QA checklist

- [ ] Each page provides unique, verifiable value (not just swapped nouns)
- [ ] Matches real search/prompt intent and avoids keyword cannibalization
- [ ] Unique `<title>`, meta description, single `<h1>`, and matching JSON-LD schema
- [ ] Connected via hub-and-spoke internal links and breadcrumbs (no orphans)
- [ ] Included in XML sitemap, crawlable, no conflicting `noindex` or canonical
- [ ] Acceptable Core Web Vitals and fast TTFB
