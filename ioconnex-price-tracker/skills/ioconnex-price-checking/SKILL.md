---
name: ioconnex-price-checking
description: Check live product prices and compare stores with IOConnex Price Tracker — verify a single product page with check_price, or find the best current offer with find_best_price before recommending a purchase.
---

# Price checking with IOConnex Price Tracker

Use the `ioconnex-price-tracker` MCP server's tools:

- `check_price` — current price of one specific product page. Use when you
  already have the URL of a single product page.
- `find_best_price` — best price for one product across reputable stores.
  Provide one product query (e.g. "Samsung Galaxy S25 256GB") or a URL.
- `make_affiliate_link` — build an affiliate tracking link for a product
  URL with the user's affiliate tag applied.

## Workflow

1. For "how much is this?" with a URL in hand, call `check_price` once and
   report the price, store, and the time of the check.
2. For "where should I buy X?", call `find_best_price` with a specific
   product query (brand, model, size/variant). Report the best offer and
   the runner-up, with store names and URLs.
3. Always present prices as live-at-check-time. Prices move; never present
   a checked price as guaranteed at purchase, and re-check before a
   purchase decision if time has passed.
4. Use `make_affiliate_link` only when the user asks for an affiliate link
   or is publishing a recommendation with their own tag. Never insert
   affiliate links the user did not ask for.

## Cost discipline

`check_price` costs $0.008 and `find_best_price` $0.03 after a free tier
of 50 calls per IP per month. Prefer one `find_best_price` over several
`check_price` calls when comparing stores. If a call returns an HTTP 402
payment challenge, the free tier is exhausted — tell the user the
per-call price and that payment requires an x402-capable wallet; do not
retry in a loop.

## Limits

- Prices come from public store pages at call time; stock, shipping, and
  taxes are only included when the store page states them.
- The server checks prices; it does not place orders or hold inventory.
