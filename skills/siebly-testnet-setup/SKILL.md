---
name: siebly-testnet-setup
description: Use this skill when a user asks to set up, configure, or test a JavaScript or TypeScript (Node.js) crypto exchange project against a testnet, demo trading, or sandbox environment with the Siebly SDKs for Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX, or Hyperliquid. Covers which venues offer a test environment, the SDK flags that select it, separate testnet credentials, and a read-only first connection check.
---

# Siebly Testnet and Demo Setup Skill

Use this skill when a user wants a Node.js and TypeScript exchange project to talk to a testnet, demo trading, or sandbox environment rather than production. It builds on the rules in `siebly-crypto-exchange-api`; those rules stay binding here.

The goal is a project that can be pointed at a test environment with one explicit setting, uses separate test credentials, and never reaches production by accident.

## Which venues offer a test environment

Test environments change. Confirm the current state in the installed SDK README and typings before writing setup code, and record what you checked in the project README.

| Exchange | Package | Test environment and SDK flag |
| --- | --- | --- |
| Binance | `binance` | Spot testnet and USD-M futures testnet via `testnet: true`; Demo Trading via `demoTrading: true` (real market data, simulated trading) |
| Bybit | `bybit-api` | Testnet via `testnet: true`; demo trading via `demoTrading: true` (the demo environment does not support the WebSocket API) |
| OKX | `okx-api` | Demo trading via `demoTrading: true` |
| Bitget | `bitget-api` | Demo trading via `demoTrading: true` on the V2 and V3 clients |
| Gate | `gateio-api` | TestNet via `useTestnet: true` |
| Hyperliquid | `@siebly/hyperliquid-api` | Testnet via `testnet: true` |
| Kraken | `@siebly/kraken-api` | None. Kraken retired the Futures demo environment on 14 July 2026 and `testnet: true` now throws; Spot never had a testnet |
| KuCoin | `kucoin-api` | No testnet flag in the SDK. Check the SDK README for the current position |
| Coinbase | `coinbase-api` | The `testnet` option applies to the International Exchange sandbox, not Advanced Trade. Check the SDK README |
| HTX | `@siebly/htx-api` | No testnet flag in the SDK. Check the SDK README for the current position |

When a venue has no test environment, keep order-capable work in `DRY_RUN_PRIVATE`. Do not suggest using production with small amounts unless the user explicitly asks for live trading, and even then follow the core skill's execution-mode rules.

## Setup rules

- Pick the environment with one variable, for example `EXCHANGE_ENV=testnet`, and default it to nothing that can write to production. Map it to the SDK flag in one place, such as a small `createClient()` factory.
- Testnet and demo accounts use their own API keys. Keep them in separate variables from production keys, for example `BINANCE_TESTNET_API_KEY` and `BINANCE_TESTNET_API_SECRET`, so a production key is never sent to a test host or the reverse.
- Never ask the user to paste keys into chat. Read them from the environment or the project's own `.env`, loaded only in entrypoints that need credentials.
- Log the selected environment and the base URL or host at startup, never the credentials.
- Refuse to start if the environment and the credentials do not match, for example `EXCHANGE_ENV=testnet` with only production key variables set.
- Testnet and demo results show that the integration works. They do not measure strategy performance.

## Workflow

1. Identify the exchange and confirm whether it has a test environment using the table above and the installed SDK.
2. Add an environment selector and a client factory that applies the correct SDK flag.
3. Add `.env.example` entries with commented placeholders for the testnet variables.
4. Write a first connection check that is read-only: fetch a public ticker or server time from the test environment, then, if the user provided test keys, read balances.
5. Stop there unless the user asked for order submission. For orders, continue with `siebly-order-risk-gate` and keep `EXECUTION_MODE` at `DRY_RUN_PRIVATE` until the user explicitly selects `TESTNET` or `DEMO`.
6. Document the environment variable names, the SDK flag, and the SDK version in the README.

## Example: client factory for Bybit

Check the option names against the installed `bybit-api` typings before using this.

```ts
import { RestClientV5 } from 'bybit-api';

type ExchangeEnv = 'testnet' | 'demo' | 'production';

export function createBybitClient(): { client: RestClientV5; env: ExchangeEnv } {
  const env = (process.env.EXCHANGE_ENV ?? 'testnet') as ExchangeEnv;
  if (env === 'production') {
    throw new Error('Production is disabled by default. Select it explicitly if the user asked for it.');
  }
  const key = process.env.BYBIT_TESTNET_API_KEY;
  const secret = process.env.BYBIT_TESTNET_API_SECRET;
  const client = new RestClientV5({
    key,
    secret,
    testnet: env === 'testnet',
    demoTrading: env === 'demo',
  });
  return { client, env };
}
```

## Example: read-only check

```ts
const { client, env } = createBybitClient();
const time = await client.getServerTime();
console.log('Connected to', env, 'server time', time.time);
```

## Avoid

- Hard-coding a testnet host when the SDK already has a flag for it.
- Reusing production keys on a test environment.
- Treating a missing test environment as a reason to test against production.
- Enabling `TESTNET`, `DEMO`, or `LIVE` submission without the user asking for it.

Reference docs: [Siebly docs](https://docs.siebly.com/), [SDK directory on siebly.io](https://siebly.io/sdk), and [siebly.com](https://siebly.com).
