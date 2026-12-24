# PD - drift-bursts-liquidity-us-stocks (2026)

Paper: Drift Bursts and Liquidity in U.S. Stocks (SSRN abstract_id=7807301, posted 19 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7807301

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
S&P 500 2014-2024: sharp few-minute moves on ~1 in 10 stock-days, average 0.74% over initial 5min, roughly one-fifth reverses within an hour (mostly first 5min), coinciding with elevated best bid/ask activity and wider funding spreads.

## Exact rules to implement
Paid/intraday-data paper: needs intraday TAQ/best bid-ask history 2014-2024 not in stored daily data - unavailable, no score. If obtained: drift-burst detection threshold grid, fade entry after {1,5}min, exit {5,15,60}min, spread+impact costs decisive vs ~15bp average reversal, funding-spread conditioning, long/short symmetry check.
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
