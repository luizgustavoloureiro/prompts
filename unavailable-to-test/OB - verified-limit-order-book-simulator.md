# OB - verified-limit-order-book-simulator (2026)

Paper: The Verified Limit Order Book: Formal Proofs, New-Zero Extraction Tax, and Asynchronous Shells for Market Simulation (arXiv:2612.29770, q-fin.TR, 21 Dec 2026)
https://arxiv.org/abs/2612.29770

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Verified Market Simulator (Rocq -> OCaml 5) reconstructs LOB and queue positions from order-by-order data with axiom-free proofs; on a 5.58m-message full-depth AAPL trace, identical books at 0.98x CPU of hand-written OCaml engine.

## Exact rules to implement
Order-book paper: needs licensed order-by-order/full-depth data - reference licensed Reuters/LSEG depth via the LSEG Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement); never simulate depth and claim it is that feed. If obtained: replay reconstruction, queue-position accuracy vs venue truth, throughput/latency, then any strategy using queue position must report fill assumptions, fees/rebates, latency and adverse selection net.

- Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options/perps: state bps, funding and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Fixed rules, next-bar fills, adjusted prices, no look-ahead (signal uses only data <= t), frozen parameters/seeds, unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / classic baseline as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, average/max exposure, trades count, gross vs net of costs/slippage/financing.

## Validation
In-sample vs out-of-sample split stated before running; walk-forward (rolling train, next-period apply); parameter sensitivity over the full grid above (headline cell must not be an isolated spike - correct for multiple testing); regime breakdown (2020 COVID, 2022 bear, 2023-2026, high/low vol); placebo/shuffled-signal control.

## Outputs
Equity curve and drawdown series (data + chart), net of costs; trade/rebalance log.

## Verdict and kill criteria
Compare replicated net result against the paper claim above and explain the gap (data, timing, costs, retrospective parameter selection, leverage/caps). Kill criteria stated before running: kill if walk-forward net Sharpe <= benchmark; kill if edge vanishes at 10 bps costs; kill if only the retrospectively best parameter cell works; kill if drawdown exceeds benchmark with no compensating return. Claims unproven until replicated after costs.
