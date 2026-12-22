# Siebly agent skills

Agent skills for AI coding agents working with [Siebly](https://siebly.io)'s open-source JavaScript and TypeScript SDKs for cryptocurrency exchange APIs. The pack covers all 10 Siebly SDKs: Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX and Hyperliquid.

The skills are written for Node.js with TypeScript, keep exchange work read-only and testnet-first by default, and keep risk controls in project code.

## Skills

| Skill | What it helps with |
| --- | --- |
| [`siebly-crypto-exchange-api`](skills/siebly-crypto-exchange-api/SKILL.md) | Building, inspecting or changing JavaScript or TypeScript integrations (Node.js, Bun, Deno, browser, React Native or edge runtimes) with exchange REST and WebSocket APIs using Siebly SDKs, including when a language has not been chosen yet. The core skill: its safety and execution-mode rules apply to every other skill |
| [`siebly-testnet-setup`](skills/siebly-testnet-setup/SKILL.md) | Pointing a Node.js project at a testnet, demo trading or sandbox environment: which venues offer one, the SDK flags, separate testnet credentials and a read-only first check |
| [`siebly-websocket-streams`](skills/siebly-websocket-streams/SKILL.md) | Public and private WebSocket streams: subscription readiness, REST backfill, reconnect resync, closed candles and clean shutdown |
| [`siebly-order-risk-gate`](skills/siebly-order-risk-gate/SKILL.md) | Order workflows in dry run by default, with deterministic pre-trade checks, client order IDs and testnet-first validation |
| [`siebly-market-data-funding`](skills/siebly-market-data-funding/SKILL.md) | Keyless public market data: tickers, order books, candles, open interest, funding rates normalised to 8 hours and APR, and spot-perp basis |
| [`siebly-hyperliquid-api`](skills/siebly-hyperliquid-api/SKILL.md) | Hyperliquid REST, WebSocket, and WebSocket API integrations with `@siebly/hyperliquid-api`: keyless market data and account reads, testnet setup, API/agent wallets, ethers/viem signers, HIP-3 perp DEXs, and order risk controls |

The canonical copy of the core skill is also published at [siebly.io/.well-known/agent-skills/siebly-crypto-exchange-api/SKILL.md](https://siebly.io/.well-known/agent-skills/siebly-crypto-exchange-api/SKILL.md).

## Install

### Skills CLI (any supported agent)

With the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add sieblyio/agent-skills
```

Add `--skill siebly-order-risk-gate` (or another skill name) to install only one skill.

### Claude Code

Copy the skills you want into your personal skills folder, where they are available in every project:

```bash
git clone https://github.com/sieblyio/agent-skills.git
mkdir -p ~/.claude/skills
cp -R agent-skills/skills/siebly-* ~/.claude/skills/
```

For a single project, copy them into `.claude/skills/` in the project root instead and commit them so the team shares them. Claude Code picks up new skills automatically; start a new session if they do not appear. Each skill is loaded when a request matches its description, and you can also invoke one by name.

### OpenAI Codex

Copy the skills into the Codex skills folder:

```bash
git clone https://github.com/sieblyio/agent-skills.git
mkdir -p ~/.agents/skills
cp -R agent-skills/skills/siebly-* ~/.agents/skills/
```

For a single repository, copy them into `.agents/skills/` in the repository root instead. Codex reads each `SKILL.md` and uses a skill when the task matches its description.

### Manual install for other agents

Copy any folder under `skills/` into your agent's skills directory. Each skill is self-contained in its `SKILL.md`.

## SDKs covered

- [Binance JavaScript SDK](https://siebly.io/sdk/binance/javascript) (`binance`)
- [Bybit JavaScript SDK](https://siebly.io/sdk/bybit/javascript) (`bybit-api`)
- [OKX JavaScript SDK](https://siebly.io/sdk/okx/javascript) (`okx-api`)
- [Gate JavaScript SDK](https://siebly.io/sdk/gate/javascript) (`gateio-api`)
- [Bitget JavaScript SDK](https://siebly.io/sdk/bitget/javascript) (`bitget-api`)
- [KuCoin JavaScript SDK](https://siebly.io/sdk/kucoin/javascript) (`kucoin-api`)
- [Coinbase JavaScript SDK](https://siebly.io/sdk/coinbase/javascript) (`coinbase-api`)
- [Kraken JavaScript SDK](https://siebly.io/sdk/kraken/javascript) (`@siebly/kraken-api`)
- [HTX JavaScript SDK](https://siebly.io/sdk/htx/javascript) (`@siebly/htx-api`)
- [Hyperliquid JavaScript SDK](https://siebly.io/sdk/hyperliquid/javascript) (`@siebly/hyperliquid-api`)

API reference and guides: [Siebly docs](https://docs.siebly.com/). More about Siebly: [siebly.com](https://siebly.com). Guides for AI coding agents: [siebly.io/ai](https://siebly.io/ai) and [llms.txt](https://siebly.io/llms.txt).

## Safety

The skills never ask for API keys in chat, read credentials from the environment only, and keep order submission disabled unless an execution mode is explicitly selected and every risk check passes. Testnet and demo environments are preferred for validating write integrations.

## Licence

MIT. See [LICENSE](LICENSE).
