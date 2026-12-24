# PD - field-theory-implied-volatility-surface-metric (2026)

Paper: Field theory and intrinsic metric of the implied volatility surface (arXiv:2612.25552, announced 17 Dec 2026)
https://arxiv.org/abs/2612.25552

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract)
Five-parameter Gaussian-field model reproduces IV-surface correlation structure; 14 liquid underlyings 2012-2026, 11,628 pairwise correlations on 153-node surface, typical error 1.3% (1.5% avg).

## Exact rules to implement
Needs licensed options IV surface history - unavailable (paid data). If obtained: universe 14 liquid underlyings, 153-node maturity/strike grid, daily rebalance of delta-hedged option portfolios weighted by model-implied mispricing vs intrinsic metric; parameters: field params refit {monthly, quarterly}, hedge band {0.05,0.1} delta, cap vega/name. State option bid/ask and assignment handling explicitly.
- Costs: fees+spread+slippage at {0,5,10,25} bps per trade (intraday/options: state bps and latency separately); financing on any leverage at T-bill+spread. Gross and net both reported.

## Deterministic backtest
Fixed rules, next-bar fills, adjusted prices, no look-ahead (signal uses only data <= t), frozen parameters/seeds, unit tests for signal, sizing, rebalance and endpoint/special cases. State sample, survivorship handling, and every ambiguity vs the paper.

## Results table (required)
Strategy vs benchmark (SPY / equal-weight / HRP as appropriate): total return, CAGR, volatility, Sharpe, Sortino, max drawdown, Calmar, win rate, turnover, average/max exposure, trades count, gross vs net of costs/slippage/financing.

## Validation
In-sample vs out-of-sample split stated before running; walk-forward (rolling train, next-period apply); parameter sensitivity over the full grid above (headline cell must not be an isolated spike - correct for multiple testing); regime breakdown (2020 COVID, 2022 bear, 2023-2026, high/low vol); placebo/shuffled-signal control.

## Outputs
Equity curve and drawdown series (data + chart), net of costs; trade/rebalance log.

## Verdict and kill criteria
Compare replicated net result against the paper claim above and explain the gap (data, timing, costs, retrospective parameter selection, leverage/caps). Kill criteria stated before running: kill if walk-forward net Sharpe <= benchmark; kill if edge vanishes at 10 bps costs; kill if only the retrospectively best parameter cell works; kill if drawdown exceeds benchmark with no compensating return. Claims unproven until replicated after costs.
