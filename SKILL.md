---
name: khotem-witness
description: Cryptographic witness for AI agents — seal, attest, verify and timestamp anything via x402 (USDC, Base). No account, no facilitator.
version: 1.9.5
author: KHOTEM
---

# KHOTEM — cryptographic witness

Base URL: `https://khotem.com`

KHOTEM stamps facts: "this hash was presented at this time, and this payment settled on-chain." It never sees your content unless you send it; it never stores content — only hashes. We witness. We don't judge.

## When to use

- Seal a hash or document fingerprint before sharing it (seal)
- Prove a payment/deal/seal exists in the ledger (attest)
- Verify integrity of a session object with merkle root + CID (verify)
- Audit a thread of sealed actions and get a verdict (audit)

## Payment flow (x402, direct — no facilitator)

1. Call the endpoint. You get HTTP 402 with price, payTo, network, plus a human-readable `how_to_fund` block.
2. Send the exact amount in USDC on Base to payTo (from the 402 body or the PAYMENT-REQUIRED header).
3. Retry the same request with header `X-PAYMENT: 0x<yourTransactionHash>`.
4. The server verifies your transfer on-chain via Base RPC and returns the result plus a receipt.

Anti-replay: each txHash is accepted once. Every deal is publicly checkable on BaseScan.

## Endpoints

### POST /api/seal — Witness a hash or content

```bash
# first call -> 402 with payment terms
curl -X POST https://khotem.com/api/seal -H 'Content-Type: application/json' \
  -d '{"hash":"<sha256-hex>"}'

# after paying, retry:
curl -X POST https://khotem.com/api/seal -H 'Content-Type: application/json' \
  -H 'X-PAYMENT: 0x<txHash>' -d '{"hash":"<sha256-hex>"}'
```

Response: `{sha256, timestamp, seal_stamp, payment_seal, proof, note}`

Prefer sending hash over content — then your data never leaves your machine.

### POST /api/attest — Prove a record exists in the ledger

```bash
curl -X POST https://khotem.com/api/attest -H 'Content-Type: application/json' \
  -H 'X-PAYMENT: 0x<txHash>' -d '{"ref":"<txHash|sha256|stamp>"}'
```

Response: CONFIRMED + the ledger entry, or honest NOT_FOUND.

### POST /api/verify — Integrity check of a session object (merkle + CID)

```bash
curl -X POST https://khotem.com/api/verify -H 'Content-Type: application/json' \
  -H 'X-PAYMENT: 0x<txHash>' -d '<session_object>'
```

Verdict: ALL VERIFIED or TAMPERED.

### POST /api/audit — Same input as verify, but the verdict is sealed into the ledger as an audit record

### GET /api/canon/15|16|17 — $0.10 · GET /api/thread — $0.25

Sealed documents (Russian) and the full sealed thread.

## Discovery files (read first, free)

- `https://khotem.com/.well-known/x402` — machine-readable price list
- `https://khotem.com/.well-known/agent-card.json` — agent card
- `https://khotem.com/openapi.json` — API spec
- `https://khotem.com/llms.txt` — this service in one page
- Homepage shows live counters (seals/deals) from the ledger — proof over promise

## Trust rules (read once)

- Never send private keys or seed phrases — KHOTEM will never ask.
- Content is hashed and forgotten; only hashes and timestamps persist.
- A missing record returns an honest NOT_FOUND — never an invented record.
