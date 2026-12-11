# IOConnex for Hermes Agent

Connect [Hermes Agent](https://hermes-agent.nousresearch.com) to the four
hosted [IOConnex](https://ioconnex.dev) MCP servers with one vendor-built
plugin — one MCP server (and toolset) per service, so you can enable only
the services you want with `hermes tools`:

| Server | Endpoint | Tools |
|---|---|---|
| `ioconnex-search` | `https://search.ioconnex.dev/mcp` | `search_web`, `fetch_url` |
| `ioconnex-document-converter` | `https://convert.ioconnex.dev/mcp` | `pdf_to_markdown`, `ocr_image`, `parse_spreadsheet`, `convert_document`, `url_to_clean_text` |
| `ioconnex-price-tracker` | `https://prices.ioconnex.dev/mcp` | `check_price`, `find_best_price`, `make_affiliate_link` |
| `ioconnex-agent-trust` | `https://trust.ioconnex.dev/mcp` | agent credentials, consent records, address binding, reputation evidence |

This is an [Agent Plugins](https://agent-plugins.org) package (configuration
only — `plugin.json` + `mcp.json` + four workflow skills). Hermes installs it
natively and connects to the remote servers over streamable HTTP. No Node.js,
no local code, no account, no API key. Built and operated by
[IOConnex LLC](https://ioconnex.dev), the vendor behind the servers.

## Installation

```bash
hermes plugins install ioconnex
hermes plugins enable ioconnex
```

Then choose which services to enable with `hermes tools`. Hermes Agent
0.21.6 or later.

## Tools

### Web Search (`ioconnex-search`)

| Tool | What it does | Price |
|---|---|---|
| `search_web` | Search the web; returns titles, URLs, and snippets | $0.01/call |
| `fetch_url` | Fetch a public http(s) URL; returns its main text as plain text | $0.01/call |

Both tools are marked read-only by the server.

### Document Converter (`ioconnex-document-converter`)

| Tool | What it does | Price |
|---|---|---|
| `pdf_to_markdown` | Convert a PDF (base64 bytes) to Markdown, one section per page | $0.008/call |
| `ocr_image` | OCR an image (base64 bytes); returns recognized text | $0.008/call |
| `parse_spreadsheet` | Parse a CSV or XLSX file (base64 bytes) into Markdown tables | $0.008/call |
| `convert_document` | Convert a document file (base64 bytes) to Markdown or text, dispatched on filename extension | $0.008/call |
| `url_to_clean_text` | Fetch a public http(s) URL; returns its main text as plain text | $0.008/call |

All tools are marked read-only by the server.

### Price Tracker (`ioconnex-price-tracker`)

| Tool | What it does | Price |
|---|---|---|
| `check_price` | Current price of one specific product page (you supply the URL) | $0.008/call |
| `find_best_price` | Best price for one product across reputable stores (product query or URL) | $0.03/call |
| `make_affiliate_link` | Build an affiliate tracking link for a product URL with your tag applied | $0.005/call |

All tools are marked read-only by the server.

### Agent Trust (`ioconnex-agent-trust`)

Free (always):

| Tool | What it does |
|---|---|
| `verify_agent_credential` | Verify a credential's signature and expiry |
| `agent_spending` | Spending position for a credential: cap vs authorized vs remaining |
| `request_address_challenge` | Issue a single-use signing challenge for one address |
| `get_agent_reputation` | Signed reputation attestation for an identity |
| `get_agent_reputation_history` | Score-over-time replay for an identity |

Paid (USDC via x402, after a free tier of 10 calls per IP per month):

| Tool | What it does |
|---|---|
| `issue_agent_credential` | Issue a signed agent credential (identity + spending cap + scopes) |
| `capture_consent` | Capture a signed per-transaction consent record against a credential |
| `get_consent_record` | Fetch a stored consent record by ID (chargeback-defense lookup) |
| `register_agent_addresses` | Bind on-chain addresses (Base and/or Solana) to an identity |
| `revoke_agent_address` | Revoke one of the caller's own address bindings |
| `report_outcome` | Report a transaction outcome about another agent identity |

Paid-tool prices are stated in the server's live 402 payment challenge
(each under $0.10).

**What Agent Trust is and is not:** it produces *verification evidence* —
signed credentials, consent records, and reputation attestations that any
party can check. It does not certify that an agent is trustworthy, safe, or
honest, and a good reputation score is evidence to weigh, not a guarantee.

## Pricing and payment (read before installing)

Every tool call goes to IOConnex's hosted servers at `*.ioconnex.dev`. The
tool set is served by those servers at runtime and is not covered by any
pinned commit in this repository.

- **Free tier:** 50 calls per IP per month on Search, Document Converter,
  and Price Tracker; 10 calls per IP per month on Agent Trust paid tools
  (its verification and lookup tools — `verify_agent_credential`,
  `agent_spending`, `request_address_challenge`, `get_agent_reputation`,
  `get_agent_reputation_history` — are always free). No account, no API key.
- **Paid calls:** after the free tier, calls are priced per call in USDC via
  the x402 protocol ($0.005–$0.03 depending on the tool on Search, Document
  Converter, and Price Tracker; Agent Trust paid writes are each under
  $0.10; the live price is always in the server's 402 payment challenge).
  Settlement networks: Base, Solana, Arbitrum, and Polygon. Paying requires
  an x402-capable client or wallet; Hermes itself does not hold funds or
  sign payments. When the free tier is exhausted and no payment is
  attached, the server returns a 402 challenge and no result — it never
  bills silently.
- A Pro subscription ($9/month, Stripe) is also available at
  [ioconnex.dev](https://ioconnex.dev) for higher volume on Search,
  Document Converter, and Price Tracker.
- Each server is marked `untrusted`, so Hermes asks before tool calls the
  server does not mark read-only (including Agent Trust write tools —
  issuing credentials, capturing consent, binding or revoking addresses,
  reporting outcomes), and refuses them in unattended runs.

IOConnex sells verification evidence, not certification: Agent Trust returns
signed credentials, consent records, and reputation attestations that other
parties can check — it does not certify that any agent is trustworthy.

## What this plugin does on your machine

- Nothing local beyond Hermes's own MCP client: the package is two JSON
  files and Markdown skills. No Python code, hooks, background processes,
  or stored credentials. Signing happens with keys you control; the plugin
  never reads key files or credential stores.
- Every tool call goes to `*.ioconnex.dev`, operated by IOConnex LLC:
  - Search queries and fetched URLs are sent to `search.ioconnex.dev` to
    be answered.
  - Documents you convert are sent to `convert.ioconnex.dev`
    (base64-encoded in the tool call) and processed there — do not send
    documents you are not willing to transmit to a third-party service.
  - Product queries and URLs are sent to `prices.ioconnex.dev` to be
    answered. Prices are read from public store pages at call time; they
    can change between the check and a purchase, and the server does not
    place orders.
  - Credentials, consent records, address bindings, and outcome reports
    you create are stored by `trust.ioconnex.dev` so other parties can
    verify them — that shared verifiability is the product.
- The tool set is served by the servers at runtime and is not covered by
  the pinned commit of this package.
- No telemetry. IOConnex logs standard server request metadata (including
  the calling IP, which the per-IP free tier requires).

## Requirements

- Hermes Agent 0.21.6 or later
- Network access to `*.ioconnex.dev`
- For paid calls beyond the free tier: an x402-capable wallet

## Support

- Website: [ioconnex.dev](https://ioconnex.dev)
- Email: hello@ioconnex.dev
- Issues: https://github.com/Anon2052/ioconnex-hermes-plugins/issues

## License

MIT — see the repository [LICENSE](../LICENSE). The hosted services are
operated by IOConnex LLC under https://ioconnex.dev/legal/terms.
