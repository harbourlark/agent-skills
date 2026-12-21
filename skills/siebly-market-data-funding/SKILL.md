---
name: siebly-market-data-funding
description: Use this skill when a user asks to fetch, compare, or normalise public crypto market data in JavaScript or TypeScript (Node.js), such as tickers, order books, candles, perpetual funding rates, open interest, or spot-perp basis, across Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX, or Hyperliquid using the Siebly SDKs. Covers keyless public REST calls, funding interval normalisation, and basis calculations.
---

# Siebly Market Data and Funding Skill

Use this skill for Node.js and TypeScript projects that read public market data through the Siebly SDKs. It builds on `siebly-crypto-exchange-api`; those rules stay binding here.

Public market data needs no API keys. Do not ask for credentials for these tasks, and do not construct signed clients when a public client works.

## Packages and clients

- Binance: `binance` (`MainClient` for spot, `USDMClient` for USD-M perpetuals)
- Bybit: `bybit-api` (`RestClientV5`)
- OKX: `okx-api` (`RestClient`)
- Gate: `gateio-api` (`RestClient`)
- Bitget: `bitget-api` (`RestClientV2` or `RestClientV3`)
- KuCoin: `kucoin-api` (`SpotClient`, `FuturesClient`)
- Coinbase: `coinbase-api` (`CBAdvancedTradeClient`)
- Kraken: `@siebly/kraken-api` (`SpotClient`, `DerivativesClient`)
- HTX: `@siebly/htx-api` (`SpotClient`, `FuturesClient`)
- Hyperliquid: `@siebly/hyperliquid-api` (`RestClient`)

Method names, interval strings, and response shapes differ by package. Confirm them in the installed typings or with the docs search on the [Siebly MCP server](https://search.siebly.io/mcp) before coding.

## Symbol formats differ

The same market is named differently on each venue, for example `BTCUSDT` on Binance and Bybit, `BTC-USDT-SWAP` on OKX, `BTC_USDT` on Gate, `XBTUSD` style names on Kraken derivatives, and `BTC` on Hyperliquid. Keep a per-venue mapping from a normalised base asset to the venue symbol, and keep the venue symbol in the output so results can be traced back.

Coinbase perpetual-style futures are listed with dated-looking product IDs such as `BIP-20DEC30-CDE`. Match them by their product metadata (for example a group description containing "Perp" and the contract root unit) rather than by the product ID or an expiry type.

On Hyperliquid spot, match asset contexts to universe pairs by name (`ctx.coin === pair.name`), not by array index, and note that BTC, ETH, and SOL spot trade as UBTC, UETH, and USOL against USDC.

## Funding interval normalisation

Venues pay funding on different intervals, commonly 1 hour (Hyperliquid, Kraken, Coinbase), 4 hours, or 8 hours (most others). Some venues vary the interval per symbol, so read the interval from instrument data where the venue provides it instead of assuming.

Put every rate on one scale before comparing:

```ts
/** Convert a per-interval funding rate to an 8 hour equivalent. */
export function toRate8h(rate: number, intervalHours: number): number {
  return rate * (8 / intervalHours);
}

/** Annualised funding rate in percent, simple (no compounding). */
export function toAprPct(rate: number, intervalHours: number): number {
  return rate * (24 / intervalHours) * 365 * 100;
}

/** Spread between the highest and lowest normalised rate for one symbol. */
export function fundingSpread(rates8h: number[]): number | undefined {
  if (rates8h.length < 2) return undefined;
  return Math.max(...rates8h) - Math.min(...rates8h);
}
```

Show the raw rate, the interval, the 8 hour rate, and the APR together, so a reader can see how the numbers were derived. A funding spread describes a difference in rates between venues. It is not a forecast or a promise of returns, and any strategy built on it carries fees, slippage, and liquidation risk.

## Spot-perp basis

```ts
export interface Basis {
  basisAbs: number;
  basisBps: number;
  basisAnnualisedPct: number;
}

/** Compare a perpetual price (mark if available, otherwise last) with the spot price. */
export function computeBasis(perpPrice: number, spotPrice: number): Basis {
  const basisAbs = perpPrice - spotPrice;
  const basisBps = (basisAbs / spotPrice) * 10_000;
  return { basisAbs, basisBps, basisAnnualisedPct: (basisBps / 10_000) * 365 * 100 };
}
```

Use the same venue's spot price where possible, and record which perp price was used (mark or last). Watch the quote currency: Kraken spot quotes in USD, and Hyperliquid spot quotes in USDC, so comparing against a USDT perpetual adds a small stablecoin difference.

## Open interest

Venues report open interest in contracts, base units, or quote value. Convert contract counts with the venue's contract size (for example Gate's quanto multiplier, KuCoin's multiplier, or Coinbase's contract size) before comparing, and state the unit in the output.

## Candles and order books

- Normalise candles to a common shape: open time in milliseconds, open, high, low, close, volume, and whether the candle is closed.
- Sort candles oldest first, and drop or flag the still-forming last candle when the caller needs closed candles only.
- Interval strings differ (`1h`, `1H`, `60`, `3600`). Map the requested interval per venue.
- For order books, record the depth requested, the timestamp or sequence, and compute spread in basis points from best bid and best ask.

## Reliability

- Fetch venues in parallel with `Promise.allSettled` so one failing venue does not hide the others, and report per-venue errors.
- Respect rate limits: limit concurrency, back off on HTTP 429, and cache instrument metadata that rarely changes.
- Validate that numbers parsed from strings are finite before using them.

## Ready-made tools

- [perp-funding-radar](https://github.com/harbourlark/perp-funding-radar) is a terminal CLI for cross-exchange funding rates, 8 hour normalisation, APR, and spot-perp basis.
- [crypto-exchange-mcp-server](https://github.com/harbourlark/crypto-exchange-mcp-server) is a read-only MCP server exposing quotes, order books, candles, funding rates, and open interest across the 10 exchanges.

Reference docs: [Siebly docs](https://docs.siebly.com/), [SDK directory on siebly.io](https://siebly.io/sdk), and [siebly.com](https://siebly.com).
