---
name: ioconnex-web-research
description: Research a topic on the live web with IOConnex Web Search — discover sources with search_web, then read the best pages in full with fetch_url and cite them.
---

# Web research with IOConnex Web Search

Use the `ioconnex-search` MCP server's two tools:

- `search_web` — search the web; returns titles, URLs, and snippets. Use it
  to discover pages when you do not already have a URL.
- `fetch_url` — fetch a public http(s) URL and return its main text as plain
  text. Use it to read a specific page in full.

## Workflow

1. Start with `search_web` on a focused query. Prefer specific terms over
   broad ones; run a second, narrower search rather than paging blindly.
2. Pick the most authoritative results (primary sources first: official
   docs, filings, the subject's own site) and `fetch_url` each one you
   intend to rely on. Snippets alone are not evidence.
3. Answer from the fetched text, and cite the URLs you actually read.
   Distinguish what a source states from your own inference.
4. If a fetch returns thin or boilerplate text, try the page's canonical
   URL or an alternate source instead of guessing at the content.

## Cost discipline

Each call costs $0.01 after a free tier of 50 calls per IP per month.
Batch your thinking before calling: one well-formed search plus two or
three fetches usually beats ten speculative calls. If a call returns an
HTTP 402 payment challenge, the free tier is exhausted — tell the user the
per-call price and that payment requires an x402-capable wallet; do not
retry in a loop.

## Limits

- `fetch_url` reads public pages only; it cannot log in, bypass paywalls,
  or run page JavaScript.
- Search results are a discovery aid, not a fact source — verify any
  load-bearing claim against a fetched primary source.
