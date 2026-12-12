# PD - forecast-revisions-announcement-return-reversal (2025)

Paper: https://ideas.repec.org/a/eee/moneco/v151y2025ics0304393225000224.html

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Unavailable to test faithfully without paid/licensed data: the core signal (forecast revision announcement reversal PD) needs proprietary event/deal/analyst/ownership/intraday or constituent-history data not in free sources; do not proxy it and claim replication. If licensed data is obtained, rebuild point-in-time events, pre-register window/benchmark, use next-open execution, 10/25/50bp costs plus borrow, cluster by event date, and judge on walk-forward/OOS and post-publication data only. Skeptical: announcement returns are not capturable alpha; check leakage, selection into the event, confounding concurrent news and multiple testing.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: event-driven. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** events meeting the paper's exact inclusion criteria; event date/time defined to the session (announcement timestamp discipline).
- **Signal:** event signal/characteristics known at announcement (deal terms, surprise, revision) with no post-event information.
- **Entry:** enter at the first tradeable price after public announcement (state lag: same close vs next open); position per event capped.
- **Exit:** exit at deal close/failure, fixed horizon, or stop, per the paper; failed/broken deals kept in sample
- **Rebalance / timing:** event-driven; overlapping events and capital recycling rules stated.
- **Position sizing:** equal capital per event with max concurrent positions and per-event cap (base 5% NAV).
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| entry lag | paper default | 0-5 sessions |
| holding horizon | paper default | 5-250 sessions |
| per-event cap | 5% NAV | 1%-10% |
| inclusion filter | paper default | tight/base/wide |
| stop | paper default | none/10%/20% |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: spread/fees/slippage (event names are illiquid), borrow if short, deal-break losses, financing. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: market index over identical holding windows and a matched non-event control sample if the paper uses one, over identical dates and cost assumptions.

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
- **Regime breakdown:** hot vs cold deal markets, bull vs bear, high vs low volatility, regulatory-tightening periods; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Abnormal return vanishes with realistic entry lag/costs or a few outliers drive the whole result.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
