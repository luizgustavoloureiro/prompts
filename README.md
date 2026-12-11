# prompts

Build prompts for financial-market strategy papers, from daily paper triage.

## Naming

- Testable in the investment app: `9.5 - momentum.md`
  - Score out of 10 first, then a short strategy name.
  - These can be tested with free/stored price history.
- Unavailable to test: no score, use a prefix instead.
  - `OB - short-name.md` — needs order-book depth data
  - `PD - short-name.md` — needs other paid/licensed data
  - A score would imply we tested it. We did not.

Unavailable-to-test files live in `unavailable-to-test/`.

## Why unavailable

Some papers need data the investment app does not have, for example
Reuters/LSEG market depth (order book), tick trades/quotes, earnings-call
transcripts, or on-chain flow data. The LSEG Real-Time SDK is open source
(https://github.com/Refinitiv/Real-Time-SDK), but the market-data feed
itself is licensed and needs entitlement. Without that feed, these
strategies cannot be honestly backtested here.

## Rules for every prompt

- Research only. Not a signal, not investment advice, no automatic trades.
- Never fabricate market data. Never claim delayed data is real-time.
- State costs, fees, spread, slippage, and latency assumptions explicitly.
- Guard against look-ahead bias: only use information available at decision time.
- Define kill criteria before building: what result means "stop, this does not work"?
- Findings from papers are as stated in abstracts unless the full text was opened.

## Index — unavailable to test (order book)

- [OB - adverse-selection-fill-timing](unavailable-to-test/OB%20-%20adverse-selection-fill-timing.md)
- [OB - asymmetric-information-pin](unavailable-to-test/OB%20-%20asymmetric-information-pin.md)
- [OB - order-flow-signal-extraction](unavailable-to-test/OB%20-%20order-flow-signal-extraction.md)
- [OB - transient-price-impact](unavailable-to-test/OB%20-%20transient-price-impact.md)
- [OB - cost-aware-rfq-inventory](unavailable-to-test/OB%20-%20cost-aware-rfq-inventory.md)
