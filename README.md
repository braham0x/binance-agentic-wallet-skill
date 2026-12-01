# Binance Agentic Wallet Skill

A Claude/Muse skill for working with the Binance Agentic Wallet (`baw`) on BSC: checking Agent ID exclusive token launches, quoting bonding-curve trades, and building calldata.

- `SKILL.md` — the skill definition. Install by copying this folder to `~/.claude/skills/binance-agentic-wallet/` (Claude Code) or Muse `custom-skills/`.
- `references/` — guidance notes (auth, approvals, market orders, preflight, security, ...).
- `scripts/agent-id-exclusive-token-launches.mjs` — read-only CLI: `info`, `quote-buy`, `quote-sell`, `receipt`. It only runs `eth_call` / `eth_blockNumber` / `eth_getTransactionReceipt` against a BSC node; it never signs or broadcasts. Built transactions are executed with `baw contract-call preview` / `execute`.

Status: in use for Braham's Binance Agent ID work (braham0x.ai).
