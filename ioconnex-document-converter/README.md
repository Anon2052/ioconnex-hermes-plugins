# IOConnex Document Converter for Hermes Agent

Connect [Hermes Agent](https://hermes-agent.nousresearch.com) to IOConnex's
hosted Document Converter MCP server: turn PDFs, images, spreadsheets, and
office documents into clean Markdown or text your agent can reason over.
Built and operated by [IOConnex LLC](https://ioconnex.dev), the vendor
behind the server.

This is an [Agent Plugins](https://agent-plugins.org) package (configuration
only — `plugin.json` + `mcp.json` + one workflow skill). Hermes installs it
natively and connects to the remote server over streamable HTTP. No Node.js,
no local code, no account, no API key.

## Tools

| Tool | What it does | Price |
|---|---|---|
| `pdf_to_markdown` | Convert a PDF (base64 bytes) to Markdown, one section per page | $0.008/call |
| `ocr_image` | OCR an image (base64 bytes); returns recognized text | $0.008/call |
| `parse_spreadsheet` | Parse a CSV or XLSX file (base64 bytes) into Markdown tables | $0.008/call |
| `convert_document` | Convert a document file (base64 bytes) to Markdown or text, dispatched on filename extension | $0.008/call |
| `url_to_clean_text` | Fetch a public http(s) URL; returns its main text as plain text | $0.008/call |

All tools are marked read-only by the server.

## Installation

```bash
hermes plugins install ioconnex-document-converter
hermes plugins enable ioconnex-document-converter
```

## Pricing and payment

- **Free tier:** 50 calls per IP per month, no signup.
- **After that:** $0.008 USDC per call via the x402 protocol (Base, Solana,
  Arbitrum, Polygon). The live price is always stated in the server's 402
  payment challenge. Paying needs an x402-capable client or wallet; Hermes
  does not hold funds or sign payments. With no payment attached, an
  exhausted free tier returns the 402 challenge and no result — never a
  silent bill.
- A Pro subscription ($9/month, Stripe) is also available at
  [ioconnex.dev](https://ioconnex.dev) for higher volume.

## What this plugin does on your machine

- Nothing local beyond Hermes's own MCP client: the package is two JSON
  files and a Markdown skill. No Python code, hooks, background processes,
  or stored credentials.
- Every tool call goes to `convert.ioconnex.dev`, operated by IOConnex LLC.
  Documents you convert are sent to that server (base64-encoded in the tool
  call) and processed there — do not send documents you are not willing to
  transmit to a third-party service. The tool set is served by the server
  at runtime and is not covered by the pinned commit of this package.
- The plugin marks the server `untrusted`, so Hermes asks before any tool
  the server does not mark read-only, and refuses those in unattended runs.
- No telemetry. IOConnex logs standard server request metadata (including
  the calling IP, which the per-IP free tier requires).

## Requirements

- Hermes Agent 0.21.6 or later
- Network access to `convert.ioconnex.dev`

## Support

- Website: [ioconnex.dev](https://ioconnex.dev)
- Email: hello@ioconnex.dev
- Issues: https://github.com/Anon2052/ioconnex-hermes-plugins/issues

## License

MIT — see the repository [LICENSE](../LICENSE). The hosted service is
operated by IOConnex LLC under https://ioconnex.dev/legal/terms.
