# PD - model-free-barrier-hedges-finite-strikes (2026)

Paper: Model-free barrier hedges under daily execution and finite strikes (arXiv:2612.31083, q-fin.PR, 21 Dec 2026)
https://arxiv.org/abs/2612.31083

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
Costs of model-free barrier bounds with finitely many strikes and once-daily hedging, twelve Chinese exchange-traded option chains, pre-frozen comparisons: executed one-touch superhedge loses nothing on median touched episode, ~a fifth of premium in tail; finite-strike double-no-touch bounds hold on most cells.

## Exact rules to implement
Paid-data paper: needs licensed Chinese option-chain history - unavailable, no score. If obtained: finite-strike superhedge construction, daily execution at quoted bid/ask, premium charged vs bound, touched/untouched episode P&L distribution, Black-Scholes delta-hedge comparator, settlement-chain repair rules frozen ex ante.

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
