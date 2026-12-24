# PD - fnug-factor-neutral-option-hedging (2026)

Paper: FNUG: Factor-Neutral Update Gating for Anchored Option Hedging (arXiv:2612.30542, q-fin.RM/CP, 21 Dec 2026)
https://arxiv.org/abs/2612.30542

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Bounded trust-gated hedge updates around least-squares delta-vega hedge from irregular option-chain quotes, projected toward delta-vega null space. Daily SPX options 2018-2025 (OptionMetrics): ATM call CVaR95 cut 16.9% vs delta-vega hedge, improves in all 27 liability-cost-seed settings, beats strongest fixed-IV grid comparator in 22/27.

## Exact rules to implement
Paid-data paper: needs licensed SPX option chains (OptionMetrics-type) - unavailable, no score, never proxy with free delayed chains and claim replication. If obtained: delta-vega anchored hedge, gating bounds/trust grid, daily rebalance, option bid/ask + underlying costs, liability settings as in paper, CVaR95/hedging-error distribution vs delta, delta-vega and fixed-IV grid baselines.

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
