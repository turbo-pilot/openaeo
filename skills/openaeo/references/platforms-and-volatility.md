# Platforms, format volatility, and query fan-out

Each AI engine uses a different search index, retrieval stack, and citation mix — and both source mixes and preferred formats shift with model updates.

**Evidence order:** (1) official engine documentation, (2) controlled experiments, (3) large observational datasets (often vendor research), (4) practitioner case studies. Treat every percentage below as a dated snapshot; verify against your own prompt run.

## Per-engine index and mechanics

| Engine | Search backend | Check indexation | Key retrieval & citation notes |
|---|---|---|---|
| **Google AI Overviews / AI Mode** | Google index | Google Search Console + Generative AI performance report | Rooted in core Search ranking and E-E-A-T. Google states no special AI files or markup are required, and warns against separate "for AI" pages (scaled content abuse). GSC's Generative AI performance report shows clicks, impressions and CTR for AI Overviews and AI Mode, on all properties since 2026-08-31 ([Google](https://support.google.com/webmasters/answer/16984139)). Since 2026-12-01 Search Console also shows AI query groups with impression share ([Google Search Central](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)). |
| **ChatGPT (Search)** | Bing-based index + `OAI-SearchBot` | Bing Webmaster Tools | Strong correlation with referring domains, freshness, and direct answer fit. Post-5.6 (Aug 2026) shifted away from aggregator listicles/comparisons toward `site:` and "official" primary sources. Businesses can claim a profile in [ChatGPT Business Hub](https://chatgpt.com/business-hub) and see ChatGPT mentions and website clicks. OpenAI says claiming a profile does not change visibility ([OpenAI](https://help.openai.com/en/articles/20001635-setting-up-your-business-on-chatgpt)). |
| **Perplexity** | Own index + Google | `PerplexityBot` access + Google index | Always cites clickable sources. Rewards self-contained paragraphs, FAQ schema, public (ungated) PDFs/research reports, and publishing freshness. |
| **Gemini** | Google index + Knowledge Graph | Google Search Console | Heavily favors business-owned websites; rarely cites LinkedIn. Blocking `Google-Extended` can remove a site from Gemini grounding/citations even though it does not affect Google Search. |
| **Microsoft Copilot** | Bing index | Bing Webmaster Tools + AI Performance report | Uses Bing's index exclusively; verify IndexNow and sub-2s load times. Cites LinkedIn and GitHub heavily. Bing's **AI Performance** report shows citation counts and **grounding queries** (what Bing searched under the hood). |
| **Claude** | Brave Search + `Claude-SearchBot` | Search `search.brave.com`; request crawl at `search.brave.com/submit-url` | Selective citation behavior; rewards factual density, named sources, and dated numbers. Skeptical of self-ranked "best X" lists. |
| **Meta AI / Muse** | Meta (`meta-webindexer`) + Shopify/retail connectors | Allow `meta-webindexer` (separate from `meta-externalagent` training) | Muse (Sep 2026) acts as a personal shopping agent searching Shopify catalogs and checking out via Stripe Link / Shop Pay / PayPal. Test with real prompts; no citation console exists. |

**Check the index first.** Sites submitted only to Google Search Console are frequently missing from Bing (affecting ChatGPT and Copilot) and Brave (affecting Claude).

## Format volatility (ChatGPT 5.6 shift)

In August 2026, Peec AI data comparing ChatGPT before and after 5.6 showed:
- Fan-out modifiers like `vs`, `comparison`, `top`, `best`, and `reviews` dropped, while `site:` and `official` searches surged.
- ChatGPT's share of citations going to listicles fell ~50.5% and comparison pages fell ~32.1%.

**What this changes:**
- Do not justify mass-producing listicles or thin comparison pages on "it wins ChatGPT citations."
- Invest first in **primary, owned pages** only you can publish (product, docs, pricing, original data/benchmarks).
- Plan formats per engine: comparisons and buyer guides still convert humans and still get cited by Google AI Overviews, Gemini, and Perplexity, even where ChatGPT demotes them.

## Source volatility (why you diversify)

Third-party citation mixes can shift overnight: ChatGPT's August 2026 retrieval update sharply reduced Reddit citations and shifted LinkedIn citations from Pulse articles to feed posts, while Gemini continued citing business-owned sites most.

- Treat third-party surfaces (YouTube, Reddit, LinkedIn, review sites, trade press, Wikipedia) as a **portfolio**, never a single-channel bet.
- Owned-site fundamentals hedge against third-party platform shifts.

## Query fan-out and the Fact-Family Matrix

Google AI features, ChatGPT and Claude all turn a single buyer prompt into several background searches.

### DIY diagnostic: extract ChatGPT's real fan-out queries

1. Run a priority category prompt in ChatGPT with web search enabled.
2. Open browser DevTools → Network tab and refresh the conversation (`/c/<id>`).
3. Inspect the conversation JSON payload and search for `queries`.
4. Review the literal background searches ChatGPT ran.

### DIY diagnostic: log Claude Code's searches

1. Run the prompt with `claude -p "<prompt>" --output-format stream-json --verbose` from an empty folder. `SKILL.md` Step 2 has the full command, which also allows web tools and drops local MCP servers.
2. Pull the searches with `grep -o '"query":"[^"]*"' <id>.jsonl | grep -v '"query":"select:' | awk '!seen[$0]++'`.
3. Compare the first search with the prompt. List every brand name in the search that the buyer never typed.

A first search that adds competitor names and leaves the brand out means Claude picked its shortlist before it read a page. In Jam's course ([2026-12-04](https://x.com/notdwd/status/2128961952403849361)), 14 of 15 Claude Code runs that searched added brand names to their first search, and 57 of those 59 brands appeared in the answer. The same course cites AirOps data: 32.9% of cited pages came from follow-up searches, not the first one. Both are dated vendor data, so check them against your own runs.

**How to use fan-out queries:**
- If fan-outs run `site:` searches on specific third-party domains (G2, Gartner, Capterra, Reddit), prioritize those profiles ahead of new blog posts.
- Group recurring fan-outs into **fact families** (pricing at N seats, SOC 2 status, stack compatibility, migration steps) and assign **one owning page per fact family**.
- Never generate a doorway page per fan-out query; that triggers Google's scaled content abuse policy and gets demoted by retrieval filters.
