# Multilingual AEO and AI shopping surfaces

Use this reference when a brand sells in multiple languages/countries or sells physical consumer products where AI shopping carousels appear.

## Multilingual and multi-market AEO

Query language changes which sources AI engines retrieve. Do not translate an English AEO plan word-for-word into other markets.

### Checklist

1. **Separate language and country:** Spanish in Mexico, Spanish in Spain, and English in Mexico are three distinct test configurations.
2. **Build native-language prompts:** Source buyer words from local customers, local search terms, and native speakers. Category names, units, compliance rules, and buying criteria differ by market.
3. **Map the local source market per engine:** Classify cited domains (owned, competitor, earned editorial, institutional, social, marketplace/directory). Never assume Reddit, YouTube, LinkedIn, or US review sites carry the same weight locally.
4. **Audit local facts:** Verify local prices and currency, availability, legal/regulatory claims, support hours, and local entity descriptions. A wrong local price is a critical accuracy error.
5. **Separate three gap types:**
   - **Translation gap:** The page exists in English but not in the target language.
   - **Information gap:** The required local fact (e.g., local compliance or currency pricing) does not exist anywhere.
   - **Entity gap:** Local directories and profiles describe the brand inconsistently.
6. **Report markets separately:** Keep each language, country, and engine separate in `aeo/results.json` before rolling up. Pair with the hreflang and multilingual canonical checks in `references/seo-and-schema.md`.

## AI shopping surfaces

AI shopping surfaces (ChatGPT Shopping, Google AI Mode product results, Meta's Muse agent) trigger strongly for some categories and rarely for others.

### Fit check first

| Offering | Typical fit |
|---|---|
| Shippable consumer products, consumables | Strong — run full commerce audit |
| Large equipment or vehicles | Narrow — test representative prompts first |
| Software, SaaS, services, travel, finance | Weak — focus on standard AI recommendations instead |
| Local-only services | Focus on Google Business Profile and local directories |

Test repeated prompts (3+ runs) before investing; shopping cards vary run to run.

### Commerce data audit (when fit is real)

Check consistency across the **product feed** (Merchant Center / Shopify catalog), **product page HTML**, **JSON-LD (`Product` / `Offer`)**, and **marketplace listings**:

- Canonical title, description, brand, and identifiers (`GTIN`, `MPN`).
- Category, attributes, variants (size, color, compatibility), and images.
- Exact price, currency, sale status, and stock availability — and how fast updates propagate.
- Shipping and return policies (`OfferShippingDetails`, `MerchantReturnPolicy`).
- Real customer reviews and ratings (never fabricate reviews, ratings, or discounts).
- Agent access to `/cart`, `/checkout`, and `/.well-known/ucp` (see `references/agent-readiness.md`).

Track three outcomes separately: **product included**, **headline merchant/offer**, and **present among all offers**.
