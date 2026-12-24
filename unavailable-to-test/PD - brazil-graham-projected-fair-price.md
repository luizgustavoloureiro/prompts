# PD - brazil-graham-projected-fair-price (2026)

Paper: Projected Fair Price: Graham Fair Value for Brazilian Stock Market (SSRN abstract_id=7814298, posted 23 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7814298

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
12 annual cycles 2013-2024, 33 configs mean CAGR ~21% vs Ibovespa 11.9% Selic 9.4%, alpha ~9.8pp; p 3.9-15.7% vs Ibovespa, none robust multiple-testing, excess from 3/12 windows, exploratory not OOS.

## Exact rules to implement
Paid/licensed-data paper: unavailable, no score; never proxy with free/delayed data and claim replication. Needs point-in-time Brazilian EPS/book/Selic fundamentals. If obtained: frozen 200% threshold TOP15, delisted=total loss, costs/liquidity, walk-forward.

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
