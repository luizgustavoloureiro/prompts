# PD - europe-closes-daylight-saving-intraday-volume (2026)

Paper: When Europe Closes: Daylight-saving Mismatches and the Intraday Pattern of U.S. Trading (SSRN abstract_id=7807782, posted 21 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7807782

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
One-minute bars, 280 securities: European ADR volume spike moves 1h later in DST mismatch weeks; 15min around European close +3.14pp of daily ADR volume; weak return reversal, not shown profitable after costs; VWAP tracking error slightly lower with mismatch-aware curve.

## Exact rules to implement
Paid/licensed-data paper: unavailable, no score; never proxy with free/delayed data and claim replication. Needs 1-minute bars. If obtained: VWAP schedule with/without mismatch adjustment, tracking error and implementation shortfall net of spread/fees; return-reversal leg must clear costs or be killed.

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
