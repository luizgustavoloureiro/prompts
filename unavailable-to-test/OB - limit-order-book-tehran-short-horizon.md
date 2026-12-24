# OB - limit-order-book-tehran-short-horizon (2026)

Paper: Limit Order Book Information and Short-Horizon Price Formation: Evidence from the Tehran Stock Exchange (SSRN abstract_id=7804378, posted 19 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7804378

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
57.8m five-level LOB snapshots, 47 Tehran constituents, 608 days: +1SD best-quote imbalance predicts +1.3-1.9bp forward mid return (positive in all 47 stocks); LOB variables lift within-stock R2 0.55%->2.74% at 10s, OOS gains fade to economic irrelevance by 5min.

## Exact rules to implement
Order-book paper: needs licensed Reuters/LSEG depth via LSEG Real-Time SDK https://github.com/Refinitiv/Real-Time-SDK (SDK open source, feed needs entitlement) - unavailable, no score, never simulate depth as LSEG data. If obtained: imbalance/depth/spread/OFI signals at {10s,30s,1m,5m}, stock+time-of-day effects, queue-aware fill model, latency tiers; net-of-spread test is decisive given 1.3-1.9bp gross effect.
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
