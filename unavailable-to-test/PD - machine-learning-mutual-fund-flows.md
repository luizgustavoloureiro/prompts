# PD - machine-learning-mutual-fund-flows (2025)

Paper: https://www.conftool.com/efa2026/index.php/EFA2026_490_AP_02_Machine_Learning_Mutual_Fund_Flows.pdf?page=downloadPaper&filename=EFA2026_490_AP_02_Machine_Learning_Mutual_Fund_Flows.pdf&form_id=490

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: With CRSP/Morningstar flows, ratings and expenses, test nonlinear ML flow prediction strictly out of sample and whether predicted flows identify future underperformers after fees. Include all fees, spreads, turnover, financing/borrow and taxes where relevant; walk-forward/out-of-sample only, report drawdowns, pre-state Needs paid/licensed/proprietary data named in prompt; if unavailable stop and say so, until licensed data exists. This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: ML / forecasting model. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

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
