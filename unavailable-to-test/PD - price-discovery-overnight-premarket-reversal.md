# PD - price-discovery-overnight-premarket-reversal (2026)

Paper: https://algoseek.com/wp-content/uploads/2026/10/price-discovery-overnight.pdf

## Prompt

Build this strategy and **show the result of applying it** — a backtest report with numbers, not just code.
Strategy core from the paper: Decompose close-to-open into after/pre/dark returns, premarket reversal strongest when liquidity low; 1-min TAQ needed, test opening-auction fade net spread. Requires paid/proprietary data named above; if unavailable, stop and say so — Include transaction/borrow/financing costs where relevant, test out of sample, state This needs paid/licensed/proprietary data as named above; if that data is unavailable, stop and say so - Point-in-time only, include costs and liquidity, test out of sample.
First extract the paper's exact rules, parameters, universe and claimed results (cite section/table for each); where the paper is silent, use the defaults below and flag them as assumptions. Category: pairs / mean-reversion. Research only — no automatic trades, not investment advice.

**Data (unavailable-to-test):** needs the paid/licensed/proprietary data named in the paper/original prompt. If that data is unavailable, stop and say so — never fabricate it or substitute a free proxy without labelling the result a different strategy.

### 1. Strategy rules (state precisely before coding)
- **Universe:** the pair/basket universe in the paper; pairs selected only on formation-period data, never on the trading period.
- **Signal:** spread/z-score from the paper's model (cointegration, OU, distance) estimated on formation window only, frozen for the trading window.
- **Entry:** open long/short legs when |z| crosses the entry band; dollar- or beta-neutral at entry, stated explicitly.
- **Exit:** close on z mean-crossing, stop band, or max holding period, whichever first; broken-cointegration exit rule stated
- **Rebalance / timing:** formation/trading windows per the paper (e.g. 12m/6m); re-estimate only at scheduled reformation dates.
- **Position sizing:** equal risk per pair (volatility-scaled legs), cap gross exposure; no pair >10% NAV gross in base case.
- **Parameters** (paper values override defaults; test the full range):

| Parameter | Default | Range to test |
|---|---|---|
| formation window | paper default | 6-24 months |
| entry |z| | 2.0 | 1.0-3.0 |
| exit |z| | 0.0-0.5 | 0-1.0 |
| stop |z| | 3.5-4.0 | 3.0-5.0 |
| max holding days | paper default | 10-120 |

### 2. Backtest protocol
- Deterministic, unit-tested implementation; fixed random seed if any stochastic step; no look-ahead (signal at t uses only data knowable at t, trades at first tradeable price after).
- Costs in the base case, not as an afterthought: both legs' spread/fees/slippage, borrow cost and availability for shorts, dividend/corporate-action handling. Report gross and net side by side.
- Split sample in-sample vs out-of-sample (walk-forward where the paper/strategy allows); parameters chosen on in-sample only, frozen for out-of-sample. State exact split dates.
- Benchmark: equal-weight buy-and-hold of the same universe and a naive z-score pairs baseline, over identical dates and cost assumptions.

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
- **Regime breakdown:** trending vs ranging markets, high vs low correlation regime, crisis vs calm, formation windows that include a break; report return/Sharpe/drawdown per regime.
- **Cost stress:** double spreads/fees/slippage; report where the edge breaks.
- **Sub-period stability:** rolling 1-year Sharpe/return; flag dependence on a single year or handful of trades.

### 5. Compare with the paper
- Quote the paper's claimed headline result (metric, period, gross/net, universe) and put your replicated number next to it.
- Explain any gap: data differences, costs, universe/survivorship, parameter choices, sample period, or likely overfitting in the original. Extraordinary claims stay unproven until replicated net of costs out of sample.

### 6. Kill criteria (decide before seeing results)
Kill / do not trade this strategy if any hold out of sample, net of costs:
- Sharpe ≤ benchmark Sharpe, or max drawdown materially worse than benchmark with no compensating return.
- Edge exists only at one parameter point, one regime, or before costs.
- Spread stops mean-reverting out of sample (hit rate <50% or avg loss > avg win after costs) or borrow costs erase the edge.
State the verdict plainly: **replicated / partially replicated / failed**, with the numbers that forced it.
