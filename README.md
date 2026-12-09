# IOConnex plugins for Hermes Agent

Vendor-built [Agent Plugins](https://agent-plugins.org) packages that connect
[Hermes Agent](https://hermes-agent.nousresearch.com) to the four hosted
[IOConnex](https://ioconnex.dev) MCP servers. Each package is configuration
only (`plugin.json` + `mcp.json` + a workflow skill) — no local code runs
beyond Hermes's own MCP client.

| Plugin | Server | Tools |
|---|---|---|
| [`ioconnex-search`](ioconnex-search/) | `https://search.ioconnex.dev/mcp` | `search_web`, `fetch_url` |
| [`ioconnex-document-converter`](ioconnex-document-converter/) | `https://convert.ioconnex.dev/mcp` | `pdf_to_markdown`, `ocr_image`, `parse_spreadsheet`, `convert_document`, `url_to_clean_text` |
| [`ioconnex-price-tracker`](ioconnex-price-tracker/) | `https://prices.ioconnex.dev/mcp` | `check_price`, `find_best_price`, `make_affiliate_link` |
| [`ioconnex-agent-trust`](ioconnex-agent-trust/) | `https://trust.ioconnex.dev/mcp` | agent credentials, consent records, address binding, reputation evidence |

## Pricing and payment (read before installing)

Every tool call goes to IOConnex's hosted servers at `*.ioconnex.dev`. The
tool set is served by those servers at runtime and is not covered by any
pinned commit in this repository.

- **Free tier:** 50 calls per IP per month on Search, Document Converter,
  and Price Tracker; 10 calls per IP per month on Agent Trust (its
  verification and lookup tools — `verify_agent_credential`,
  `agent_spending`, `request_address_challenge`, `get_agent_reputation`,
  `get_agent_reputation_history` — are always free). No account, no API key.
- **Paid calls:** after the free tier, calls are priced per call in USDC via
  the x402 protocol ($0.005–$0.03 depending on the tool; the live price is
  always in the server's 402 payment challenge). Settlement networks: Base,
  Solana, Arbitrum, and Polygon. Paying requires an x402-capable client or
  wallet; Hermes itself does not hold funds or sign payments. When the free
  tier is exhausted and no payment is attached, the server returns a 402
  challenge and no result — it never bills silently.
- Each plugin marks its server `untrusted`, so Hermes asks before tool calls
  the server does not mark read-only, and refuses them in unattended runs.

IOConnex sells verification evidence, not certification: Agent Trust returns
signed credentials, consent records, and reputation attestations that other
parties can check — it does not certify that any agent is trustworthy.

## Installation

```bash
hermes plugins install ioconnex-search
hermes plugins enable ioconnex-search
```

(Substitute the plugin name you want. Hermes Agent 0.21.6 or later.)

## Support

- Website: [ioconnex.dev](https://ioconnex.dev)
- Email: hello@ioconnex.dev
- Issues: this repository

## License

MIT — see [LICENSE](LICENSE). The hosted services are operated by
IOConnex LLC under the terms at https://ioconnex.dev/legal/terms.
