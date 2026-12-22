---
name: siebly-hyperliquid-api
description: Use this skill when a user asks to build, inspect, or update a JavaScript or TypeScript integration with Hyperliquid using @siebly/hyperliquid-api. Covers keyless market data and account reads, testnet setup, API/agent wallets, ethers and viem signers, WebSocket streams, WebSocket API requests, HIP-3 perp DEXs, order submission, and risk controls.
---

# Siebly Hyperliquid API Skill

Use this skill when working with Hyperliquid in JavaScript or TypeScript (Node.js, Bun, Deno, browsers, or edge runtimes) through [`@siebly/hyperliquid-api`](https://github.com/sieblyio/hyperliquid-api). It builds on `siebly-crypto-exchange-api`; all execution-mode and safety rules from that skill stay binding here.

API reference: [docs.siebly.com/hyperliquid/](https://docs.siebly.com/hyperliquid/). Package overview: [siebly.io/sdk/hyperliquid/javascript](https://siebly.io/sdk/hyperliquid/javascript) and [siebly.com](https://siebly.com).

## Install and clients

```bash
npm install @siebly/hyperliquid-api
```

The package exports three clients and two typed error classes:

- `RestClient`: REST info endpoints (public market data and account reads) and signed exchange actions (orders, cancels, leverage, transfers, vaults, staking).
- `WebsocketClient`: real-time market data and user event streams with automatic reconnect and resubscribe.
- `WebsocketAPIClient`: request/response `post` calls over WebSocket.
- `HyperliquidApiError` and `HyperliquidWebSocketError`: typed error classes for REST and WebSocket failures.

Never hand-roll Hyperliquid REST `fetch` calls, EIP-712 signing, or raw WebSocket reconnect loops when `@siebly/hyperliquid-api` is installed. Let the SDK manage base URLs, nonces, signing, and transport.

## Credentials, wallets, and security

Hyperliquid uses wallet addresses and EIP-712 signatures rather than exchange API key and secret pairs:

- **Public market data** (`getAllMids`, `getPerpAssetContexts`, `getOrderBook`, `getCandles`, `getFundingHistory`, `getPredictedFundingRates`, `getSpotMetadata`, `getPerpDexs`) needs no credentials at all.
- **Public account reads** (`getPerpAccountSummary`, `getOpenOrders`, `getUserFills`, `getSpotBalances`, `getPortfolio`, `getSubAccounts`, `getVaultDetails`) only need a wallet address passed as `accountAddress` in `RestClientOptions` or as the `user` parameter. Do not require a private key for read-only tools.
- **Signed write actions** accept either:
  - `privateKey`: preferably a dedicated Hyperliquid API/agent wallet private key approved for trading, paired with `accountAddress` set to the main account address, rather than the master wallet private key.
  - `signer`: a portable `HyperliquidSigner` (such as an `ethers` Wallet or browser wallet adapter) or a structural `viem` local account / wallet client (`ViemLocalAccountLike` / `ViemWalletClientLike`, with no `viem` dependency required by the SDK).
- **Never ask for private keys or mnemonics in chat.** Read `HYPERLIQUID_PRIVATE_KEY` and `HYPERLIQUID_ACCOUNT_ADDRESS` from environment variables only, keep permissions to the minimum needed (trading-only agent wallet with no withdrawal rights), and restrict outbound hosts where infrastructure allows.
- **Multi-process nonce coordination**: the default nonce manager is local to one process. When running multiple workers or processes with the same signer address, pass a shared `nonceProvider` implementing `nextNonce(signerAddress: string)`.

## Testnet first

Select Hyperliquid testnet explicitly with `testnet: true` on `RestClient`, `WebsocketClient`, and `WebsocketAPIClient`:

```ts
import { RestClient } from '@siebly/hyperliquid-api';

const client = new RestClient({
  testnet: process.env.HYPERLIQUID_TESTNET === 'true',
  accountAddress: process.env.HYPERLIQUID_ACCOUNT_ADDRESS,
});

const mids = await client.getAllMids();
console.log('BTC mid:', mids.BTC);
```

Keep order-capable scripts in `DRY_RUN_PUBLIC` or `DRY_RUN_PRIVATE` by default, and validate signed writes against `testnet: true` (`TESTNET_WRITE`) before any live execution (`LIVE_WRITE`).

## Market data, spot, and HIP-3 perp DEXs

Common read methods on `RestClient`:

- Prices and contexts: `getAllMids()`, `getPerpAssetContexts()`, `getSpotAssetContexts()`, `getOrderBook()`, `getCandles()`, `getRecentTrades()`.
- Funding and open interest: `getFundingHistory()`, `getPredictedFundingRates()`, `getPerpsAtOpenInterestCap()`.
- Metadata and HIP-3 perp DEXs: `getPerpMetadata()`, `getAllPerpMetadata()`, `getSpotMetadata()`, `getPerpDexs()`, `getPerpDexStatus()`, `getPerpDexLimits()`.
- Asset resolution: use `resolveAsset()`, `nameToCoin()`, and `refreshAssetMetadata()` instead of hardcoding numeric asset indices.

## WebSocket streams and subscription details

Use `WebsocketClient` for live market data and user feeds. Pay attention to these Hyperliquid stream details from the SDK typings:

- **Live prices**: the `allMids` WebSocket subscription is deprecated upstream. Use `{ type: 'fastAssetCtxs' }` or `{ type: 'activeAssetCtx', coin: 'BTC' }` for live prices instead (REST `getAllMids()` remains supported).
- **Spot vs perp context channel**: subscribing to `{ type: 'activeAssetCtx', coin }` emits perp updates on channel `activeAssetCtx` and spot updates on channel `activeSpotAssetCtx`.
- **Order books**: `{ type: 'l2Book', coin: 'BTC', fast: true }` uses lower-latency 5-level snapshots instead of the default 20 levels. Messages omit `nSigFigs` and `mantissa`, so use separate `WebsocketClient` instances if you subscribe to multiple price groupings for the same coin. For incremental diffs, use `{ type: 'l2', c: 'BTC' }`.
- **User streams**: pass `user` (wallet address) for `clearinghouseState`, `allDexsClearinghouseState`, `openOrders`, `orderUpdates`, `userFills`, `userFundings`, `spotState`, and `webData3`.
- **Request/response over WS**: use `WebsocketAPIClient` and `post()` when low-latency info or action requests over WebSocket are needed.

```ts
import { WebsocketClient } from '@siebly/hyperliquid-api';

const ws = new WebsocketClient({ testnet: false });

ws.on('message', (event) => {
  if (event.channel === 'l2Book') {
    console.log(event.data.coin, event.data.levels[0][0], event.data.levels[1][0]);
  }
});

await ws.subscribe({ type: 'l2Book', coin: 'BTC', fast: true });
```

Wait for server subscription acknowledgements (`response` events with `channel: 'subscriptionResponse'`) before treating a feed as warm, handle reconnect resyncs via REST, and close the client cleanly on `SIGINT` / `SIGTERM`.

## Order placement and risk controls

When the user explicitly selects `TESTNET_WRITE` or `LIVE_WRITE` and deterministic pre-trade checks pass, use the typed order methods on `RestClient`:

- Placement: `submitOrder()`, `submitLimitOrder()`, `submitMarketOrder()`, `submitMarketClose()`, `submitTrailingStop()`, `submitTwapOrder()`.
- Lifecycle: `modifyOrder()`, `modifyOrders()`, `cancelOrders()`, `cancelOrdersByClientOrderId()`, `cancelTwapOrder()`.
- Margin and protection: `updateLeverage()`, `updateIsolatedMargin()`, and `setCancelAllAfter()` as a dead-man's switch to cancel open orders if a bot disconnects.

Always attach client order IDs (`cloid`) for idempotent retries and reconcile order state after network timeouts rather than blindly resubmitting.
