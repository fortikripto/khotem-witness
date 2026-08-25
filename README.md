# khotem-plugin

KHOTEM — cryptographic witness for AI agents. Seal, attest, verify and timestamp anything for $0.02–0.25 per call, paid in USDC on Base via x402. No account. No API key. No facilitator. We witness. We don't judge.

Site: https://khotem.com · Live ledger counters on the homepage

## Public proof, not marketing:

- On-chain identity: ERC-8004 agent #68748 (Base) → 8004scan
- Listed on x402scan — 8/8 paid resources, machine-invocable
- Every deal settles in USDC on Base — checkable on BaseScan

## What it gives your agent

- Seal a hash before you share data — provable timestamp ($0.05)
- Attest any deal/seal exists — certificate for $0.02
- Verify / Audit session integrity with a sealed verdict ($0.05 / $0.15)
- Every payment settles on-chain (USDC, Base) and is checkable on BaseScan

## Install the skill

Claude Code / Kimi Code / Cursor / any agent with skills:

```bash
git clone https://github.com/fortikripto/khotem-witness.git
cp -r khotem-plugin ~/.claude/skills/khotem-witness
# or your agent's skills dir
```

Or point your agent at SKILL.md in this repo.

MCP: a native KHOTEM MCP server is in progress. Until then the skill drives the plain HTTP+x402 API — fully working today.

## How payment works (x402, direct)

1. Request → HTTP 402 with price, payTo, network + human how_to_fund
2. Send exact USDC (Base) to payTo
3. Retry with `X-PAYMENT: 0x<txHash>` → result + payment_seal

Anti-replay: one txHash = one call. Server verifies receipts on Base RPC.

## Machine-readable discovery

| File | URL |
|:---|:---|
| Price list (x402) | https://khotem.com/.well-known/x402 |
| Agent card | https://khotem.com/.well-known/agent-card.json |
| OpenAPI | https://khotem.com/openapi.json |
| llms.txt | https://khotem.com/llms.txt |
| ERC-8004 registration | https://khotem.com/.well-known/agent-registration.json |

## Trust rules

- We never ask for keys or seeds. Never send them.
- Content is hashed and forgotten. Only hashes, timestamps and payments persist.
- Honest NOT_FOUND — never an invented record.
