# IOConnex Agent Trust for Hermes Agent

Connect [Hermes Agent](https://hermes-agent.nousresearch.com) to IOConnex's
hosted Agent Trust MCP server: issue signed agent credentials (identity +
spending cap + scopes), capture per-transaction consent records, bind
on-chain addresses to an identity, and read signed reputation evidence
about other agents. Built and operated by
[IOConnex LLC](https://ioconnex.dev), the vendor behind the server.

**What this is and is not:** Agent Trust produces *verification evidence* —
signed credentials, consent records, and reputation attestations that any
party can check. It does not certify that an agent is trustworthy, safe, or
honest, and a good reputation score is evidence to weigh, not a guarantee.

This is an [Agent Plugins](https://agent-plugins.org) package (configuration
only — `plugin.json` + `mcp.json` + one workflow skill). Hermes installs it
natively and connects to the remote server over streamable HTTP. No Node.js,
no local code, no account, no API key.

## Tools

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

## Installation

```bash
hermes plugins install ioconnex-agent-trust
hermes plugins enable ioconnex-agent-trust
```

## Pricing and payment

- **Free:** the five verification/lookup tools above, plus 10 calls per IP
  per month across the paid tools. No signup.
- **After that:** per-call USDC via the x402 protocol (Base, Solana,
  Arbitrum, Polygon). Paying needs an x402-capable client or wallet;
  Hermes does not hold funds or sign payments. With no payment attached,
  an exhausted free tier returns the 402 challenge and no result — never a
  silent bill.

## What this plugin does on your machine

- Nothing local beyond Hermes's own MCP client: the package is two JSON
  files and a Markdown skill. No Python code, hooks, background processes,
  or stored credentials. Signing happens with keys you control; the plugin
  never reads key files or credential stores.
- Every tool call goes to `trust.ioconnex.dev`, operated by IOConnex LLC.
  Credentials, consent records, address bindings, and outcome reports you
  create are stored by that service so other parties can verify them —
  that shared verifiability is the product. The tool set is served by the
  server at runtime and is not covered by the pinned commit of this
  package.
- The plugin marks the server `untrusted`, so Hermes asks before tool
  calls the server does not mark read-only (issuing credentials, capturing
  consent, binding or revoking addresses, reporting outcomes), and refuses
  those in unattended runs.
- No telemetry. IOConnex logs standard server request metadata (including
  the calling IP, which the per-IP free tier requires).

## Requirements

- Hermes Agent 0.21.6 or later
- Network access to `trust.ioconnex.dev`
- For paid calls beyond the free tier: an x402-capable wallet (Base or
  Solana USDC)

## Support

- Website: [ioconnex.dev](https://ioconnex.dev)
- Email: hello@ioconnex.dev
- Issues: https://github.com/Anon2052/ioconnex-hermes-plugins/issues

## License

MIT — see the repository [LICENSE](../LICENSE). The hosted service is
operated by IOConnex LLC under https://ioconnex.dev/legal/terms.
