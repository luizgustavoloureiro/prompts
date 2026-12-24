# PD - bitcoin-implied-vol-smile-deribit-intraday (2026)

Paper: Forecasting the Bitcoin Implied-volatility Smile Intraday: Level, Skew, and Curvature on Deribit (SSRN abstract_id=7804665, posted 21 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7804665

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
26 months 5-minute Deribit quotes, HAR forecasts 5-60min: Level near-martingale (<=0.4% gain), Skew/Curvature gains to 11%/22% at 60min; delta-hedged rule confirms direction pre-cost but move <=1/4 quoted half-spread.

## Exact rules to implement
Paid/licensed-data paper: unavailable, no score; never proxy with free/delayed data and claim replication. Needs Deribit option quotes. If obtained: HAR vs random walk, delta-hedged trades net of half-spread/fees/latency; kill if forecastable move stays inside spread, as paper suggests.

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
