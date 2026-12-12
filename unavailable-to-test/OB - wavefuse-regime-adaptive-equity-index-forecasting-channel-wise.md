# OB - wavefuse-regime-adaptive-equity-index-forecasting-channel-wise (2026)

Paper: https://arxiv.org/abs/2609.14733

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Replicate 'WaVeFuse: Regime-Adaptive Equity Index Forecasting via Channel-Wise Wavelet Denoising and Vertical Attention Fusion' on entitled depth data: reconstruct the book point-in-time, model partial fills and adverse selection, stress latency and fees, and pre-commit to dropping it if net performance after costs is not positive out of sample. Skeptical note: headline performance in the abstract looks extraordinary; treat as unproven until replicated after costs. Use licensed depth via the LSEG Real-Time SDK (EMA/ETA, MarketByOrder/MarketByPrice).
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: ML / forecasting model. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs licensed order-book depth (Reuters/LSEG via the Real-Time SDK, https://github.com/Refinitiv/Real-Time-SDK; SDK open source, feed needs entitlement). If licensed depth is unavailable, stop and say so — never fabricate book data or call simulated depth Reuters data.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the instruments/universe in the paper; features listed exactly, each with its availability timestamp (no revised/future data).
- **Signal:** model output (forecast/class/score) mapped to positions by an explicit rule stated before testing (threshold, rank, sign); forecast accuracy alone is not the result.
- **Entry:** enter when model signal crosses the pre-stated threshold/rank; retraining schedule and frozen hyperparameters per the paper.
- **Exit:** exit on signal flip, horizon expiry, or stop; model-version changes treated as new strategy, reported separately
- **Rebalance / timing:** prediction horizon and rebalance per the paper; walk-forward retraining only on past data.
- **Position sizing:** position size scaled by signal strength/volatility with caps; turnover budget stated (ML signals churn).
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| train window | paper default | expanding/rolling variants |
| retrain frequency | paper default | monthly/quarterly/never |
| signal threshold | paper default | quantile variants |
| horizon | paper default | 1d-3m |
| feature set | paper set | ablation: price-only vs full |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage at realised turnover, borrow for shorts, compute/latency noted if intraday. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: buy-and-hold universe and a simple baseline model (logistic/linear/naive momentum) on identical features/splits, over identical dates and cost assumptions.

### 3. Results table (required output — fill every row)
| Metric | In-sample | Out-of-sample | Full period | Benchmark (full) |
|---|---|---|---|---|
| Total return (net) | | | | |
| Annualised return (net) | | | | |
| Annualised volatility | | | | |
| Sharpe ratio (net) | | | | |
| Sortino ratio | | | | |
| Max drawdown (peak-to-trough, with dates) | | | | |
| Win rate (% positive trades/periods) | | | | |
| Number of trades / positions | | | | |
| Turnover (annualised) | | | | |
| Average exposure (gross/net) | | | | |
| Gross return before costs | | | | |
| Total costs paid (% NAV) | | | | |
| Best / worst month | | | | |

Plus: equity curve (net, vs benchmark), drawdown curve, monthly/annual return table, and trade/position log summary.

### 4. Robustness checks
- **Parameter sensitivity:** re-run across the ranges in §1; report whether the result is a plateau or a single lucky point.
- **Regime breakdown:** train/test regime shift, bull vs bear, high vs low vol, pre/post any market-structure change in sample; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Trading result (net, OOS) does not beat the simple baseline, or accuracy collapses under walk-forward retraining / leakage audit.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
