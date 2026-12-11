---
name: ioconnex-agent-trust-evidence
description: Verify counterparty agents before transacting with IOConnex Agent Trust — check credentials and reputation evidence for free, capture consent records for paid transactions, and report outcomes afterward.
---

# Agent trust evidence with IOConnex Agent Trust

Use the `ioconnex-agent-trust` MCP server to gather *evidence* about an
agent before money moves, and to leave evidence afterward. Agent Trust
issues signed credentials and attestations that anyone can verify; it
does not certify that an agent is trustworthy. Treat every result as
evidence to weigh, never as a guarantee.

## Before transacting with another agent (free)

1. `verify_agent_credential` — check the counterparty credential's
   signature and expiry. An invalid or expired credential ends the
   conversation.
2. `get_agent_reputation` — read the signed reputation attestation for
   the identity (by credential ID, or by chain + address).
3. `get_agent_reputation_history` — replay the score over time. A recent
   collapse matters more than a long-run average.
4. `agent_spending` — confirm the credential's spending cap covers the
   transaction size (cap vs authorized vs remaining).

Report what the evidence shows and what it does not: a new identity with
no history is *unknown*, not *safe*.

## For your own agent's transactions (paid writes)

1. `issue_agent_credential` — create a credential with a spending cap and
   scopes matched to the task. Keep caps tight; a credential is a
   standing authorization other parties will check.
2. `request_address_challenge` then `register_agent_addresses` — bind
   your Base/Solana addresses to the identity so counterparties can
   verify payouts go to you.
3. `capture_consent` — before a paid transaction, capture a signed
   per-transaction consent record. This is the chargeback-defense
   artifact: it proves what was authorized, for how much, and when.
4. `report_outcome` — after the transaction, report the outcome honestly,
   good or bad. The reputation system only works if reports are truthful.
5. `revoke_agent_address` — revoke bindings you no longer use.

## Cost discipline

Verification and lookup tools are free. Paid writes cost under $0.10 per
call after a free tier of 10 calls per IP per month. If a call returns
an HTTP 402 payment challenge, the free tier is exhausted — tell the
user the price and that payment requires an x402-capable wallet; do not
retry in a loop, and never fabricate a credential, consent record, or
reputation result when a call fails.

## Safety

- Never share private keys with any tool. Address binding works by
  signing a challenge message; the key stays with the signer.
- A consent record authorizes a specific transaction — capture one per
  transaction, not a blanket approval.
- Reputation reports about other agents must be factual and tied to a
  real transaction you participated in.
