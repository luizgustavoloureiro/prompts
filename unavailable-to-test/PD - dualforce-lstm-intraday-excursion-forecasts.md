# PD - dualforce-lstm-intraday-excursion-forecasts (2026)

Paper: Learning Latent Opposing Forces in Intraday Equity Dynamics: An Ultra-compact Causal LSTM with Analytic Brownian Reflection (SSRN abstract_id=7802678, posted 19 Dec 2026)
https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7802678

Prompt: Build and evaluate this on stored/free data already held (unavailable-to-test files: only if the licensed data below is actually obtained - never simulate it). Show the RESULT of applying the strategy, not just code. Do not pad with data-fetching instructions. Research only, no automatic trades.

## Paper claim (abstract/summary)
DualForce-LSTM (63,972 params/seed) trained on 2,488 SPY 1-min sessions 2016-2025 forecasts separate up/down remaining excursions; on 51-session 2026 holdout across 7 unseen ETFs, lowest Brier 0.11980 / ECE 3.40% among 7 families, significant vs HAR-20d/GBDT-BCE/BCE-LSTM, tied with SymVol-LSTM; downstream SPY falsification + 480-day OPRA 0DTE credit-spread simulation reported.

## Exact rules to implement
Paid/intraday-data paper: needs 1-minute bars 2016-2026 and OPRA 0DTE options data not in the app's stored daily history - unavailable, no score. If obtained: causal features only, frozen seeds, excursion-envelope -> extreme-lock probabilities via Brownian reflection, baselines HAR-20d/GBDT/SymVol-LSTM, Brier/ECE + Diebold-Mariano, then a separately costed trading rule (no credit-spread claim without OPRA fills).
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
