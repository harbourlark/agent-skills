---
name: siebly-websocket-streams
description: Use this skill when a user asks to build, debug, or harden a JavaScript or TypeScript (Node.js) WebSocket integration with a crypto exchange using the Siebly SDKs for Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX, or Hyperliquid. Covers public ticker, trade, order book, and candle streams, private account streams, subscription readiness, reconnects, REST backfill, closed-candle handling, and clean shutdown.
---

# Siebly WebSocket Streams Skill

Use this skill for Node.js and TypeScript projects that consume exchange WebSocket streams through the Siebly SDKs. It builds on `siebly-crypto-exchange-api`; those rules stay binding here.

A stream that opens is not a stream that is ready. Most bugs in exchange WebSocket code come from acting on data before the subscription is acknowledged, after a reconnect without resyncing, or on a candle that has not closed.

## Clients

Confirm class names, topic formats, and event names in the installed package typings before coding.

- Most packages export `WebsocketClient`. Bitget uses `WebsocketClientV3` (and `WebsocketClientV2` for the older API).
- Several packages export `WebsocketAPIClient` for request and response calls over WebSocket.
- Several packages export `WsStore` for keeping a local order book or candle cache in sync.
- HTX uses `SpotClient` and `FuturesClient` for REST and one `WebsocketClient` for all markets.

## Topic formats differ

Every exchange names topics differently. Do not assume one format works across venues. Look up the topic shape for the exchange in the SDK typings or docs search, for example `Bybit Websocket subscribe` on the [Siebly MCP server](https://search.siebly.io/mcp).

## Readiness sequence

1. Open the connection and subscribe.
2. Wait for the package's subscription acknowledgement or the first confirmed snapshot. A resolved `subscribe()` call or an `open` event alone is not readiness.
3. For stateful data such as order books or candles, take a REST snapshot and record its sequence or timestamp.
4. Buffer WebSocket events that arrive during the REST fetch.
5. Replay the buffer in order, dropping records that are older than or duplicates of the snapshot (by sequence number, update ID, or timestamp).
6. Only then mark the stream ready and let downstream logic use it.

## Reconnects

- The SDK reconnects on its own in most cases. Listen for the package's reconnect and reconnected events rather than building a second reconnect loop.
- On disconnect, mark the stream not ready straight away.
- After reconnecting, resubscribe if the SDK does not, repeat the readiness sequence, resync from REST, then mark the stream ready again.
- Detect stale streams: if no message or heartbeat arrives for longer than the venue's expected interval, treat the stream as disconnected.
- Log reconnects with the topic and time, never with credentials or listen keys.

## Closed candles

- Candle streams usually push updates for the candle still forming. Check the field that marks a closed or confirmed candle for that exchange.
- Do not trigger strategy logic, alerts, or order decisions on an open candle unless the user explicitly wants intrabar updates.
- After a reconnect, backfill closed candles from REST so no closed candle is missed, and skip duplicates.

## Private streams

- Private streams need credentials read from the environment. Some venues use listen keys or tokens fetched over REST; let the SDK manage them where it does.
- Use private streams to keep local order, fill, and balance state current. Treat order acceptance as pending until fills or account state confirm it.
- Prefer read-only keys for monitoring. A private stream does not need order placement permission.

## Clean shutdown

- Stop accepting new work, unsubscribe where supported, close the sockets with the package's close API, clear timers, and flush logs.
- Handle `SIGINT` and `SIGTERM` once, and guard against double shutdown.

## Example: public ticker stream shape

The topic and event names below are illustrative. Replace them with the names from the installed SDK.

```ts
import { WebsocketClient } from 'bybit-api';

const ws = new WebsocketClient({ market: 'v5' });
let ready = false;

ws.on('update', (data) => {
  if (!ready) return; // ignore data until the subscription is confirmed
  // handle ticker update
});

ws.on('response', () => {
  ready = true; // subscription acknowledged
});

ws.on('reconnect', () => {
  ready = false;
});

ws.on('reconnected', () => {
  // resubscribe if needed, resync from REST, then set ready = true
});

ws.subscribeV5('tickers.BTCUSDT', 'linear');

async function shutdown() {
  ws.closeAll();
}
process.once('SIGINT', shutdown);
process.once('SIGTERM', shutdown);
```

## Checklist before handing over

- Readiness is based on subscription acknowledgement plus any REST backfill.
- Reconnects mark the stream not ready and trigger a resync.
- Closed-candle logic uses the venue's finality signal.
- Shutdown closes every socket and timer.
- The README records the SDK version, topics used, and environment variable names.

Reference docs: [Siebly docs](https://docs.siebly.com/), [SDK directory on siebly.io](https://siebly.io/sdk), and [siebly.com](https://siebly.com).
