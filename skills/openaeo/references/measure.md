# Measuring business impact

Visibility without signups is a chart, not a channel. Set up these, roughly in order of effort.

## 1. AI referral traffic

Visits that come from AI assistants carry a referrer from their sites. Track these domains: `chatgpt.com`, `chat.openai.com`, `perplexity.ai`, `gemini.google.com`, `copilot.microsoft.com`, `claude.ai`.

- **GA4:** Admin → Data display → Channel groups → create a new channel group, add a channel "AI assistants" with the condition "Source matches regex" `chatgpt\.com|chat\.openai\.com|perplexity\.ai|gemini\.google\.com|copilot\.microsoft\.com|claude\.ai`, and move it above "Referral". Reports then show AI visits separately.
- **PostHog:** filter or break down `$referring_domain` by the same list, save it as an insight, and add it to a dashboard.
- **Plausible, Fathom, Vercel Analytics:** filter the referrer or source by the same domains.

Ask the user which tool they use, and give the exact steps for that one. If you can't check the current menus in their tool, say the menu names may have moved.

ChatGPT also tags many of the links it shows: `utm_source=chatgpt.com` or `utm_source=openai`, depending on where in the answer the link appears (cited sources often carry `utm_source=openai`). Count visits with either value as AI traffic too: in GA4 add "Session source matches regex `chatgpt\.com|openai`" to the same channel, and in PostHog break down by `utm_source`. A visit can carry the tag with no referrer, or the referrer with no tag.

Note for the user: many AI visits arrive with no referrer and no tag (copied links, app traffic), so this undercounts. Google AI Mode and AI Overview clicks arrive as ordinary Google organic search, so analytics can't tell them apart from a normal search click. Read them in Search Console instead: the Generative AI performance report shows clicks, impressions and CTR for AI Overviews and AI Mode on all properties since 2026-08-31 ([Google](https://support.google.com/webmasters/answer/16984139)). Export the last 30 days by page as the baseline.

## AI crawler hits in server logs

Referrals show people; server logs show the AI engines fetching pages, which comes first. If the user can export access logs (or use Vercel, Netlify or Cloudflare log views), count hits by bot and page:

```bash
grep -Eio "OAI-SearchBot|ChatGPT-User|GPTBot|PerplexityBot|Perplexity-User|Claude-SearchBot|Claude-User|ClaudeBot|bingbot|Googlebot|DuckAssistBot|MistralAI-User" access.log | sort | uniq -c | sort -rn
grep -Ei "ChatGPT-User|Perplexity-User|Claude-User|MistralAI-User" access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -30
```

The first counts hits per bot. The second lists the pages that user-triggered fetchers (a person asked an AI something and it opened your page) read most: these are the pages AI is answering from right now. User agents can be faked; for a firm number, check the IP against each vendor's published ranges. Record the last 30 days as a baseline with the rest.

## 2. "How did you hear about us"

Add "ChatGPT / AI assistant" as an option to the signup, demo or onboarding form's "how did you hear about us" field, plus a free-text box. Self-reported source catches the visits the referrer misses.

## 3. Signups and demos from AI

Tie the AI referral channel to the conversion event they already track (signup, demo booked, trial started). In GA4, mark that event as a key event and compare it by channel. In PostHog, build a funnel from `$pageview` with an AI referring domain to the signup event.

## 4. The softer signals and four-layer attribution

Most buyers influenced by AI never click an AI referral link — they read a recommendation, then search your brand or type your URL hours or days later. Report four layers separately so visibility is never conflated with revenue:

1. **Exposure:** mentions, recommendations, position, mention framing, and citations (`aeo/results.json`), plus ChatGPT mentions and website clicks from a claimed ChatGPT Business Hub profile (`chatgpt.com/business-hub`). OpenAI says claiming a profile does not change visibility, so it measures exposure and does not raise it.
2. **Immediate behavior:** AI referral sessions and landing pages (GA4/PostHog channel above), plus Google AI clicks and CTR by page from Search Console's Generative AI performance report.
3. **Delayed behavior:** branded search impressions (Search Console), impression share in Search Console's AI query groups (added 2026-12-01, [Google Search Central](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights)), and direct visits to exposed pages over 1-hour, 24-hour, and 7-day windows after a change.
4. **Business outcome:** signups, demos, qualified pipeline, and revenue in your CRM (deduplicated across layers), plus "What did you ask the AI?" in your self-reported field and sales-call notes.

## 5. Evaluation designs and honest reporting

Pick the strongest design you can run, and state which one you used:

- **Holdout (highest confidence):** leave comparable pages, products, or markets untouched while shipping fixes to the rest.
- **Matched comparison / Interrupted time series (medium):** compare against similar untouched pages, or track a stable baseline before one clear ship date.
- **Pre/post on a stable cohort (low):** easiest, but confounders (campaigns, press, seasonality, model updates) can swamp it.

Label every finding accurately: an **observation** ("branded search rose 18%"), an **association** ("pages with more AI mentions saw more direct visits"), or a **causal result** ("treated pages moved while holdout pages did not").

## Write it down

Add a "Measurement" section to `aeo/report.md`: what's tracked now, where, and the baseline numbers for the last 30 days, so the rerun can compare.
