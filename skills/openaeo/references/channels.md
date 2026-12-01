# Third-party channels that AI engines cite

When Step 5 shows competitors winning through third-party surfaces, use these channel-specific playbooks. Always check which surfaces your category's prompts actually cite before investing.

## YouTube: optimize the text layer

YouTube is frequently one of the top-cited third-party domains (in Jam's Nov 2026 audits, 28% of answers cited YouTube). **Models do not watch the video; they read the text layer around it.**

Work through these in order of leverage:

1. **Spoken transcript:** Script or outline key answers so they are spoken in complete, liftable sentences ("The five steps to…"). Say product names, category terms, and competitor comparisons out loud — text only on a slide may never be indexed.
2. **Accurate captions:** Upload cleaned captions or fix auto-captions so brand names, technical terms, and numbers are spelled correctly. Cheapest high-leverage fix.
3. **Question-shaped title:** Match how buyers ask ("How to Add SAML SSO to Next.js" or "[Category] Software Demo – [Brand]"). Save clever titles for social.
4. **Chapters and timestamps:** Title each chapter after a real sub-question so models can extract specific sections cleanly.
5. **Structured description:** Restate the core answer in plain text with a short summary, bulleted breakdown, and links.
6. **Pinned comment:** Pin a concise numbered summary + links; it is indexed and stays visible.
7. **Ungate product demos:** Publish walkthroughs publicly with keyword-first titles rather than hiding them behind lead forms.

## LinkedIn: match the surface to the engine

LinkedIn is a top-cited domain for B2B queries, but which surface gets cited varies sharply by engine (Ahrefs / practitioner snapshots, late 2026 — verify on your own prompts):

- **ChatGPT:** Shifted heavily toward **feed posts** (`/posts/`) and away from Pulse articles (`/pulse/`).
- **Perplexity & Copilot:** Cite **company pages** (`/company/`), **Pulse articles**, and **feed posts**.
- **Google AI Overviews / AI Mode:** Cite posts, Pulse articles, and company pages.
- **Gemini:** Barely cites LinkedIn; do not rely on LinkedIn for Gemini visibility.
- **Skip collaborative articles** (`/advice/`); they are effectively uncited.

**What makes LinkedIn content citable:**
- **Front-load the target phrase:** A post's opening words become its URL slug.
- **Substance over engagement:** Citation correlates weakly with likes or follower count; original, specific, technical posts (50–300 words) and structured articles (800–1,200 words) with named entities outperform generic posts. Avoid Unicode bold/italic text.
- **Company page consistency:** Match your About page's category, segment, and differentiators word-for-word.
- **No canonical control:** LinkedIn sets its own canonical on Pulse articles. Publish on your own site first, then publish an adapted version or summary on LinkedIn.

**Check Pulse articles for crawler `noindex`:** LinkedIn sometimes serves `noindex` only to crawlers on low-engagement articles. Verify with `curl`:

```bash
URL=https://www.linkedin.com/pulse/your-article-slug
for UA in Googlebot bingbot OAI-SearchBot; do
  echo "== $UA"
  curl -sIL -A "$UA" "$URL" | grep -iE '^(HTTP/|x-robots-tag)'
  curl -sL -A "$UA" "$URL" | grep -ioE '<meta[^>]+name="(robots|googlebot|bingbot)"[^>]*>'
done
```

## Podcasts and earned media

Podcast episodes get transcribed and paired with show notes; both are crawled and cited like articles. When guesting:
- State the brand name, category, and concrete use cases clearly in spoken answers.
- Provide the host with accurate show-notes copy, canonical links, and spelled product/feature names.

## Communities and review platforms

- **Reddit / Hacker News / niche forums:** Participate only where the product genuinely fits, under a real account with affiliation disclosed plainly ("I work on X"). Never astroturf or buy fake upvotes.
- **Review platforms (G2, Capterra, TrustRadius, Gartner):** Keep every free profile complete and aligned with your positioning. Models read reviewer text, not just your tagline — build legitimate review-collection loops with happy customers.
