# PD - local-rough-volatility-calibration-neural-operators (2026)

Paper: Calibrating Local Rough Volatility Models: A Lifted Optimal-Transport Formulation Solved by Neural Operators (arXiv:2612.28139, announced 18 Dec 2026)
https://arxiv.org/abs/2612.28139

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract)
Semimartingale optimal-transport calibration of local stochastic vol to European option prices (rough Heston reference), physics-informed DeepONet learns dual solutions; tested on model-generated quotes only, good agreement across parameter regimes.

## Exact rules to implement
Unavailable to test on real markets: needs licensed European option quote surfaces (e.g. OptionMetrics/Cboe DataShop-type history) - not held, never simulate quotes and present as market calibration. If licensed surface obtained: calibrate daily, hedge delta/vega on next-day surface, report hedging P&L vs Black-Scholes/Heston baselines net of option bid-ask {state bps}, maturities {1m,3m,6m}, moneyness grid; walk-forward by month, regime split high/low vol. Synthetic-quote replication may check code only and must be labelled as such.
- Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options: state bps and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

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
