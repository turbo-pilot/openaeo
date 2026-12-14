# Local SEO

Use this reference when auditing or optimizing a local business: Google Business Profile (GBP), the map pack, local citations, customer reviews, or location pages. Online-only businesses do not need a local SEO plan.

## 1. Clarify the business model first

- **Storefront:** customers visit a staffed physical address.
- **Service-area business (SAB):** staff travel to customers; keep private home addresses hidden (a service area is not a collection of extra storefronts).
- **Hybrid:** both storefront and service area.

Verify actual operating locations, staffed hours, service coverage, profile URLs, ownership/verification status, duplicates, suspensions, or recent moves before recommending changes.

## 2. Diagnose Maps vs. organic separately

| Surface | What to inspect | Factors |
|---|---|---|
| **Maps / local pack** | Profile eligibility, primary/secondary categories, searcher distance, reviews, real-world name & hours | Relevance, distance, prominence (distance varies by searcher location; never promise top-3) |
| **Organic website results** | Indexation, relevant location/service page, local content, internal links, `LocalBusiness` schema | Standard SEO + local relevance |

Prioritize in this order:
1. Resolve wrong, ineligible, duplicate, unverified, or suspended profiles first.
2. Fix broken contact info, hours, destination links, and conversion paths.
3. Align accurate GBP categories, services, and useful location pages with real demand.
4. Build genuine reviews, clean up conflicting citations, and earn local mentions.

## 3. Canonical location record and citations

Maintain one canonical record per real location: exact real-world business name (no keyword stuffing), public contact details (NAP), customer-facing hours, GBP ID, and matching location URL.

- Clean up conflicting records and merge true duplicates on maps, local/chamber, and industry directories customers actually use before creating new listings.
- Never publish a private home address just to satisfy a citation checklist.
- Fix directories in this order: Yelp, Bing Places, Apple Maps, BBB, then the industry directories customers use. Yelp appeared in about 80% of ChatGPT's local answers (BrightLocal, Aug 2026, cited by [BowTiedBills on X](https://x.com/i/status/2130810688369037424)), and ChatGPT and Copilot search Bing's index. Yelp forbids asking customers for reviews, so never send a Yelp review request.
- Claim the location's ChatGPT Business Hub profile (`chatgpt.com/business-hub`) and keep its name, hours and contact details identical to the canonical record. It reports ChatGPT mentions and website clicks. OpenAI says claiming a profile does not change visibility ([OpenAI](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)), so the gain is correct facts and measurement.

## 4. Google Business Profile fields

Check every field on each location's profile ([theseoguy_ on X, 2026-11-28](https://x.com/theseoguy_/status/2126537209507639513)):

- **Primary category.** Pick the most specific category that fits, such as "Family law attorney" over "Lawyer".
- **Services.** List every service, each with a 2-sentence description.
- **Name.** Use the real-world name with no added keywords.
- **Hours.** Set regular, after-hours and holiday hours, and make them match the website and every directory.
- **Photos.** Add real photos of the place, team and work every month.
- **Buttons.** Click call, website, booking and directions on each profile and confirm each one works.
- **Website link.** Link each location's profile to its own city page, not the homepage.
- **Posts.** Publish about 2 posts a week, each linking to the one page that matches its topic ([ChrisSimpson on X, 2026-11-26](https://x.com/ChrisSimpson/status/2125767747187462257)). Click-test post links for 404s and for links that point at a post-scheduling vendor's site.

## 5. Reviews (policy-safe)

- Ask genuine customers with a neutral request and the location's direct review link ("We welcome your honest feedback").
- **Never** gate reviews (only asking happy customers), buy reviews, offer incentives, script wording, or promise removal of criticism.
- Reply specifically and courteously; for complaints, acknowledge and move to a private contact path without disclosing private customer/job details.
- Reply to every review within 24 to 48 hours. In legal and health, never confirm that the reviewer was a client or patient, even in a thank-you. Client confidentiality and patient privacy rules, such as HIPAA in US health care, apply to public replies too.
- Track review velocity: new reviews in the last 90 days per location, next to the top 3 map-pack competitors.
- Reviews that name the service ("they replaced our tankless water heater") give AI a reason to recommend the business for that service. To get them, ask about the job itself ("How did the water heater install go?"), not for set wording.

## 6. Location, service and city pages

- **Quotable first screen.** Open the homepage and each location page with one sentence an AI can quote: "We're a [type] in [town] handling [service], [service] and [service] for clients in [area]."
- **Service and city pages.** Give each real service in each city the business serves its own page, titled "[Service] in [Town] | [Brand]". Each page needs its own proof: local jobs, photos, reviews that name the service, and prices or price ranges.
- Give every real location its own useful page (local services, staff/photos, directions, hours, local proof, `LocalBusiness` JSON-LD matching visible content).
- Service-area pages must describe real coverage honestly without implying an office that doesn't exist.
- Never publish thin city pages that only swap city names in duplicated copy.

## 7. Local prompts and the monthly check

Local buyers put a place in the prompt ([turbopilotca on X, 2026-12-07](https://x.com/turbopilotca/status/2130051808362193176)). Add these templates to `aeo/prompts.md` (`references/prompts.md` has the tags):

- "best [service] in [town]" and "best [service] in [neighbourhood]"
- "[service] in [town] open now"
- "[service] near me". Run these from inside the service area, because the engine answers for the location it detects.
- Service-specific variants: "emergency [service] in [town]", "[specific job] in [town]"

Every month, run 5 local prompts in 3 fresh chats each, per engine. Record whether the business is named, its position, and which sources the answer cites (Yelp, the business profile, directories, the business's own pages).
