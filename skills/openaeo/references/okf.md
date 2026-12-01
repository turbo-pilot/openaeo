# Open Knowledge Format (OKF)

Google introduced the **Open Knowledge Format** (v0.1, June 2026) as a directory of cross-linked Markdown files with YAML frontmatter (`type` required; `title`, `description`, `resource`, `tags`, `timestamp` recommended) plus an optional `index.md` for progressive disclosure.

## Honest framing

Google built OKF primarily for data teams sharing catalog metadata inside Knowledge Catalog. Repurposing it as an agent-readable site bundle (`/okf/`) is an early convention, **not** a confirmed AI search ranking or citation signal today.

Treat OKF as low-cost protocol-layer registration — similar to early `schema.org` adoption — with one immediate side benefit: generating the cross-linked concept graph doubles as an internal-linking audit that exposes orphan pages.

## Where it fits in the stack

| Layer | Role |
|---|---|
| `sitemap.xml` | Lists indexable URLs for crawlers |
| `robots.txt` | Controls crawler access by purpose |
| `llms.txt` / `llms-full.txt` | Signpost (and single-file text) for AI agents |
| `/pricing.md` | Plain-text pricing and limits for agent comparisons |
| **`/okf/` bundle** | Cross-linked Markdown concept library |
| JSON-LD schema | Per-page structured data |

## Minimal concept file

```markdown
---
type: Article
title: How to Add SAML SSO to Next.js
description: Step-by-step SAML setup, required env vars, and troubleshooting.
resource: https://example.com/docs/nextjs-saml
tags: [sso, saml, nextjs]
---

# How to Add SAML SSO to Next.js

Clean markdown body with relative links to related concepts in the bundle.
```

## Hosting, discovery, and when to skip

- Serve at `https://<domain>/okf/` starting with `/okf/index.md` and add a link to it from `/llms.txt` so agents can discover it without guessing paths.
- **Skip OKF if:** the site has fewer than ~10 pages, sits on a closed builder that cannot serve custom paths, lacks fundamentals (`robots.txt`, plain-text HTML, `llms.txt`, schema), or has no process to refresh the bundle as pages change.
