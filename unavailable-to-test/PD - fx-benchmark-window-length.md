# PD - fx-benchmark-window-length (2026)

Paper: How Long Should FX Benchmark Windows Be? (SSRN abstract_id=7800007, posted 19 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7800007

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Theory + 2y GBP/USD & AUD/USD tick data: longer fixing windows cut transient impact/execution cost but raise benchmark uncertainty/replication risk; optimal length varies by currency/conditions, shorter windows limit upper-tail welfare losses; baseline calibration favours a 5-minute window.

## Exact rules to implement
Paid-data paper: needs FX tick data and benchmark-fixing execution flow - unavailable, no score. If obtained: window lengths {1,3,5,10,15}min, client cost vs dealer economics vs representativeness/attainability, tail-loss (not just mean) comparison, by currency and vol regime.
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
