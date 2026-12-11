# OB - cost-aware-rfq-inventory

Status: **Unavailable to test** — needs order-book / paid market data.
Prefix `OB` replaces a score on purpose: this was not tested here.

## Paper
Cost-aware inventory control in RFQ markets (2026) — https://arxiv.org/abs/2612.10372

## Key finding (as reported)
As reported in the abstract: a self-financing inventory-control framework treating inventory as a controlled walker, with partial exchange resets, tested in a synthetic offline RFQ engine. The conventional controller earned more mean PnL; the reset controller paid lower fees, carried lower squared inventory, and had a less negative 5th PnL percentile. Headline PnL numbers in the retrieved abstract were placeholders — do not quote them.

## Data needed (unavailable here)
- Licensed Reuters/LSEG real-time or historical depth feed, via the LSEG Real-Time SDK: https://github.com/Refinitiv/Real-Time-SDK
- SDK: Enterprise Message API (EMA) for rapid development, or Enterprise Transport API (ETA) for lowest latency; C++, Java, or C#.
- Domains: MarketByOrder and/or MarketByPrice for book depth, plus trades and quotes with exchange timestamps.
- Entitlement, service/venue identifiers (RICs), and a Real-Time Distribution System / ADS or equivalent licensed source.
- The SDK is open source; the data feed is not. Do not simulate depth and call it Reuters data.

## Build prompt
Copy-paste prompt for a future coding agent with licensed data access:

> Build a research RFQ inventory-control simulator: quote/inventory decisions with explicit fees, hedging costs, and inventory limits, comparing a conventional controller vs a partial-reset controller. Use licensed depth/trade data for calibration if available; label any synthetic engine as synthetic. Simulation only, no quoting or trading.
>
> Use the LSEG Real-Time SDK (https://github.com/Refinitiv/Real-Time-SDK) EMA or ETA in C++, Java, or C# to consume MarketByOrder/MarketByPrice depth, trades, and quotes from a licensed Reuters/LSEG source. First prove connectivity and entitlement with a harmless subscription and log message timestamps, RICs, and domain types — without recording or redistributing licensed data beyond what the licence allows. Then implement the research prototype above with unit tests on synthetic fixtures (clearly labelled synthetic), replay licensed historical depth if available, and report out-of-sample results after fees, spread, slippage, and latency, with max drawdown and kill criteria. If licensed data is unavailable, stop and say so; do not fabricate depth data.

## Test plan when data is available
1. Connectivity/entitlement check only; confirm depth levels, update rate, and timestamp quality.
2. Unit tests on synthetic book fixtures (labelled synthetic, never presented as market data).
3. Historical replay, walk-forward / out-of-sample split, costs and latency included.
4. Compare against a simple baseline and against doing nothing.
5. Kill criteria: no edge after costs out of sample, unstable parameters, or data quality too poor to trust timestamps/queue position.

## Guardrails
- Research only. Not a signal, not investment advice, no automatic trade execution.
- Never fabricate market data. Never claim delayed data is real-time.
- Include fees, spread, slippage, queue position, and latency in every result.
- No look-ahead: a decision at time t may only use book/trade data timestamped at or before t, as received.
- Report results after costs, out of sample, with drawdown — not gross backtest profit alone.
