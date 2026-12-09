# IOConnex Price Tracker for Hermes Agent

Connect [Hermes Agent](https://hermes-agent.nousresearch.com) to IOConnex's
hosted Price Tracker MCP server: check the live price of a product page,
find the best price for a product across reputable stores, and build
affiliate tracking links. Built and operated by
[IOConnex LLC](https://ioconnex.dev), the vendor behind the server.

This is an [Agent Plugins](https://agent-plugins.org) package (configuration
only — `plugin.json` + `mcp.json` + one workflow skill). Hermes installs it
natively and connects to the remote server over streamable HTTP. No Node.js,
no local code, no account, no API key.

## Tools

| Tool | What it does | Price |
|---|---|---|
| `check_price` | Current price of one specific product page (you supply the URL) | $0.008/call |
| `find_best_price` | Best price for one product across reputable stores (product query or URL) | $0.03/call |
| `make_affiliate_link` | Build an affiliate tracking link for a product URL with your tag applied | $0.005/call |

All tools are marked read-only by the server.

## Installation

```bash
hermes plugins install ioconnex-price-tracker
hermes plugins enable ioconnex-price-tracker
```

## Pricing and payment

- **Free tier:** 50 calls per IP per month, no signup.
- **After that:** per-call USDC via the x402 protocol (Base, Solana,
  Arbitrum, Polygon) at the prices above. The live price is always stated
  in the server's 402 payment challenge. Paying needs an x402-capable
  client or wallet; Hermes does not hold funds or sign payments. With no
  payment attached, an exhausted free tier returns the 402 challenge and
  no result — never a silent bill.
- A Pro subscription ($9/month, Stripe) is also available at
  [ioconnex.dev](https://ioconnex.dev) for higher volume.

## What this plugin does on your machine

- Nothing local beyond Hermes's own MCP client: the package is two JSON
  files and a Markdown skill. No Python code, hooks, background processes,
  or stored credentials.
- Every tool call goes to `prices.ioconnex.dev`, operated by IOConnex LLC.
  Product queries and URLs are sent to that server to be answered. Prices
  are read from public store pages at call time; they can change between
  the check and a purchase, and the server does not place orders. The tool
  set is served by the server at runtime and is not covered by the pinned
  commit of this package.
- The plugin marks the server `untrusted`, so Hermes asks before any tool
  the server does not mark read-only, and refuses those in unattended runs.
- No telemetry. IOConnex logs standard server request metadata (including
  the calling IP, which the per-IP free tier requires).

## Requirements

- Hermes Agent 0.21.6 or later
- Network access to `prices.ioconnex.dev`

## Support

- Website: [ioconnex.dev](https://ioconnex.dev)
- Email: hello@ioconnex.dev
- Issues: https://github.com/Anon2052/ioconnex-hermes-plugins/issues

## License

MIT — see the repository [LICENSE](../LICENSE). The hosted service is
operated by IOConnex LLC under https://ioconnex.dev/legal/terms.
