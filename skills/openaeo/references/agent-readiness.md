# Agent readiness: can an agent read and act on the site?

AEO splits into two layers: what your content says and whether an agent can reach, parse, and act on it at all. This reference covers the access, discovery, parseability, and emerging agent-actionable layer.

## Free scoring tools

Run one before and after agent-readiness work to get a shareable baseline and worklist:

- **Is Agentic** (Vercel + Ora): `npx is-agentic <domain>` or `is-agentic.com` — 100+ checks plus an observed agent journey.
- **Frase Agent Readiness Checker**: `frase.io/tools/agent-readiness` — Access / Discovery / Parseability score.
- **Fern Agent Score** (developer docs): `npx afdocs check <docs-url>` or `buildwithfern.com/agent-score`.

## The AgentReady standard

[AgentReady.org](https://agentready.org) (Oct 2026) organizes practices in the order agents meet a site — **find → read → act** — with stable IDs you can cite in audit findings:

- **MUST** (agents fail outright without these):
  - `AR-FIND-01`: allow agents through `robots.txt` and CDN/WAF bot protection.
  - `AR-READ-01`: render core answers in the initial HTML without requiring JavaScript.
  - `AR-READ-02`: return real HTTP status codes (404/410 for missing paths, 429 with `Retry-After` when throttling — never a 200 soft-404 or challenge page).
  - `AR-ACT-10`: if the product should complete tasks for a user, ship an MCP server or CLI.
- **SHOULD**: first-party docs, XML sitemap, homepage links to discovery files, `llms.txt`, JSON-LD, fenced language-tagged code blocks, pricing as plain text, agent-completable auth (`AR-ACT-01`), OpenAPI spec (`AR-ACT-02`).
- **MAY**: Markdown mirrors, `llms-full.txt`, AI Catalog (`/.well-known/ai-catalog.json`).

In Ora's "AX is the New AEO" observational study (Sep 2026, vendor research), agents that hit a dead end still answered ~99% of the time from third-party pages — with 3.7x more missing facts and far lower pricing accuracy (37% vs. 60% from first-party pages). Treat vendor figures as directional, not a forecast.

## 1. Access

- **Initial HTML (`AR-READ-01`):** Core marketing copy, pricing, limits, and docs must be in the raw HTML. Most AI crawlers do not execute JavaScript.
- **Separate `robots.txt` from WAF/CDN (`AR-FIND-01`):** Default to one wildcard rule (`User-agent: *` allowing crawl) and add named blocks only for deliberate exceptions (such as opting out of training crawlers like `GPTBot`, `ClaudeBot`, or `meta-externalagent`). An allowlist of named bots silently blocks agent search APIs (Exa, Tavily, Brave). Confirm in CDN/WAF logs that verified search crawlers are not getting 403s or JS challenges.
- **Real HTTP status codes (`AR-READ-02`):** `site_check.py` probes a nonexistent path to catch SPAs returning HTTP 200 soft-404s.
- **Plain-text pricing and proof:** Plans, free tier, limits, customer logos, and ratings must be selectable text in HTML, not baked into images, sliders, or JS-only toggles. Date changing facts ("4.7 on G2 as of Oct 2026").

## 2. Discovery

- **Link every discovery file from pages agents already read.** Agents almost always find `llms.txt`, `openapi.json`, and `.well-known/*` through links on the homepage or docs, not by guessing paths. Link them from the footer or `<head>`.
- **`/llms.txt` and `/llms-full.txt`:** `llms.txt` is a curated index of your most important pages (especially docs and pricing). `llms-full.txt` bundles the full text into one file for single-request ingestion.
- **`/pricing.md` (or `/pricing.txt`):** Plain-markdown pricing with consistent units (monthly vs. annual, per-seat vs. flat), exact limits, and what each tier includes. Link it from `/pricing` and the sitemap, and keep it in sync with live prices.
- **`/.well-known/ai-catalog.json` (MAY):** A JSON manifest listing all agent-facing resources (MCP server card, OpenAPI, docs, `llms.txt`, skills), linked via `<link rel="ai-catalog" href="/.well-known/ai-catalog.json">`.

## 3. Parseability

- **Visible text first, JSON-LD second:** Most agents read visible text and may strip `<script>` blocks. Never put a price or limit only in JSON-LD or a JS hydration payload.
- **Fenced, language-tagged code blocks:** Keep doc snippets copyable and current; agents frequently lift code verbatim.
- **Markdown mirrors (MAY):** Make HTML work first. Optionally serve Markdown via content negotiation (`Accept: text/markdown` at the same URL with `Vary: Accept`) or a `<link rel="alternate" type="text/markdown" href="/page.md">` / HTTP `Link` header.

## 4. Emerging: agent-actionable sites

When agents need to *complete* an action (sign up, configure, buy), reading is not enough:

- **MCP server or CLI (`AR-ACT-10`):** Ship whichever fits how buyers use the product (MCP for chat/IDE hosts, CLI for shells).
- **Agent-completable auth (`AR-ACT-01`) & OpenAPI (`AR-ACT-02`):** Self-serve API keys with documented scopes, or OAuth 2.0 with `/.well-known` metadata (RFC 8414 / RFC 9728), plus typed OpenAPI responses and error codes.
- **WebMCP (early):** Declaring your 2–4 highest-intent forms (trial signup, demo booking, contact) as callable tools with input schemas wired to existing form validation and spam protection.
- **Product `SKILL.md`:** A public `SKILL.md` (linked from `llms.txt` and docs) that tells a buyer's coding agent how to inspect their repo/site, choose the right plan from a plain-text pricing table, and build a prefilled checkout or signup URL (`/agent/checkout?plan=pro&seats=5`, recomputing prices server-side). Never include coercive upsell instructions — agent platforms treat them as prompt injection.
- **E-commerce `/cart` and `/checkout` checks:** Bot rules often differ by path. Test `/cart` and `/checkout` with `ChatGPT-User`, `Claude-User`, and `Perplexity-User` for a `200` (not `403`/challenge), include per-variant `Product`/`Offer` schema with `price`, `priceCurrency`, `availability`, `MerchantReturnPolicy`, and `OfferShippingDetails`, and check `/.well-known/ucp` if using Universal Commerce Protocol.
