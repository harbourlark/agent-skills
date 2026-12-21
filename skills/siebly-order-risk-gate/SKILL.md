---
name: siebly-order-risk-gate
description: Use this skill when a user asks to build, review, or test order placement, amendment, or cancellation in a JavaScript or TypeScript (Node.js) crypto exchange project using the Siebly SDKs for Binance, Bybit, OKX, Gate, Bitget, KuCoin, Coinbase, Kraken, HTX, or Hyperliquid. Covers dry-run order previews, deterministic pre-trade risk checks, execution modes, idempotent client order IDs, and testnet-first validation.
---

# Siebly Order Risk Gate Skill

Use this skill for any Node.js and TypeScript work that builds orders for an exchange through the Siebly SDKs. It builds on `siebly-crypto-exchange-api`; those rules stay binding here, including the execution modes and the rule that write paths stay disabled by default.

The pattern is simple: build the exact order request, run a fixed set of checks against it, record the decision, and submit only if the selected execution mode allows it and every check passes.

## Execution modes

Read `EXECUTION_MODE` from the environment. Treat a missing or unknown value as `DRY_RUN_PRIVATE`.

| Mode | What may happen |
| --- | --- |
| `PUBLIC` | No signed calls |
| `READ_ONLY_PRIVATE` | Signed reads only |
| `DRY_RUN_PRIVATE` | Build, check, and record the order request. Never submit. Default for order work |
| `DEMO` or `TESTNET` | Submit to the venue's demo or testnet only, only if the user explicitly asked for it |
| `LIVE` | Real orders, only if the user explicitly asked for live trading, and still disabled by default |

## Deterministic checks

Use checks that give the same result for the same inputs. Do not use model judgement, random values, or remote configuration to decide whether an order passes.

1. `symbol_allowlist`: the symbol is on a configured list.
2. `positive_quantity`: quantity is a finite number greater than zero, and respects the venue's lot size and minimum quantity.
3. `market_available`: the market exists and is trading, according to the venue's instrument data.
4. `max_order_notional`: quantity times reference price is at or below a configured limit in quote currency.
5. `price_precision`: limit prices and quantities are rounded to the venue's tick size and step size before the request is built.
6. `limit_price_present`: limit orders carry a price.
7. `limit_price_deviation`: a limit price is not further than a configured number of basis points from the reference price.
8. `max_market_slippage`: for market orders, estimate the fill from the order book and reject if the expected slippage is above the limit.
9. `duplicate_order`: the client order ID has not already been used.

Record every check with its name, inputs, limit, and pass or fail result, so the decision can be reviewed later.

## Order lifecycle rules

- Generate a client order ID for every order and persist the intent before any submit. Use the ID to look the order up after timeouts.
- If a submit times out, do not resend blindly. Query by client order ID first.
- Treat acceptance as pending. Confirm fills from private order and fill events or a follow-up query.
- Block duplicate and stale submissions immediately before any exchange write call.
- Keep credentials in the environment. Never log them.

## Workflow

1. Confirm the exchange, product (spot, perpetual, futures), and what the user wants to do.
2. Implement the order builder and the gate in `DRY_RUN_PRIVATE`. Return the request object, the check results, and `orderSubmitted: false`.
3. Add unit tests for each check: one passing case and one failing case per rule, using fixed inputs.
4. If the user asked for testnet or demo submission, add that path behind `EXECUTION_MODE=TESTNET` or `DEMO`, and see `siebly-testnet-setup` for venues without a test environment.
5. Implement live submission only if the user explicitly asked for live or real-money orders.

## Example: a small deterministic gate

```ts
export interface OrderIntent {
  symbol: string;
  side: 'buy' | 'sell';
  type: 'limit' | 'market';
  quantity: number;
  price?: number;
}

export interface GateConfig {
  allowedSymbols: string[];
  maxOrderNotional: number;
  maxLimitDeviationBps: number;
}

export interface CheckResult {
  rule: string;
  passed: boolean;
  detail: string;
}

export function evaluateOrder(
  order: OrderIntent,
  referencePrice: number,
  config: GateConfig,
): { passed: boolean; checks: CheckResult[] } {
  const checks: CheckResult[] = [];
  const price = order.type === 'limit' ? order.price ?? NaN : referencePrice;
  const notional = order.quantity * price;

  checks.push({
    rule: 'symbol_allowlist',
    passed: config.allowedSymbols.includes(order.symbol),
    detail: order.symbol,
  });
  checks.push({
    rule: 'positive_quantity',
    passed: Number.isFinite(order.quantity) && order.quantity > 0,
    detail: String(order.quantity),
  });
  checks.push({
    rule: 'max_order_notional',
    passed: Number.isFinite(notional) && notional <= config.maxOrderNotional,
    detail: notional.toFixed(2) + ' limit ' + config.maxOrderNotional,
  });
  if (order.type === 'limit') {
    const deviationBps =
      order.price === undefined
        ? Infinity
        : (Math.abs(order.price - referencePrice) / referencePrice) * 10_000;
    checks.push({
      rule: 'limit_price_present',
      passed: order.price !== undefined && order.price > 0,
      detail: String(order.price),
    });
    checks.push({
      rule: 'limit_price_deviation',
      passed: deviationBps <= config.maxLimitDeviationBps,
      detail: deviationBps.toFixed(2) + ' bps',
    });
  }
  return { passed: checks.every((c) => c.passed), checks };
}

export function canSubmit(mode: string | undefined, gatePassed: boolean): boolean {
  if (!gatePassed) return false;
  return mode === 'TESTNET' || mode === 'DEMO';
}
```

`canSubmit` leaves `LIVE` out on purpose. Add it only when the user has explicitly asked for live trading.

## Avoid

- Submitting an order before the gate has run.
- Using production for testing when a dry run or testnet would do.
- Retrying a timed-out order without checking its client order ID.
- Putting risk limits in prompts or remote files instead of project code.

Reference docs: [Siebly docs](https://docs.siebly.com/), [SDK directory on siebly.io](https://siebly.io/sdk), and [siebly.com](https://siebly.com).
